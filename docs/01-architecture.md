# 01 — Kiến trúc & Chuẩn bị Host

[← Về README](../README.md) · [Tiếp: OPNsense →](02-opnsense.md)

## 1. Phần cứng & Hypervisor

| Thành phần | Thông số |
|---|---|
| CPU | Intel Core i5-10310U (4 cores / 8 threads, hỗ trợ VT-x) |
| RAM | 16 GB |
| Host OS | Fedora 45 (Btrfs) |
| Hypervisor | KVM/QEMU + libvirt, quản lý bằng `virt-manager` / `virsh` |


## 2. Tối ưu Btrfs cho disk image (No Copy-on-Write)

Btrfs mặc định dùng **Copy-on-Write (CoW)**. Khi kết hợp với `qcow2` (bản thân cũng là CoW), mỗi lần ghi bị nhân lên nhiều lần (**write amplification**), gây phân mảnh và giảm hiệu năng I/O của VM.

Giải pháp: tắt CoW (`chattr +C`) cho thư mục chứa image. Thuộc tính này **chỉ có hiệu lực với file tạo mới**, vì vậy cần áp dụng khi thư mục còn trống.

```bash
sudo systemctl stop libvirtd

# Tạo subvolume riêng cho images và tắt CoW
sudo mv /var/lib/libvirt/images /var/lib/libvirt/images.old
sudo btrfs subvolume create /var/lib/libvirt/images
sudo chattr +C /var/lib/libvirt/images

# Chép lại dữ liệu cũ (nếu có) để file mới thừa hưởng thuộc tính No_COW
sudo cp -a --reflink=never /var/lib/libvirt/images.old/. /var/lib/libvirt/images/
sudo rm -rf /var/lib/libvirt/images.old

sudo systemctl start libvirtd

# Kiểm tra: phải thấy cờ 'C'
lsattr -d /var/lib/libvirt/images
```

## 3. Virtual Network

Hệ thống dùng 2 mạng ảo:

| Network | Loại | Dải IP | Vai trò |
|---|---|---|---|
| `default` | NAT (có sẵn của libvirt) | `192.168.122.0/24` | Đường ra Internet cho WAN của OPNsense |
| `lab-net` | Isolated bridge | `10.10.10.0/24` | Mạng nội bộ doanh nghiệp, **không có DHCP của libvirt** |

File định nghĩa `lab-net.xml` — không khai báo `<forward>` (isolated) và không có khối `<dhcp>`:

```xml
<network>
  <name>lab-net</name>
  <bridge name="virbr10" stp="on" delay="0"/>
  <ip address="10.10.10.254" netmask="255.255.255.0"/>
</network>
```

> Địa chỉ `10.10.10.254` cho phép host Fedora truy cập Web GUI của OPNsense và Zabbix để quản trị. Các VM vẫn dùng `10.10.10.1` (OPNsense) làm Default Gateway.

```bash
sudo virsh net-define lab-net.xml
sudo virsh net-autostart lab-net
sudo virsh net-start lab-net
sudo virsh net-list --all
```

## 4. Chuẩn VM

| Hạng mục | Lựa chọn | Lý do |
|---|---|---|
| Disk bus | **VirtIO** (`vda`, `vdb`) | Paravirtualized, I/O nhanh hơn SATA/IDE emulation |
| NIC model | **VirtIO** (`virtio-net`) | Throughput cao, ít CPU overhead |
| Disk format | `qcow2` trên thư mục No_COW | Hỗ trợ snapshot, thin provisioning |
| Windows Server phụ trợ | **Server Core** | Không GUI, tiết kiệm ~1 GB RAM mỗi VM |
| Driver Windows | ISO `virtio-win` | Windows không có sẵn VirtIO driver (xem [Troubleshooting](09-troubleshooting.md)) |

Ví dụ tạo VM Windows Server Core (DC02):

```bash
sudo virt-install \
  --name DC02 \
  --memory 1536 --vcpus 1 \
  --os-variant win2k22 \
  --disk path=/var/lib/libvirt/images/DC02.qcow2,size=30,bus=virtio,format=qcow2 \
  --cdrom /var/lib/libvirt/iso/WinServer2022.iso \
  --disk path=/var/lib/libvirt/iso/virtio-win.iso,device=cdrom \
  --network network=lab-net,model=virtio \
  --graphics spice
```

## 5. Quy hoạch tài nguyên

| VM | vCPU | RAM | Disk |
|---|---|---|---|
| OPNsense | 1 | 1 GB | — |
| DC01 (Desktop Experience) | 2 | 2.5 GB | — |
| DC02 (Server Core) | 1 | 1.5 GB | — |
| FS01 (Server Core) | 1 | 1.5 GB | + 15 GB `vdb` |
| ROCKY01 | 2 | 2 GB | 20 GB |
| CLIENT01 | 2 | 2.5 GB | — |
| **Tổng** | | **11 GB** | |

Còn lại ~5 GB cho Fedora host và overhead của QEMU/KVM.

## 6. Quy hoạch địa chỉ IP & tên miền

| Dải | Mục đích |
|---|---|
| `10.10.10.1` | OPNsense (Default Gateway) |
| `10.10.10.10 – .11` | DC01, DC02 (AD DS / DNS / DHCP) |
| `10.10.10.12` | FS01 |
| `10.10.10.20` | ROCKY01 (Linux member + Zabbix Server) |
| `10.10.10.100 – .199` | DHCP Scope cho workstation |

**Tên miền `corp.internal`** — không dùng `.local` vì hậu tố này được dành cho **mDNS** (RFC 6762). Trên Rocky Linux và Fedora, Avahi/`nss-mdns` sẽ chặn truy vấn `*.local` trước khi tới DNS server, khiến việc join domain và phân giải tên bị lỗi. `.internal` là hậu tố được ICANN dành riêng cho mạng nội bộ.
