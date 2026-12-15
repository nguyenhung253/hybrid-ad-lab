# 05 — File Server (FS01)

[← Identity & GPO](04-identity-gpo.md) · [Tiếp: Linux AD Integration →](06-linux-ad-join.md)

## 1. Mục tiêu

- Tách dữ liệu người dùng ra **virtual disk riêng** (`vdb`, 15 GB), độc lập với ổ hệ điều hành `C:`.
- Chia sẻ thư mục `Sales`, chỉ thành viên `GRP_Sales` được truy cập (qua `DL_Sales_Modify` — mô hình AGDLP).
- User nhận network drive `S:` tự động qua GPO.

## 2. Network & join domain (Server Core)

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.10.10.12 -PrefixLength 24 -DefaultGateway 10.10.10.1
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.10.10.10,10.10.10.11

Add-Computer -DomainName corp.internal -NewName FS01 `
  -OUPath "OU=CorpServers,DC=corp,DC=internal" `
  -Credential (Get-Credential "CORP\Administrator") -Restart
```

## 3. Gắn data disk `vdb`

Trên host Fedora:

```bash
sudo qemu-img create -f qcow2 /var/lib/libvirt/images/FS01-data.qcow2 15G
sudo virsh attach-disk FS01 /var/lib/libvirt/images/FS01-data.qcow2 vdb \
  --driver qemu --subdriver qcow2 --targetbus virtio --persistent
```

Trên FS01 — initialize, partition và format NTFS:

```powershell
Get-Disk | Where-Object PartitionStyle -eq 'RAW' |
  Initialize-Disk -PartitionStyle GPT -PassThru |
  New-Partition -DriveLetter D -UseMaximumSize |
  Format-Volume -FileSystem NTFS -NewFileSystemLabel "Data" -Confirm:$false
```

## 4. Tạo Share & phân quyền

### 4.1. Nguyên tắc

Quyền hiệu lực khi truy cập qua mạng = **giao của Share Permissions và NTFS Permissions** (lấy quyền chặt hơn). Thực hành phổ biến: Share Permissions rộng (`Authenticated Users`), kiểm soát chi tiết bằng **NTFS Permissions**.

| Đối tượng | Share Permission | NTFS Permission |
|---|---|---|
| `D:\Shares` (root share) | Authenticated Users — Change | Authenticated Users — Read & Execute (chỉ thư mục này) |
| `D:\Shares\Sales` | (kế thừa share) | `DL_Sales_Modify` — Modify; tắt inheritance, xóa `Users` |
| | | `Administrators`, `SYSTEM` — Full Control |

### 4.2. Lệnh

```powershell
New-Item -Path "D:\Shares\Sales" -ItemType Directory -Force

# SMB Share
New-SmbShare -Name "CorpShares" -Path "D:\Shares" `
  -ChangeAccess "NT AUTHORITY\Authenticated Users" `
  -FullAccess "BUILTIN\Administrators" `
  -FolderEnumerationMode AccessBased

# NTFS cho thư mục Sales: tắt kế thừa, chỉ DL_Sales_Modify được Modify
icacls "D:\Shares\Sales" /inheritance:r
icacls "D:\Shares\Sales" /grant "BUILTIN\Administrators:(OI)(CI)F" "NT AUTHORITY\SYSTEM:(OI)(CI)F"
icacls "D:\Shares\Sales" /grant "CORP\DL_Sales_Modify:(OI)(CI)M"

Get-SmbShareAccess -Name CorpShares
icacls "D:\Shares\Sales"
```

> `-FolderEnumerationMode AccessBased` (**Access-Based Enumeration**) ẩn những thư mục mà user không có quyền đọc.

## 5. Kiểm tra trên CLIENT01

Đăng nhập `sales01` → ổ `S:` (Corp Shares) được map tự động bởi `GPO_Map_Network_Drives`, bên trong có thư mục `Sales`:

| Network drive S: | Security của share |
|---|---|
| ![Drive S](images/gpo-map-drive-s.png) | ![Share Security](images/fs01-sales-share-permissions.png) |

```powershell
Get-PSDrive S
Test-Path S:\Sales
New-Item S:\Sales\test-sales01.txt -ItemType File   # sales01 có quyền Modify
```
