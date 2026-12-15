# 08 — Kiểm thử nghiệm thu

[← Zabbix & Telegram](07-zabbix-telegram.md) · [Tiếp: Troubleshooting →](09-troubleshooting.md)

Tài liệu này tổng hợp các kịch bản kiểm thử đã thực hiện trên môi trường lab nhằm xác nhận tính sẵn sàng của dịch vụ lõi, hiệu lực chính sách bảo mật và khả năng cảnh báo sự cố theo thời gian thực.

---

## Tổng hợp kết quả

| # | Kịch bản kiểm thử | Kết quả | Đối tượng kiểm tra |
|---|---|---|---|
| 1 | Cấp phát IP động & đăng ký DDNS | ✅ Pass | CLIENT01, DC01 (DHCP/DNS) |
| 2 | AD Replication & DC Discovery | ✅ Pass | DC01, DC02, CLIENT01 |
| 3 | Bulk User Provisioning & AGDLP | ✅ Pass | DC01 (`OU=CorpUsers`, `GRP_Sales`) |
| 4 | Password, Lockout Policy & GPO Enforcement | ✅ Pass | CLIENT01 (`sales01`) |
| 5 | Tự động map ổ mạng & truy cập File Server | ✅ Pass | CLIENT01 (`S:`), FS01 |
| 6 | Cross-platform Authentication trên Linux | ✅ Pass | ROCKY01 (`sales01@corp.internal`) |
| 7 | Cảnh báo tự động qua Telegram (Problem → Resolved) | ✅ Pass | DC01 (`Spooler`), ROCKY01 (Zabbix), Telegram |

---

## 1. Cấp phát IP động & Dynamic DNS

**Thao tác:** Khởi động `CLIENT01` đã join domain trong mạng `lab-net`, kiểm tra địa chỉ IP được cấp phát từ cụm Windows DHCP và bản ghi DNS tương ứng.

**Kết quả:**
- `CLIENT01` nhận IP `10.10.10.101` thuộc scope `10.10.10.100–.199`.
- Forward Lookup Zone `corp.internal` có đầy đủ bản ghi Host (A) cho cả static infrastructure (`DC01`, `DC02`, `FS01`, `rocky01`) lẫn DHCP client (`CLIENT01`).

| DHCP Address Leases | Forward Lookup Zone `corp.internal` |
|---|---|
| ![DHCP Leases](images/dhcp-scope-leases.png) | ![DNS Records](images/dns-forward-zone-records.png) |

---

## 2. AD Replication & DC Discovery

**Thao tác:** Kiểm tra danh sách Domain Controllers, trạng thái đồng bộ NTDS/SYSVOL trên `DC02` và kiểm tra khả năng định vị DC dự phòng từ máy trạm `CLIENT01`.

```powershell
# Trên DC02
Get-ADDomainController -Filter * | Select-Object Name, IPv4Address, OperatingSystem
repadmin /replsummary
dcdiag /test:replications
```

```cmd
:: Trên CLIENT01
nltest /dsgetdc:corp.internal
```

**Kết quả:**
- `repadmin /replsummary`: **0 fails / 5** giữa `DC01` và `DC02`.
- `dcdiag /test:replications`: `DC02` passed cả `Connectivity` và `Replications` trên toàn bộ partition.
- `nltest /dsgetdc:corp.internal` trên `CLIENT01` trả về `\\DC02.corp.internal` (`10.10.10.11`), xác nhận client định vị và xác thực được với DC dự phòng.

| `repadmin /replsummary` | `dcdiag /test:replications` | `nltest` trên CLIENT01 |
|---|---|---|
| ![repadmin](images/ad-replication-summary.png) | ![dcdiag](images/ad-replication-diagnostic.png) | ![nltest](images/ad-dc02-discovery-client.png) |

---

## 3. Bulk User Provisioning & Security Groups

**Thao tác:** Kiểm tra số lượng tài khoản trong `OU=CorpUsers` và danh sách thành viên nhóm bảo mật `GRP_Sales` sau khi chạy script cấp phát từ CSV.

```powershell
(Get-ADUser -Filter * -SearchBase "OU=CorpUsers,DC=corp,DC=internal").Count
Get-ADGroupMember GRP_Sales | Select-Object Name, SamAccountName
```

**Kết quả:**
- Tổng cộng **30 user** được tạo trong `OU=CorpUsers` (phân bổ theo các OU con `Finance`, `HR`, `IT`, `Sales`).
- Nhóm `GRP_Sales` chứa đầy đủ 8 tài khoản `sales01` → `sales08`.

| OU Sales (ADUC) | Thành viên `GRP_Sales` | Kiểm tra bằng PowerShell |
|---|---|---|
| ![OU Sales](images/ad-ou-sales-users.png) | ![GRP_Sales](images/ad-grp-sales-members.png) | ![30 users](images/test-ad-30users-spooler-restart.png) |

---

## 4. Password Policy & GPO Enforcement

**Thao tác:** Kiểm tra Default Domain Password Policy trên `DC01` và chạy `gpresult /r` khi đăng nhập bằng `CORP\sales01` trên `CLIENT01`.

```powershell
# Trên DC01
Get-GPO -All | Select-Object DisplayName, GpoStatus
Get-ADDefaultDomainPasswordPolicy | Select-Object MinPasswordLength, PasswordHistoryCount, LockoutThreshold
```

```cmd
:: Trên CLIENT01 (đăng nhập CORP\sales01)
gpresult /r
```

**Kết quả:**
- Default Domain Policy: `MinPasswordLength = 10`, `PasswordHistoryCount = 24`, `LockoutThreshold = 5`, `LockoutDuration = 15 minutes`.
- `gpresult /r` cho `CORP\sales01` xác nhận áp dụng đủ 3 User GPO từ `DC01.corp.internal`:
  - `GPO_Desktop_Hardening`
  - `GPO_Disable_USB_Storage`
  - `GPO_Map_Network_Drives`
- Security groups trong token của `sales01` bao gồm cả `GRP_Sales` và `DL_Sales_Modify`.

| GPO & Password Policy (DC01) | `gpresult /r` trên CLIENT01 |
|---|---|
| ![GPO list](images/gpo-list-password-policy.png) | ![gpresult](images/gpo-gpresult-client01-sales01.png) |

---

## 5. Tự động map ổ mạng & File Server

**Thao tác:** Đăng nhập tài khoản `sales01` trên `CLIENT01`, mở File Explorer kiểm tra ổ mạng được map bởi GPO và quyền truy cập thư mục `Sales` trên `FS01`.

**Kết quả:**
- Ổ mạng `Corp Shares (S:)` (dung lượng 14.9 GB — map từ ổ đĩa dữ liệu `vdb` của `FS01`) tự động xuất hiện trong **This PC**.
- Truy cập được thư mục `Sales` bên trong ổ `S:`.

| Ổ mạng `S:` trên CLIENT01 | Thư mục `Sales` & Share Security |
|---|---|
| ![Drive S](images/gpo-map-drive-s.png) | ![Share Security](images/fs01-sales-share-permissions.png) |

---

## 6. Cross-platform Authentication trên Linux

**Thao tác:** Kiểm tra thông tin domain, truy vấn UID/GID và mở phiên làm việc bằng tài khoản AD `sales01@corp.internal` trên `ROCKY01`.

```bash
realm list
id sales01@corp.internal
su - sales01@corp.internal -c "whoami && pwd && id"
```

**Kết quả:**
- `realm list` hiển thị `corp.internal` cấu hình `kerberos-member`, `client-software: sssd`.
- `id sales01@corp.internal` trả về UID `1765601123` kèm đúng các nhóm AD (`domain users`, `grp_sales`, `dl_sales_modify`).
- Phiên đăng nhập thành công và tự động tạo thư mục cá nhân `/home/sales01@corp.internal`.

| `realm list` & `id` | Login bằng `sales01@corp.internal` |
|---|---|
| ![realm](images/rocky01-realm-sssd-id.png) | ![login](images/rocky01-sales01-login.png) |

---

## 7. Cảnh báo tự động qua Telegram

**Thao tác:** Giả lập sự cố dừng dịch vụ **Print Spooler** (`Spooler` — startup type *Automatic*) trên `DC01`, chờ Zabbix phát hiện và đẩy cảnh báo Telegram, sau đó khởi động lại dịch vụ để kiểm tra thông báo khôi phục.

```powershell
# Trên DC01
Stop-Service Spooler
# Chờ ~1 phút để Zabbix trigger kích hoạt và gửi tin nhắn Problem
Start-Service Spooler
```

**Kết quả:**
1. Zabbix Server phát hiện `Spooler` chuyển trạng thái `Stopped (6)` lúc `14:05:59` (Severity: *Average*, Problem ID: `62`) và đẩy ngay tin nhắn **Problem** qua bot Telegram `corp-lab`.
2. Sau khi chạy `Start-Service Spooler`, Zabbix chuyển trạng thái sang **RESOLVED** lúc `14:06:59` và gửi tin nhắn **Resolved in 1m 0s** kèm reply trực tiếp vào cảnh báo gốc.

| Cảnh báo Telegram (Problem → Resolved) | Zabbix Problems Dashboard |
|---|---|
| ![Telegram](images/test-telegram-problem-resolved.png) | ![Recovery](images/zabbix-trigger-spooler-recovery.png) |
