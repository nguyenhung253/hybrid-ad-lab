# 06 — Linux Integration vào Active Directory (ROCKY01)

[← File Server](05-file-server.md) · [Tiếp: Zabbix & Telegram →](07-zabbix-telegram.md)

## 1. Mục tiêu

- Triển khai VM Rocky Linux 9 tự động bằng **cloud-init** (hostname, Static IP, DNS, SSH key).
- Join domain `corp.internal` bằng **realmd + SSSD + adcli** (Kerberos).
- AD user đăng nhập SSH/console bằng `user@corp.internal`, **home directory tạo tự động**.

## 2. Triển khai bằng cloud-init

### 2.1. `user-data`

```yaml
#cloud-config
hostname: rocky01
fqdn: rocky01.corp.internal
manage_etc_hosts: true
timezone: Asia/Ho_Chi_Minh

users:
  - name: labadmin
    groups: wheel
    sudo: ALL=(ALL) NOPASSWD:ALL
    shell: /bin/bash
    ssh_authorized_keys:
      - ssh-ed25519 AAAA... labadmin@fedora

package_update: true
packages:
  - realmd
  - sssd
  - oddjob
  - oddjob-mkhomedir
  - adcli
  - samba-common-tools
  - krb5-workstation
  - chrony
```

### 2.2. `network-config` (Netplan v2)

```yaml
version: 2
ethernets:
  eth0:
    match:
      driver: virtio_net
    addresses: [10.10.10.20/24]
    routes:
      - to: default
        via: 10.10.10.1
    nameservers:
      search: [corp.internal]
      addresses: [10.10.10.10, 10.10.10.11]
```

### 2.3. Tạo VM từ Rocky GenericCloud image

```bash
cd /var/lib/libvirt/images
sudo cp Rocky-9-GenericCloud-Base.latest.x86_64.qcow2 ROCKY01.qcow2
sudo qemu-img resize ROCKY01.qcow2 20G

sudo virt-install \
  --name ROCKY01 \
  --memory 2048 --vcpus 2 \
  --os-variant rocky9 \
  --disk path=/var/lib/libvirt/images/ROCKY01.qcow2,bus=virtio \
  --network network=lab-net,model=virtio \
  --cloud-init user-data=user-data,network-config=network-config \
  --import --noautoconsole
```

## 3. Join domain

### 3.1. Điều kiện trước khi join

```bash
# DNS phải phân giải được SRV record của domain
dig +short _ldap._tcp.corp.internal SRV
# Đồng bộ thời gian với DC (Kerberos chỉ cho phép lệch tối đa 5 phút)
sudo sed -i 's/^pool .*/server 10.10.10.10 iburst/' /etc/chrony.conf
sudo systemctl restart chronyd && chronyc sources
```

### 3.2. Discover & join

```bash
sudo realm discover corp.internal
sudo realm join -U Administrator corp.internal \
  --computer-ou="OU=CorpServers,DC=corp,DC=internal"

# Bật tự động tạo home directory khi user logon lần đầu
sudo authselect select sssd with-mkhomedir --force
sudo systemctl enable --now oddjobd
```

`realm join` tự động: tạo computer account trong AD, sinh `/etc/krb5.keytab`, cấu hình `/etc/sssd/sssd.conf` và PAM/NSS.

### 3.3. `/etc/sssd/sssd.conf` (sinh tự động)

```ini
[sssd]
domains = corp.internal
config_file_version = 2
services = nss, pam

[domain/corp.internal]
default_shell = /bin/bash
krb5_store_password_if_offline = True
cache_credentials = True
krb5_realm = CORP.INTERNAL
realmd_tags = manages-system joined-with-adcli
id_provider = ad
fallback_homedir = /home/%u@%d
ad_domain = corp.internal
use_fully_qualified_names = True
ldap_id_mapping = True
access_provider = ad
```

- `use_fully_qualified_names = True` → đăng nhập bằng `sales01@corp.internal`.
- `ldap_id_mapping = True` → UID/GID được map từ SID của AD (dải `1765600000+`), không cần cấu hình POSIX attributes trên AD.

## 4. Kiểm tra

```bash
hostnamectl
realm list
id sales01@corp.internal
su - sales01@corp.internal -c "whoami && pwd && id"
ssh sales01@corp.internal@rocky01.corp.internal
```

| `realm list` + `id` | Đăng nhập bằng domain account |
|---|---|
| ![realm](images/rocky01-realm-sssd-id.png) | ![login](images/rocky01-sales01-login.png) |

Kết quả:
- `configured: kerberos-member`, `client-software: sssd`, `server-software: active-directory`.
- `sales01@corp.internal` có UID `1765601123`, là thành viên `grp_sales` và `dl_sales_modify` — group membership AD được ánh xạ đầy đủ sang Linux.
- Home directory `/home/sales01@corp.internal` được tạo tự động.
