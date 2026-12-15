# 02 — Gateway & Firewall (OPNsense)

[← Kiến trúc](01-architecture.md) · [Tiếp: AD, DNS & DHCP →](03-ad-dns-dhcp.md)

## 1. Mục tiêu

- Làm **Default Gateway** `10.10.10.1` cho toàn bộ lab-net.
- **Outbound NAT** để VM nội bộ ra Internet (cập nhật package, gửi Telegram webhook).
- Không cấp DHCP trên LAN — nhường cho Windows DHCP Server.

## 2. Tạo VM

```bash
sudo virt-install \
  --name OPNsense \
  --memory 1024 --vcpus 1 \
  --os-variant freebsd14.0 \
  --disk path=/var/lib/libvirt/images/OPNsense.qcow2,size=10,bus=virtio \
  --cdrom /var/lib/libvirt/iso/OPNsense-dvd-amd64.iso \
  --network network=default,model=virtio \
  --network network=lab-net,model=virtio \
  --graphics spice
```

| NIC | libvirt network | Interface OPNsense | Địa chỉ |
|---|---|---|---|
| 1 | `default` | **WAN** (`vtnet0`) | DHCP — nhận `192.168.122.94/24`, gateway `192.168.122.1` |
| 2 | `lab-net` | **LAN** (`vtnet1`) | Static `10.10.10.1/24` |

## 3. Cấu hình cơ bản (console)

1. Cài đặt bằng user `installer`, chọn ZFS/UFS, đặt root password.
2. Console menu → **1) Assign interfaces**: `vtnet0` = WAN, `vtnet1` = LAN.
3. Console menu → **2) Set interface IP address** → LAN:
   - IPv4: `10.10.10.1`, subnet `24`
   - Upstream gateway: *none*
   - **Enable DHCP server on LAN: No**
4. Truy cập Web GUI từ host: `https://10.10.10.1`.

## 4. Outbound NAT

**Firewall → NAT → Source NAT (Outbound)** — giữ chế độ **Automatic Source NAT rule generation**. OPNsense tự sinh rule NAT cho `LAN network` đi ra `WAN address`.

![Outbound NAT](images/opnsense-outbound-nat.png)

## 5. Firewall Rules

**Firewall → Rules → LAN** — rule cho phép LAN network truy cập ra ngoài (IPv4 và IPv6):

| Action | Interface | Source | Destination | Mục đích |
|---|---|---|---|---|
| Pass | LAN | LAN net | any | Cho phép VM nội bộ ra Internet |

![Firewall Rules](images/opnsense-firewall-rules.png)

## 6. DNS

DC01/DC02 là DNS server chính của domain. Truy vấn tên miền ngoài được **forward** về OPNsense (Unbound DNS) tại `10.10.10.1`:

```powershell
# Chạy trên DC01 và DC02
Add-DnsServerForwarder -IPAddress 10.10.10.1
```

## 7. Kiểm tra

Dashboard xác nhận WAN nhận IP từ libvirt NAT, LAN chạy ở `10.10.10.1/24`, gateway `WAN_DHCP` active:

![OPNsense Dashboard](images/opnsense-interfaces-wan-lan.png)

```powershell
# Từ một VM Windows trong lab-net
Test-NetConnection 10.10.10.1
Test-NetConnection 1.1.1.1
Resolve-DnsName api.telegram.org
```
