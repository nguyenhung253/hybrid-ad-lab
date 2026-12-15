# 09 — Troubleshooting

[← Kiểm thử](08-testing.md) · [Về README →](../README.md)

Ghi nhận các sự cố thực tế gặp phải trong quá trình dựng lab cùng nguyên nhân gốc rễ và hướng xử lý.

---

## Nạp VirtIO driver trên Windows Server Core

### Triệu chứng
Khi cài đặt Windows Server (đặc biệt trên **Server Core** cho `DC02`, `FS01`) với ổ cứng `vda` và card mạng dùng bus **VirtIO**, trình cài đặt không tìm thấy ổ cứng để phân vùng và sau khi cài xong không có network adapter.

### Nguyên nhân
Bộ cài Windows mặc định không tích hợp sẵn paravirtualized driver của KVM/QEMU (`viostor` cho storage và `NetKVM` cho network).

### Khắc phục
1. Gắn thêm ổ CD-ROM thứ hai chứa ISO **`virtio-win.iso`** vào VM trước khi boot cài đặt.
2. Tại màn hình chọn ổ cứng cài đặt (hoặc mở Command Prompt trong WinPE bằng `Shift + F10`), nạp thủ công storage driver:
   ```cmd
   :: Giả sử ổ E: là virtio-win.iso, hệ điều hành là Windows Server 2022 (2k22)
   drvload E:\amd64\2k22\viostor.inf
   ```
   *(Hoặc chọn **Load driver** trên GUI cài đặt và trỏ tới `E:\amd64\2k22`).*
3. Sau khi cài xong và vào Windows Server Core, nạp thêm network driver (`NetKVM`) và QEMU Guest Agent:
   ```powershell
   pnputil /add-driver E:\NetKVM\2k22\amd64\netkvm.inf /install
   pnputil /add-driver E:\Balloon\2k22\amd64\balloon.inf /install
   ```
4. Kiểm tra lại bằng `Get-NetAdapter` — giao diện `Red Hat VirtIO Ethernet Adapter` xuất hiện và nhận cấu hình IP bình thường.

---

## DSRM password bị từ chối khi promote DC02

### Triệu chứng
Chạy `Install-ADDSDomainController` để nâng cấp `DC02` thành Additional Domain Controller báo lỗi từ chối mật khẩu **Directory Services Restore Mode (DSRM)** dù trước đó mật khẩu tương tự vẫn dùng được khi tạo `DC01`.

### Nguyên nhân
Khi tạo `DC01` (khởi tạo forest mới), **Default Domain Policy** vẫn đang dùng giá trị mặc định (độ dài tối thiểu 7 ký tự). Sau đó chính sách mật khẩu của domain đã được siết chặt lên **`MinPasswordLength = 10`** kèm **Complexity Enabled**. Khi promote `DC02` vào domain có sẵn, tiến trình kiểm tra mật khẩu DSRM theo chính sách hiện hành của domain nên mật khẩu ngắn hơn 10 ký tự bị từ chối.

### Khắc phục
Đặt mật khẩu DSRM mới dài **từ 10 ký tự trở lên**, gồm ít nhất 3 trong 4 nhóm ký tự (chữ hoa, chữ thường, số, ký tự đặc biệt) và chạy lại `Install-ADDSDomainController`.

---

## Network Profile bị nhận nhầm thành Public (NlaSvc)

### Triệu chứng
Sau khi khởi động lại máy chủ thành viên (`FS01`, `DC02`) hoặc máy trạm (`CLIENT01`), các kết nối quản trị từ xa (WinRM, SMB, RPC, AD authentication) đột ngột bị chặn. Kiểm tra `Get-NetConnectionProfile` thấy `NetworkCategory` bị gán thành **`Public`** thay vì **`DomainAuthenticated`**.

### Nguyên nhân
Dịch vụ **Network Location Awareness (`NlaSvc`)** khởi động hoàn tất *trước khi* máy ảo kết nối được tới Domain Controller (do thứ tự khởi động VM hoặc NIC khởi tạo chậm). Khi không truy vấn được LDAP/DNS của domain tại thời điểm boot, Windows tự hạ mức tin cậy card mạng xuống **Public Profile**, kích hoạt các rule chặn mặc định của Windows Defender Firewall.

### Khắc phục
1. Khởi động lại dịch vụ `NlaSvc` sau khi DC đã sẵn sàng:
   ```powershell
   Restart-Service NlaSvc -Force
   Get-NetConnectionProfile   # Xác nhận NetworkCategory chuyển về DomainAuthenticated
   ```
2. Đặt `NlaSvc` sang chế độ **Automatic (Delayed Start)** trên member server để giảm nguy cơ lặp lại khi reboot đồng loạt nhiều VM:
   ```powershell
   Set-Service NlaSvc -StartupType Automatic
   sc.exe config NlaSvc start= delayed-auto
   ```
3. Chuẩn hóa Windows Defender Firewall rules cho dải mạng nội bộ `10.10.10.0/24` (cho phép các cổng quản trị và Zabbix Agent `10050/TCP` từ `10.10.10.20`).

---

## Cảnh báo lệch đồng hồ hệ thống giữa DC01 và Zabbix Server

### Triệu chứng
Trên Zabbix Problems Dashboard xuất hiện cảnh báo mức *Warning* cho `DC01.corp.internal`:
> `Windows: System time is out of sync (diff with Zabbix server > 60s)`

### Nguyên nhân
Trong môi trường ảo hóa KVM, đồng hồ của Windows guest có thể bị trôi (clock drift) nếu PDC Emulator (`DC01`) chưa đồng bộ với nguồn NTP chuẩn hoặc `ROCKY01` và `DC01` đồng bộ từ các nguồn thời gian khác nhau. Độ lệch lớn hơn 5 phút cũng sẽ làm hỏng xác thực **Kerberos**.

### Khắc phục
1. Cấu hình `DC01` (PDC Emulator) đồng bộ NTP chuẩn ra Internet qua OPNsense:
   ```powershell
   w32tm /config /manualpeerlist:"0.pool.ntp.org,0x1 1.pool.ntp.org,0x1" /syncfromflags:manual /reliable:YES /update
   Restart-Service w32time
   w32tm /resync /rediscover
   w32tm /query /status
   ```
2. Cấu hình `ROCKY01` (`chronyd`) đồng bộ trực tiếp theo `DC01` (`10.10.10.10`) để toàn bộ domain Windows và Linux cùng một nguồn thời gian.
