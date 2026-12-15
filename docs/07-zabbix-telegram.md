# 07 — Monitoring & Alerting (Zabbix 7.0 + Telegram)

[← Linux AD Integration](06-linux-ad-join.md) · [Tiếp: Kiểm thử →](08-testing.md)

## 1. Kiến trúc

```mermaid
flowchart LR
    subgraph LAB["lab-net 10.10.10.0/24"]
        A1["DC01<br/>Zabbix Agent 2<br/>:10050"]
        subgraph R["ROCKY01 10.10.10.20"]
            ZS["zabbix-server<br/>:10051"]
            DB[("MariaDB")]
            WEB["Nginx + PHP-FPM<br/>:8080"]
            AG["Zabbix Agent 2"]
        end
        OPN["OPNsense<br/>10.10.10.1"]
    end
    TG["Telegram Bot API"]

    ZS -->|"passive check"| A1
    ZS --> AG
    ZS --- DB
    WEB --- DB
    ZS -->|"Webhook HTTPS"| OPN --> TG
```

**Lý do đặt Zabbix Server trên ROCKY01** (thay vì container trên host Fedora):
- Luồng giám sát Agent → Server nằm khép kín trong lab-net.
- Alert ra Internet đi qua OPNsense — đúng mô hình mạng doanh nghiệp.
- Tận dụng VM Linux sẵn có, không tốn thêm RAM cho VM mới.

## 2. Cài đặt Zabbix Server 7.0 LTS (LEMP)

### 2.1. Repository & package

```bash
# Không lấy zabbix từ EPEL để tránh xung đột phiên bản
sudo sed -i '/^\[epel\]/a excludepkgs=zabbix*' /etc/yum.repos.d/epel.repo 2>/dev/null || true

sudo rpm -Uvh https://repo.zabbix.com/zabbix/7.0/rocky/9/x86_64/zabbix-release-latest-7.0.el9.noarch.rpm
sudo dnf clean all

sudo dnf install -y zabbix-server-mysql zabbix-web-mysql zabbix-nginx-conf \
  zabbix-sql-scripts zabbix-selinux-policy zabbix-agent2 mariadb-server
```

### 2.2. MariaDB

```bash
sudo systemctl enable --now mariadb
sudo mysql_secure_installation
```

```sql
CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;
CREATE USER 'zabbix'@'localhost' IDENTIFIED BY '<DB_PASSWORD>';
GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix'@'localhost';
SET GLOBAL log_bin_trust_function_creators = 1;
```

```bash
zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | \
  mysql --default-character-set=utf8mb4 -uzabbix -p zabbix

sudo mysql -e "SET GLOBAL log_bin_trust_function_creators = 0;"
```

### 2.3. Tuning MariaDB cho VM 2 GB RAM

`/etc/my.cnf.d/zabbix-tuning.cnf`:

```ini
[mysqld]
innodb_buffer_pool_size = 384M
innodb_log_file_size    = 64M
innodb_flush_log_at_trx_commit = 2
max_connections         = 100
```

| Thành phần | RAM ước tính |
|---|---|
| Rocky Linux (minimal, không GUI) | 300–400 MB |
| MariaDB (`innodb_buffer_pool_size` 256–512 MB) | ~500 MB |
| zabbix-server + Nginx + PHP-FPM | ~300 MB |
| SSSD, chronyd, agent | ~100 MB |

Với 5–6 host giám sát, tổng mức sử dụng nằm trong 2 GB.

### 2.4. Zabbix Server & Frontend

```bash
# /etc/zabbix/zabbix_server.conf
sudo sed -i 's/^# DBPassword=/DBPassword=<DB_PASSWORD>/' /etc/zabbix/zabbix_server.conf

# /etc/nginx/conf.d/zabbix.conf — Web frontend chạy port 8080
sudo sed -i 's/^#\s*listen\s*8080;/        listen 8080;/' /etc/nginx/conf.d/zabbix.conf
sudo sed -i 's/^#\s*server_name\s*example.com;/        server_name rocky01.corp.internal;/' /etc/nginx/conf.d/zabbix.conf

sudo firewall-cmd --permanent --add-port={8080,10051}/tcp
sudo firewall-cmd --reload

sudo systemctl enable --now zabbix-server zabbix-agent2 nginx php-fpm
```

Truy cập `http://10.10.10.20:8080` để hoàn tất setup wizard (DB connection, Zabbix server name `Corp-Lab`).

## 3. Zabbix Agent 2 trên Windows

Cài bằng MSI ở chế độ silent (ví dụ trên DC01):

```powershell
msiexec /i zabbix_agent2-7.0-windows-amd64-openssl.msi /qn /l*v C:\zabbix-install.log `
  SERVER=10.10.10.20 `
  SERVERACTIVE=10.10.10.20 `
  HOSTNAME=DC01.corp.internal

New-NetFirewallRule -DisplayName "Zabbix Agent 2" -Direction Inbound `
  -Protocol TCP -LocalPort 10050 -RemoteAddress 10.10.10.20 -Action Allow

Get-Service "Zabbix Agent 2"
```

Trên Zabbix frontend: **Data collection → Hosts → Create host**

| Thuộc tính | Giá trị |
|---|---|
| Host name | `DC01.corp.internal` |
| Templates | `Windows by Zabbix agent` |
| Interface | Agent — `10.10.10.10:10050` |

Template `Windows by Zabbix agent` thu thập CPU, memory, disk, network và dùng **Low-Level Discovery** để tự tạo trigger cho các Windows Service có startup type *Automatic* (ví dụ `Spooler`).

| Host List | Zabbix Agent 2 service trên DC01 |
|---|---|
| ![Hosts](images/zabbix-host-list.png) | ![Agent2](images/zabbix-agent2-dc01.png) |

## 4. Cảnh báo qua Telegram

### 4.1. Tạo Telegram Bot

1. Chat với **@BotFather** → `/newbot` → nhận **Bot API Token**.
2. Gửi `/start` cho bot (hoặc thêm bot vào group quản trị).
3. Lấy **Chat ID**:
   ```bash
   curl -s "https://api.telegram.org/bot<BOT_TOKEN>/getUpdates" | jq '.result[].message.chat.id'
   ```

> Bot Token và Chat ID là thông tin nhạy cảm — **không commit lên Git**.

### 4.2. Cấu hình trên Zabbix

| Bước | Menu | Cấu hình |
|---|---|---|
| 1 | **Alerts → Media types → Telegram** | Parameter `api_token` = `<BOT_TOKEN>`, `api_parse_mode` = (trống), **Enabled** |
| 2 | **Users → Users → Admin → Media** | Type: Telegram, Send to: `<CHAT_ID>`, severity: tất cả |
| 3 | **Alerts → Actions → Trigger actions** | Bật action *Report problems to Zabbix administrators*, **Operations** và **Recovery operations** gửi qua Telegram |

Nút **Test** trong Media type gửi tin nhắn thử để xác nhận kết nối từ ROCKY01 → OPNsense → Telegram API.

### 4.3. Luồng cảnh báo

```mermaid
sequenceDiagram
    participant Admin
    participant DC01
    participant Zabbix as Zabbix Server
    participant TG as Telegram

    Admin->>DC01: Stop-Service Spooler
    Zabbix->>DC01: service.info[Spooler]
    DC01-->>Zabbix: Stopped (6)
    Zabbix->>TG: Problem: "Spooler" is not running
    Admin->>DC01: Start-Service Spooler
    Zabbix->>DC01: service.info[Spooler]
    DC01-->>Zabbix: Running (0)
    Zabbix->>TG: Resolved in 1m 0s
```

Kết quả kiểm thử: xem [08 — Kiểm thử](08-testing.md#7-cảnh-báo-tự-động-qua-telegram).
