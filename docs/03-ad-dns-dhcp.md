# 03 — Active Directory, DNS & DHCP Failover

[← OPNsense](02-opnsense.md) · [Tiếp: Identity & GPO →](04-identity-gpo.md)

## 1. Mục tiêu

| Thành phần | DC01 (`10.10.10.10`) | DC02 (`10.10.10.11`) |
|---|---|---|
| Edition | Windows Server 2022 — Desktop Experience | Windows Server 2022 — Server Core |
| AD DS | Tạo forest/domain `corp.internal` | Additional Domain Controller |
| DNS | AD-Integrated, Primary | AD-Integrated (replicate từ DC01) |
| DHCP | Primary | Failover partner |

## 2. DC01 — Tạo forest `corp.internal`

### 2.1. Network & hostname

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.10.10.10 -PrefixLength 24 -DefaultGateway 10.10.10.1
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 127.0.0.1
Rename-Computer -NewName DC01 -Restart
```

### 2.2. Promote Domain Controller

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools

Install-ADDSForest `
  -DomainName "corp.internal" `
  -DomainNetbiosName "CORP" `
  -ForestMode WinThreshold `
  -DomainMode WinThreshold `
  -InstallDns `
  -SafeModeAdministratorPassword (Read-Host -AsSecureString "DSRM password")
```

> `WinThreshold` tương ứng Functional Level **Windows Server 2016** (`Windows2016Domain`) — mức cao nhất trên Windows Server 2022.

### 2.3. DNS — Reverse Lookup Zone & Forwarder

```powershell
Add-DnsServerPrimaryZone -NetworkId "10.10.10.0/24" -ReplicationScope Domain
Add-DnsServerForwarder -IPAddress 10.10.10.1

# Bản ghi cho các máy dùng Static IP không tự đăng ký (ví dụ ROCKY01 trước khi join)
Add-DnsServerResourceRecordA -ZoneName "corp.internal" -Name "rocky01" -IPv4Address 10.10.10.20 -CreatePtr
```

![DNS Records](images/dns-forward-zone-records.png)

## 3. DC02 — Additional Domain Controller (Server Core)

Toàn bộ thao tác trên DC02 thực hiện bằng **SConfig** và **PowerShell**.

### 3.1. Network, hostname, DNS client

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.10.10.11 -PrefixLength 24 -DefaultGateway 10.10.10.1
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.10.10.10
Rename-Computer -NewName DC02 -Restart
```

### 3.2. Promote vào domain có sẵn

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools

Install-ADDSDomainController `
  -DomainName "corp.internal" `
  -InstallDns `
  -Credential (Get-Credential "CORP\Administrator") `
  -SafeModeAdministratorPassword (Read-Host -AsSecureString "DSRM password")
```

> DSRM password phải đáp ứng Password Policy của domain (≥ 10 ký tự) — xem [Troubleshooting](09-troubleshooting.md#dsrm-password-bị-từ-chối-khi-promote-dc02).

Sau khi promote, cấu hình DNS client theo best practice — trỏ về **partner DC trước, loopback sau**:

```powershell
# Trên DC02
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.10.10.10,127.0.0.1
# Trên DC01
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.10.10.11,127.0.0.1
```

![DC02 SConfig](images/ad-dc02-sconfig.png)

### 3.3. Kiểm tra replication

```powershell
Get-ADDomainController -Filter * | Select-Object Name, IPv4Address, OperatingSystem
repadmin /replsummary
dcdiag /test:replications
```

| Domain Controllers | `repadmin /replsummary` | `dcdiag` |
|---|---|---|
| ![DCs](images/ad-domain-controllers.png) | ![repadmin](images/ad-replication-summary.png) | ![dcdiag](images/ad-replication-diagnostic.png) |

Kết quả: **0 fails / 5** giữa DC01 → DC02, DC02 passed `Connectivity` và `Replications`.

## 4. DHCP & DHCP Failover

### 4.1. Cài role và authorize trong AD

```powershell
# Trên DC01 và DC02
Install-WindowsFeature DHCP -IncludeManagementTools
Add-DhcpServerInDC          # Authorize DHCP server hiện tại trong AD
Get-DhcpServerInDC
Add-DhcpServerSecurityGroup
Restart-Service DHCPServer
```

### 4.2. Tạo scope trên DC01

```powershell
Add-DhcpServerv4Scope -Name "LAB-Clients" `
  -StartRange 10.10.10.100 -EndRange 10.10.10.199 `
  -SubnetMask 255.255.255.0 -State Active

Set-DhcpServerv4OptionValue -ScopeId 10.10.10.0 `
  -Router 10.10.10.1 `
  -DnsServer 10.10.10.10, 10.10.10.11 `
  -DnsDomain "corp.internal"
```

### 4.3. Dynamic DNS (DDNS)

DHCP Server tự đăng ký/xóa bản ghi A và PTR cho client:

```powershell
Set-DhcpServerv4DnsSetting -ScopeId 10.10.10.0 `
  -DynamicUpdates Always `
  -DeleteDnsRROnLeaseExpiry $true
```

### 4.4. Failover relationship (Load Balance 50/50)

```powershell
Add-DhcpServerv4Failover -ComputerName dc01.corp.internal `
  -Name "DC01-DC02-Failover" `
  -PartnerServer dc02.corp.internal `
  -ScopeId 10.10.10.0 `
  -LoadBalancePercent 50 `
  -MaxClientLeadTime 01:00:00 `
  -AutoStateTransition $true `
  -StateSwitchInterval 00:05:00 `
  -SharedSecret (Read-Host "Shared secret")

Get-DhcpServerv4Failover -ComputerName dc01.corp.internal
```

Scope được replicate sang DC02. Khi một DC offline, DC còn lại tiếp tục cấp phát IP; sau `StateSwitchInterval` sẽ chuyển sang **Partner Down** và tiếp quản toàn bộ address pool.

### 4.5. Kiểm tra

| Server Manager — DC01 | AD DS | DHCP Leases |
|---|---|---|
| ![Roles](images/ad-dc01-server-manager-roles.png) | ![ADDS](images/ad-dc01-adds-status.png) | ![Leases](images/dhcp-scope-leases.png) |

CLIENT01 nhận `10.10.10.101`, và bản ghi DNS `CLIENT01` được DDNS tự tạo.

Client định vị DC qua DNS SRV record — `nltest` trên CLIENT01 trả về DC02, chứng minh DC dự phòng phục vụ xác thực:

```cmd
nltest /dsgetdc:corp.internal
```

![nltest](images/ad-dc02-discovery-client.png)
