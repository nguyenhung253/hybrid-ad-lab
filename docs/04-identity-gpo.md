# 04 — Identity Management & Group Policy

[← AD, DNS & DHCP](03-ad-dns-dhcp.md) · [Tiếp: File Server →](05-file-server.md)

## 1. Cấu trúc OU

```
corp.internal
├── CorpComputers     # Workstation (CLIENT01)
├── CorpGroups        # GRP_Finance, GRP_HR, GRP_IT, GRP_Sales, DL_Sales_Modify
├── CorpServers       # Member server (FS01, ROCKY01)
└── CorpUsers
    ├── Finance
    ├── HR
    ├── IT
    └── Sales
```

Tách riêng OU cho user, computer, server và group giúp link GPO chính xác và delegate quyền quản trị dễ dàng.

```powershell
$base = "DC=corp,DC=internal"
"CorpComputers","CorpGroups","CorpServers","CorpUsers" | ForEach-Object {
    New-ADOrganizationalUnit -Name $_ -Path $base -ProtectedFromAccidentalDeletion $true
}
"Finance","HR","IT","Sales" | ForEach-Object {
    New-ADOrganizationalUnit -Name $_ -Path "OU=CorpUsers,$base"
}

# Máy mới join domain mặc định vào OU CorpComputers thay vì container Computers
redircmp "OU=CorpComputers,DC=corp,DC=internal"
```

## 2. Security Group — mô hình AGDLP

**AGDLP**: **A**ccount → **G**lobal Group → **D**omain **L**ocal Group → **P**ermission.

```mermaid
flowchart LR
    U["sales01 … sales08<br/>(Accounts)"] --> G["GRP_Sales<br/>(Global)"]
    G --> DL["DL_Sales_Modify<br/>(Domain Local)"]
    DL --> P["Modify trên<br/>thư mục Sales (NTFS)"]
```

- **Global Group** gom user theo phòng ban.
- **Domain Local Group** đại diện cho một quyền trên một tài nguyên.
- Khi thêm/bớt nhân sự chỉ cần sửa membership của Global Group, không phải sửa ACL trên File Server.

```powershell
$groupOU = "OU=CorpGroups,DC=corp,DC=internal"
"Finance","HR","IT","Sales" | ForEach-Object {
    New-ADGroup -Name "GRP_$_" -GroupScope Global -GroupCategory Security -Path $groupOU
}
New-ADGroup -Name "DL_Sales_Modify" -GroupScope DomainLocal -GroupCategory Security -Path $groupOU
Add-ADGroupMember -Identity "DL_Sales_Modify" -Members "GRP_Sales"
```

## 3. Bulk User Provisioning từ CSV

### 3.1. File CSV mẫu — `users.sample.csv`

```csv
SamAccountName,GivenName,Surname,Department,Title
sales01,Sales,User 1,Sales,Sales Executive
sales02,Sales,User 2,Sales,Sales Executive
hr01,HR,User 1,HR,HR Specialist
fin01,Finance,User 1,Finance,Accountant
it01,IT,User 1,IT,System Administrator
```

### 3.2. Script — `New-BulkUsers.ps1`

```powershell
param(
    [string]$CsvPath = ".\users.csv",
    [string]$Domain  = "corp.internal",
    [string]$BaseOU  = "OU=CorpUsers,DC=corp,DC=internal"
)

Import-Module ActiveDirectory
$initialPassword = Read-Host -AsSecureString "Initial password cho tất cả user"

Import-Csv $CsvPath | ForEach-Object {
    $sam = $_.SamAccountName
    $ou  = "OU=$($_.Department),$BaseOU"

    # Idempotent: bỏ qua nếu user đã tồn tại
    if (Get-ADUser -Filter "SamAccountName -eq '$sam'" -ErrorAction SilentlyContinue) {
        Write-Host "[SKIP] $sam đã tồn tại" -ForegroundColor Yellow
        return
    }

    New-ADUser `
        -SamAccountName    $sam `
        -UserPrincipalName "$sam@$Domain" `
        -Name              "$($_.GivenName) $($_.Surname)" `
        -GivenName         $_.GivenName `
        -Surname           $_.Surname `
        -DisplayName       "$($_.GivenName) $($_.Surname)" `
        -Department        $_.Department `
        -Title             $_.Title `
        -Path              $ou `
        -AccountPassword   $initialPassword `
        -ChangePasswordAtLogon $true `
        -Enabled           $true

    Add-ADGroupMember -Identity "GRP_$($_.Department)" -Members $sam
    Write-Host "[OK]   $sam → $ou, GRP_$($_.Department)" -ForegroundColor Green
}
```

> Mật khẩu khởi tạo được nhập lúc chạy (`Read-Host -AsSecureString`), không lưu trong CSV hay script. User bắt buộc đổi mật khẩu ở lần logon đầu tiên.

### 3.3. Kết quả

```powershell
(Get-ADUser -Filter * -SearchBase "OU=CorpUsers,DC=corp,DC=internal").Count   # 30
Get-ADGroupMember GRP_Sales | Select-Object Name, SamAccountName              # sales01 … sales08
```

| OU Sales | GRP_Sales Members | Kiểm tra bằng PowerShell |
|---|---|---|
| ![OU Sales](images/ad-ou-sales-users.png) | ![GRP_Sales](images/ad-grp-sales-members.png) | ![30 users](images/test-ad-30users-spooler-restart.png) |

## 4. Password & Account Lockout Policy

Cấu hình trong **Default Domain Policy** (áp dụng cho toàn domain):

```powershell
Set-ADDefaultDomainPasswordPolicy -Identity corp.internal `
  -MinPasswordLength 10 `
  -ComplexityEnabled $true `
  -PasswordHistoryCount 24 `
  -MaxPasswordAge 42.00:00:00 `
  -MinPasswordAge 1.00:00:00 `
  -LockoutThreshold 5 `
  -LockoutDuration 00:15:00 `
  -LockoutObservationWindow 00:15:00

Get-ADDefaultDomainPasswordPolicy
```

| Policy | Giá trị |
|---|---|
| Minimum password length | 10 characters |
| Password must meet complexity requirements | Enabled |
| Enforce password history | 24 passwords remembered |
| Maximum / Minimum password age | 42 days / 1 day |
| Account lockout threshold | 5 invalid logon attempts |
| Account lockout duration | 15 minutes |
| Reset account lockout counter after | 15 minutes |

| Password Policy | Account Lockout Policy | GPMC |
|---|---|---|
| ![Password](images/policy-password.png) | ![Lockout](images/policy-account-lockout.png) | ![GPMC](images/ad-ou-structure.png) |

## 5. Group Policy Objects

| GPO | Linked to | Loại | Setting |
|---|---|---|---|
| `GPO_Desktop_Hardening` | OU Finance, HR, Sales | User Configuration | Chặn Control Panel, Registry Editor |
| `GPO_Disable_USB_Storage` | OU Sales | User Configuration | Deny all access — Removable Storage |
| `GPO_Map_Network_Drives` | OU CorpUsers | User Preferences | Map ổ `S:` tới FS01 |

> OU **IT** không link `GPO_Desktop_Hardening` để nhân sự IT vẫn dùng được công cụ quản trị.

### 5.1. GPO_Desktop_Hardening

GPMC path: `User Configuration → Policies → Administrative Templates`

| Setting | Đường dẫn | Giá trị |
|---|---|---|
| Prohibit access to Control Panel and PC settings | Control Panel | Enabled |
| Prevent access to registry editing tools | System | Enabled |

```powershell
New-GPO -Name "GPO_Desktop_Hardening"
Set-GPRegistryValue -Name "GPO_Desktop_Hardening" `
  -Key "HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\Explorer" `
  -ValueName "NoControlPanel" -Type DWord -Value 1
Set-GPRegistryValue -Name "GPO_Desktop_Hardening" `
  -Key "HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\System" `
  -ValueName "DisableRegistryTools" -Type DWord -Value 1

"Finance","HR","Sales" | ForEach-Object {
    New-GPLink -Name "GPO_Desktop_Hardening" -Target "OU=$_,OU=CorpUsers,DC=corp,DC=internal"
}
```

### 5.2. GPO_Disable_USB_Storage

GPMC path: `User Configuration → Policies → Administrative Templates → System → Removable Storage Access → All Removable Storage classes: Deny all access` = **Enabled**

```powershell
New-GPO -Name "GPO_Disable_USB_Storage"
Set-GPRegistryValue -Name "GPO_Disable_USB_Storage" `
  -Key "HKCU\Software\Policies\Microsoft\Windows\RemovableStorageDevices" `
  -ValueName "Deny_All" -Type DWord -Value 1
New-GPLink -Name "GPO_Disable_USB_Storage" -Target "OU=Sales,OU=CorpUsers,DC=corp,DC=internal"
```

### 5.3. GPO_Map_Network_Drives

GPMC path: `User Configuration → Preferences → Windows Settings → Drive Maps → New → Mapped Drive`

| Thuộc tính | Giá trị |
|---|---|
| Action | Update |
| Location | `\\FS01\CorpShares` |
| Label as | Corp Shares |
| Drive Letter | `S:` |
| Reconnect | ✔ |

```powershell
New-GPO -Name "GPO_Map_Network_Drives"
New-GPLink -Name "GPO_Map_Network_Drives" -Target "OU=CorpUsers,DC=corp,DC=internal"
# Drive Maps là Group Policy Preferences — cấu hình trong GPMC Editor
```

### 5.4. Kiểm tra

```powershell
Get-GPO -All | Select-Object DisplayName, GpoStatus
```

```cmd
:: Trên CLIENT01, đăng nhập bằng sales01
gpupdate /force
gpresult /r
```

| GPO Links | GPO List | `gpresult` của sales01 |
|---|---|---|
| ![Links](images/gpo-links-corpusers.png) | ![GPO list](images/gpo-list-password-policy.png) | ![gpresult](images/gpo-gpresult-client01-sales01.png) |

`gpresult` xác nhận `sales01` nhận đủ 3 GPO và là thành viên `GRP_Sales`, `DL_Sales_Modify`.
