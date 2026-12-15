# Hybrid Enterprise Lab — Active Directory, Linux Integration & Monitoring

Mô phỏng hạ tầng mạng và hệ thống doanh nghiệp (**Windows Server + Linux**) sử dụng **KVM/libvirt**.

Dự án tập trung vào ba mục tiêu cốt lõi:
- **Quản trị danh tính tập trung** với Active Directory Domain Services (`corp.internal`) và Group Policy.
- **Tính sẵn sàng cao cho các dịch vụ lõi**: AD Replication, Secondary DNS và DHCP Failover.
- **Giám sát & cảnh báo tự động** với Zabbix 7.0 LTS và Telegram Bot.


---

## Kiến trúc tổng quan

```mermaid
flowchart TD
    INET((Internet))
    subgraph HOST["Fedora 45 Host (KVM/libvirt)"]
        NAT["libvirt default network<br/>192.168.122.0/24 (NAT)"]
        subgraph LAB["lab-net 10.10.10.0/24 (isolated bridge)"]
            OPN["OPNsense<br/>LAN 10.10.10.1"]
            DC01["DC01<br/>10.10.10.10<br/>AD DS / DNS / DHCP"]
            DC02["DC02 (Core)<br/>10.10.10.11<br/>AD DS / DNS / DHCP Failover"]
            FS01["FS01 (Core)<br/>10.10.10.12<br/>File Server"]
            ROCKY["ROCKY01<br/>10.10.10.20<br/>SSSD + Zabbix Server"]
            CLIENT["CLIENT01<br/>DHCP .100-.199<br/>Windows 10"]
        end
    end
    TG["Telegram Bot API"]

    INET <--> NAT
    NAT <-->|"WAN (DHCP)"| OPN
    OPN --- DC01 & DC02 & FS01 & ROCKY & CLIENT
    DC01 <-->|"AD Replication"| DC02
    ROCKY -.->|"Webhook qua OPNsense"| TG
```

---

## Quy hoạch máy ảo & địa chỉ IP

| VM | Hệ điều hành | Cấu hình IP | Tài nguyên | Vai trò & Dịch vụ |
|---|---|---|---|---|
| **OPNsense** | OPNsense 26.7 | WAN: DHCP (NAT) — LAN: `10.10.10.1/24` | 1 vCPU, 1 GB RAM | Gateway định tuyến Internet, Firewall kiểm soát `lab-net` |
| **DC01** | Windows Server 2022 (Desktop Experience) | `10.10.10.10/24` (Static) | 2 vCPU, 2.5 GB RAM | Primary Domain Controller (`corp.internal`), DNS, Primary DHCP |
| **DC02** | Windows Server 2022 (Server Core) | `10.10.10.11/24` (Static) | 1 vCPU, 1.5 GB RAM | Additional Domain Controller, Secondary DNS, DHCP Failover |
| **FS01** | Windows Server 2022 (Server Core) | `10.10.10.12/24` (Static) | 1 vCPU, 1.5 GB RAM + 15 GB `vdb` | File Server độc lập, phân quyền thư mục mạng `Sales` |
| **ROCKY01** | Rocky Linux 9.9 | `10.10.10.20/24` (Static) | 2 vCPU, 2 GB RAM, 20 GB `qcow2` | Linux Member Server (`realmd`/`SSSD`) & Zabbix 7.0 Server |
| **CLIENT01** | Windows 10 22H2 (Build 19045) | DHCP `10.10.10.100–.199` | 2 vCPU, 2.5 GB RAM | Workstation join domain `CORP`, kiểm thử logon & GPO |

- **Static IP (`10.10.10.1 – .20`):** Hạ tầng lõi (Gateway, Domain Controllers, File Server, Linux/Zabbix Server).
- **Dynamic IP (`10.10.10.100 – .199`):** Máy trạm người dùng cuối qua cụm Windows DHCP Failover tích hợp DDNS.

---

## Tài liệu chi tiết

| # | Tài liệu | Nội dung chính |
|---|---|---|
| 01 | [Kiến trúc & Chuẩn bị Host](docs/01-architecture.md) | KVM/libvirt, Btrfs No_COW (`chattr +C`), `lab-net`, VirtIO, quy hoạch RAM & IP, tên miền `corp.internal` |
| 02 | [Gateway & Firewall (OPNsense)](docs/02-opnsense.md) | Cấu hình WAN/LAN, Outbound NAT, Firewall rules, tắt DHCP trên LAN |
| 03 | [Active Directory, DNS & DHCP Failover](docs/03-ad-dns-dhcp.md) | Promote DC01/DC02 bằng PowerShell, Forward/Reverse DNS, AD Replication, DHCP Failover & DDNS |
| 04 | [Identity Management & Group Policy](docs/04-identity-gpo.md) | Cấu trúc OU, mô hình AGDLP, cấp phát 30 user từ CSV, Password/Lockout Policy, 3 GPO chuyên biệt |
| 05 | [File Server (FS01)](docs/05-file-server.md) | Data disk `vdb` 15 GB, SMB Share + NTFS Permissions, Access-Based Enumeration, auto-map ổ `S:` |
| 06 | [Linux AD Integration (ROCKY01)](docs/06-linux-ad-join.md) | Triển khai tự động bằng `cloud-init`, join domain bằng `realmd`/`SSSD`/Kerberos, auto `mkhomedir` |
| 07 | [Monitoring & Alerting (Zabbix + Telegram)](docs/07-zabbix-telegram.md) | Zabbix 7.0 LTS (LEMP), tuning MariaDB cho 2 GB RAM, Zabbix Agent 2, Telegram Webhook |
| 08 | [Kiểm thử nghiệm thu](docs/08-testing.md) | 7 kịch bản kiểm thử toàn diện kèm ảnh bằng chứng |
| 09 | [Troubleshooting](docs/09-troubleshooting.md) | Nhật ký xử lý sự cố: VirtIO (`drvload`), DSRM password, `NlaSvc` Public Profile, NTP drift |

---

## Kết quả nổi bật

| OPNsense — Gateway & Firewall | DC01 — AD-Integrated DNS | DC01 — OU Structure & GPO Links |
|---|---|---|
| ![OPNsense Dashboard](docs/images/opnsense-interfaces-wan-lan.png) | ![DC01 DNS](docs/images/dns-forward-zone-records.png) | ![DC01 GPO Links](docs/images/gpo-links-corpusers.png) |

| AD Replication (0 fails) | Linux AD Login (`sales01@corp.internal`) |
|---|---|
| ![AD Replication](docs/images/ad-replication-summary.png) | ![Rocky Login](docs/images/rocky01-sales01-login.png) |

| Zabbix 7.0 LTS — Host Monitoring | Telegram Alert (Problem → Resolved) |
|---|---|
| ![Zabbix Hosts](docs/images/zabbix-host-list.png) | ![Telegram Alert](docs/images/test-telegram-problem-resolved.png) |

Xem đầy đủ 7 kịch bản nghiệm thu tại [docs/08-testing.md](docs/08-testing.md).

---

## Cấu trúc thư mục

```text
lab-ad/
├── README.md
├── .gitignore
└── docs/
    ├── 01-architecture.md
    ├── 02-opnsense.md
    ├── 03-ad-dns-dhcp.md
    ├── 04-identity-gpo.md
    ├── 05-file-server.md
    ├── 06-linux-ad-join.md
    ├── 07-zabbix-telegram.md
    ├── 08-testing.md
    ├── 09-troubleshooting.md
    └── images/                 # 29 ảnh bằng chứng triển khai & kiểm thử
```

---

## Công nghệ sử dụng

**Ảo hóa & Mạng**

![Fedora](https://img.shields.io/badge/Fedora_45-51A2DA?style=for-the-badge&logo=fedora&logoColor=white)
![KVM/QEMU](https://img.shields.io/badge/KVM_%2F_QEMU-FF6600?style=for-the-badge&logo=qemu&logoColor=white)
![libvirt](https://img.shields.io/badge/libvirt_%2F_VirtIO-334155?style=for-the-badge&logo=linux&logoColor=white)
![Btrfs](https://img.shields.io/badge/Btrfs_No__COW-0F766E?style=for-the-badge)
![OPNsense](https://img.shields.io/badge/OPNsense_26.7-D94F00?style=for-the-badge&logo=opnsense&logoColor=white)

**Windows Enterprise & Identity**

![Windows Server 2022](https://img.shields.io/badge/Windows_Server_2022-0078D4?style=for-the-badge)
![Active Directory](https://img.shields.io/badge/Active_Directory-005A9E?style=for-the-badge)
![DNS & DHCP Failover](https://img.shields.io/badge/DNS_%26_DHCP_Failover-0284C7?style=for-the-badge)
![Group Policy](https://img.shields.io/badge/Group_Policy_(GPO)-1D4ED8?style=for-the-badge)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge)
![Windows 10](https://img.shields.io/badge/Windows_10_22H2-00A4EF?style=for-the-badge)

**Linux & Giám sát cảnh báo**

![Rocky Linux](https://img.shields.io/badge/Rocky_Linux_9.9-10B981?style=for-the-badge&logo=rockylinux&logoColor=white)
![cloud-init](https://img.shields.io/badge/cloud--init-059669?style=for-the-badge&logo=linux&logoColor=white)
![SSSD Kerberos](https://img.shields.io/badge/realmd_%2F_SSSD_%2F_Kerberos-047857?style=for-the-badge)
![Zabbix](https://img.shields.io/badge/Zabbix_7.0_LTS-D40000?style=for-the-badge)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![PHP-FPM](https://img.shields.io/badge/PHP--FPM-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram_Bot_API-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)
