# ติดตั้ง Centralized Monitoring System ใหม่บน Amazon Linux 2023

คู่มือนี้พาติดตั้งระบบบน **EC2 เครื่องใหม่** ตั้งแต่เตรียมเครื่องจนล็อกอินผ่าน HTTPS ได้ คัดลอกคำสั่งทีละบล็อกตามลำดับ และรอให้แต่ละขั้นสำเร็จก่อนทำขั้นถัดไป คำสั่งใช้ Bash บน Amazon Linux 2023; หลัง clone ให้รันจาก **โฟลเดอร์รากของโปรเจกต์**

| คำที่ใช้ในคู่มือ | หมายถึง |
| --- | --- |
| EC2 หรือ host | เครื่องเซิร์ฟเวอร์ที่รัน Docker |
| container | บริการที่ Docker รันอยู่บน EC2 เช่น PostgreSQL และ Nginx |
| `.env` | ไฟล์เก็บค่าตั้งต้นและรหัสผ่านของเครื่องนี้ |
| migration | คำสั่งสร้าง/ปรับตารางฐานข้อมูลก่อนเปิดบริการ |
| `cms` | ชื่อย่อชั่วคราวของคำสั่ง Docker Compose ในขั้นตอน 4; ไม่ใช่โปรแกรมที่ต้องติดตั้ง |

> ตัวอย่างใช้โดเมน `centralized-monitoring.duckdns.org` ซึ่งเขียนไว้ใน Nginx ของโปรเจกต์ หากใช้โดเมนอื่นให้อ่านหัวข้อ [เปลี่ยนโดเมน](#เปลี่ยนโดเมน) ก่อนออกใบรับรอง

## สิ่งที่ต้องเตรียม

- EC2 Amazon Linux 2023 ที่มีสิทธิ์ `sudo`, Public IP คงที่หรือ DNS ที่อัปเดตตาม IP และพื้นที่สำหรับหลาย container กับฐานข้อมูล
- DNS ของ `centralized-monitoring.duckdns.org` ชี้มายัง EC2 แล้ว
- Security Group ขาเข้า: TCP 22 เฉพาะ IP ผู้ดูแล, TCP 80/443 สำหรับผู้ใช้; **อย่าเปิด** พอร์ต 3000–3007, 3010, 5432–5440, 5672, 8086 หรือ 15672 สู่สาธารณะ เพราะ Compose publish พอร์ตเหล่านี้บน host
- Gmail address และ App Password สำหรับส่งอีเมล: Notification Service ต้องมี `SMTP_USER` และ `SMTP_PASS` ตั้งแต่เริ่ม ไม่เช่นนั้นบริการจะเริ่มไม่ขึ้น
- อีเมลที่จะใช้เป็นบัญชีแอดมินเริ่มต้น

ทำขั้นตอน 1–8 ตามลำดับ หากคำสั่งขึ้น error ให้หยุดที่ขั้นนั้นและดูหัวข้อแก้ปัญหาท้ายหน้า โดยเฉพาะ **ออก TLS certificate ก่อนเริ่ม Nginx**

## 1. ติดตั้งเครื่องมือบน EC2

~~~bash
sudo dnf update -y
sudo dnf install -y git docker nodejs22 nodejs22-npm certbot openssl curl
sudo systemctl enable --now docker
sudo usermod -aG docker "$USER"
~~~

ออกจาก SSH แล้วเข้าใหม่เพื่อรับสิทธิ์กลุ่ม `docker` จากนั้นตรวจ:

~~~bash
docker version
node-22 --version
npm-22 --version
docker compose version
~~~

หาก `docker compose version` ไม่สำเร็จ ให้ติดตั้ง Compose CLI plugin ของ Docker (ตัวอย่างเวอร์ชันจาก [คู่มือ Docker](https://docs.docker.com/compose/install/linux/)):

~~~bash
mkdir -p "$HOME/.docker/cli-plugins"
curl -fSL "https://github.com/docker/compose/releases/download/v5.6.0/docker-compose-linux-$(uname -m)" -o "$HOME/.docker/cli-plugins/docker-compose"
chmod +x "$HOME/.docker/cli-plugins/docker-compose"
docker compose version
~~~

ต้องใช้คำสั่ง `docker compose` ไม่ใช่ `docker-compose` แบบ standalone Nginx ของระบบอยู่ใน container จึงไม่ต้องติดตั้ง Nginx บน host

## 2. Clone โปรเจกต์

~~~bash
git clone -b codex/metric-rule-warning-line https://github.com/Manat47/Centralized-Monitoring-System.git
cd Centralized-Monitoring-System
~~~

ขณะนี้คู่มืออยู่ในกิ่ง `codex/metric-rule-warning-line` จึงระบุ `-b` เพื่อเลือกไฟล์ชุดเดียวกับคู่มือนี้ หากภายหลัง merge เข้า `main` แล้ว สามารถ clone `main` ได้ตามปกติ ถ้าเปิด SSH ใหม่ ให้ `cd` กลับมาที่โฟลเดอร์นี้ก่อนทำขั้นถัดไป

## 3. สร้างคอนฟิกทั้งหมด

เปิดหัวข้อด้านล่างแล้ว **คัดลอกทั้งบล็อกครั้งเดียว** คำสั่ง `cat ... EOF` คือการเขียนไฟล์ `infrastructure/.env`; `openssl rand` สุ่มรหัสผ่านให้เอง ไม่ต้องพิมพ์ค่าทีละตัว ใช้ host port ไม่ซ้ำกันและ `NGINX_PORT=80`

<details>
<summary>เปิดดูคำสั่งสร้างไฟล์ infrastructure/.env</summary>

~~~bash
DOMAIN=centralized-monitoring.duckdns.org
umask 077
cat > infrastructure/.env <<EOF
ASSET_DB_USER=asset_user
ASSET_DB_PASSWORD=$(openssl rand -hex 24)
ASSET_DB_NAME=asset_db
ASSET_DB_PORT=5433
MONITORING_DB_USER=monitoring_user
MONITORING_DB_PASSWORD=$(openssl rand -hex 24)
MONITORING_DB_NAME=monitoring_db
MONITORING_DB_PORT=5434
ALERTING_DB_USER=alerting_user
ALERTING_DB_PASSWORD=$(openssl rand -hex 24)
ALERTING_DB_NAME=alerting_db
ALERTING_DB_PORT=5435
AUTH_DB_USER=auth_user
AUTH_DB_PASSWORD=$(openssl rand -hex 24)
AUTH_DB_NAME=auth_db
AUTH_DB_PORT=5436
NOTIFICATION_DB_USER=notification_user
NOTIFICATION_DB_PASSWORD=$(openssl rand -hex 24)
NOTIFICATION_DB_NAME=notification_db
NOTIFICATION_DB_PORT=5437
SECURITY_REPORT_DB_USER=security_report_user
SECURITY_REPORT_DB_PASSWORD=$(openssl rand -hex 24)
SECURITY_REPORT_DB_NAME=security_report_db
SECURITY_REPORT_DB_PORT=5438
LOG_DB_USER=log_user
LOG_DB_PASSWORD=$(openssl rand -hex 24)
LOG_DB_NAME=log_db
LOG_DB_PORT=5440
INFLUXDB_PORT=8086
INFLUXDB_ADMIN_USER=admin
INFLUXDB_ADMIN_PASSWORD=$(openssl rand -hex 24)
INFLUXDB_ORG=centralized-monitoring
INFLUXDB_BUCKET=server_metrics
INFLUXDB_ADMIN_TOKEN=$(openssl rand -hex 32)
RABBITMQ_USER=monitoring_user
RABBITMQ_PASSWORD=$(openssl rand -hex 24)
RABBITMQ_AMQP_PORT=5672
RABBITMQ_MANAGEMENT_PORT=15672
INTERNAL_SERVICE_SECRET=$(openssl rand -hex 32)
NGINX_PORT=80
DASHBOARD_PUBLIC_URL=https://${DOMAIN}
LOG_INGEST_PUBLIC_URL=
EOF
~~~

</details>

เปิดหัวข้อถัดไปแล้วคัดลอกทั้งบล็อก คำสั่งนี้สร้างไฟล์ของบริการทั้งเจ็ด ตั้ง JWT ให้ตรงกัน และถามอีเมลแอดมินกับ Gmail App Password; รหัสผ่านจะไม่แสดงขณะพิมพ์ ต้องทำ **หลัง** บล็อกแรก

<details>
<summary>เปิดดูคำสั่งสร้างไฟล์ .env ของบริการ</summary>

~~~bash
. infrastructure/.env
JWT_SECRET=$(openssl rand -hex 48)
ADMIN_PASSWORD=$(openssl rand -hex 20)
read -r -p "อีเมลแอดมินเริ่มต้น: " ADMIN_EMAIL
read -r -p "Gmail address สำหรับส่งแจ้งเตือน: " SMTP_USER
read -r -s -p "Gmail App Password: " SMTP_PASS
echo
SMTP_PASS="${SMTP_PASS// /}"
test -n "$ADMIN_EMAIL" && test -n "$SMTP_USER" && test -n "$SMTP_PASS" || { echo "ต้องกรอกอีเมลแอดมินและ Gmail ให้ครบ"; exit 1; }

cat > services/asset-management-service/.env <<EOF
DATABASE_URL=postgresql://${ASSET_DB_USER}:${ASSET_DB_PASSWORD}@127.0.0.1:${ASSET_DB_PORT}/${ASSET_DB_NAME}
EOF
cat > services/monitoring-service/.env <<EOF
DATABASE_URL=postgresql://${MONITORING_DB_USER}:${MONITORING_DB_PASSWORD}@127.0.0.1:${MONITORING_DB_PORT}/${MONITORING_DB_NAME}
EOF
cat > services/alerting-service/.env <<EOF
DATABASE_URL=postgresql://${ALERTING_DB_USER}:${ALERTING_DB_PASSWORD}@127.0.0.1:${ALERTING_DB_PORT}/${ALERTING_DB_NAME}
EOF
cat > services/auth-service/.env <<EOF
DATABASE_URL=postgresql://${AUTH_DB_USER}:${AUTH_DB_PASSWORD}@127.0.0.1:${AUTH_DB_PORT}/${AUTH_DB_NAME}
JWT_ACCESS_SECRET=${JWT_SECRET}
JWT_ACCESS_EXPIRES_IN=15m
REFRESH_TOKEN_EXPIRES_IN_DAYS=7
INITIAL_ADMIN_EMAIL=${ADMIN_EMAIL}
INITIAL_ADMIN_PASSWORD=${ADMIN_PASSWORD}
INITIAL_ADMIN_DISPLAY_NAME=System Administrator
EOF
cat > services/notification-service/.env <<EOF
DATABASE_URL=postgresql://${NOTIFICATION_DB_USER}:${NOTIFICATION_DB_PASSWORD}@127.0.0.1:${NOTIFICATION_DB_PORT}/${NOTIFICATION_DB_NAME}
SMTP_USER=${SMTP_USER}
SMTP_PASS=${SMTP_PASS}
EOF
cat > services/security_report-service/.env <<EOF
DATABASE_URL=postgresql://${SECURITY_REPORT_DB_USER}:${SECURITY_REPORT_DB_PASSWORD}@127.0.0.1:${SECURITY_REPORT_DB_PORT}/${SECURITY_REPORT_DB_NAME}
EOF
cat > services/api-gateway/.env <<EOF
JWT_ACCESS_SECRET=${JWT_SECRET}
EOF
chmod 600 infrastructure/.env services/*/.env
unset JWT_SECRET SMTP_PASS ADMIN_PASSWORD
~~~

</details>

เก็บรหัสผ่านแอดมินจาก `services/auth-service/.env` ไว้ในที่ปลอดภัย หากต้องดูเฉพาะอีเมลและรหัสผ่านบนเครื่อง:

~~~bash
grep -E '^INITIAL_ADMIN_(EMAIL|PASSWORD)=' services/auth-service/.env
~~~

ไฟล์ที่ควรมีหลังขั้นตอนนี้คือ `infrastructure/.env` และ `services/*/.env` ทั้งเจ็ดไฟล์ หากขาดไฟล์ใดให้กลับไปทำบล็อกที่สองก่อนเริ่มระบบ

อย่า commit หรือส่งไฟล์ `.env` หรือภาพหน้าจอที่เห็นรหัสผ่านให้ผู้อื่น ค่า `DATABASE_URL` ใน service `.env` ชี้ `127.0.0.1` และ **host port** สำหรับรัน migration บน EC2; เมื่อเริ่ม container Compose จะกำหนดทับให้ใช้ชื่อ DB container กับพอร์ต 5432 ภายใน ค่า `DASHBOARD_PUBLIC_URL` ใน `infrastructure/.env` จะถูกส่งไปยัง Auth, Gateway และ Notification

## 4. ตรวจคอนฟิกและเริ่มเฉพาะบริการข้อมูล

เพื่อไม่ต้องพิมพ์ชื่อไฟล์ Compose สองไฟล์ซ้ำทุกครั้ง ให้สร้างคำสั่งย่อ `cms` **ครั้งเดียวใน SSH session นี้** เครื่องหมาย `\` หมายถึงคำสั่งเดียวที่เขียนต่อในบรรทัดถัดไป ถ้าออกจาก SSH แล้วกลับมาใหม่ ให้รันบล็อกนี้อีกครั้งก่อนใช้ `cms`

~~~bash
cms() {
  docker compose \
    --env-file infrastructure/.env \
    -f infrastructure/compose.yaml \
    -f infrastructure/compose.prod.yaml \
    --profile proxy "$@"
}
~~~

**4.1 ตรวจคอนฟิก** — พิมพ์คำสั่งนี้ก่อน หากสำเร็จจะไม่มีข้อความและกลับสู่ prompt:

~~~bash
cms config --quiet
~~~

**4.2 เปิดบริการข้อมูล** — คัดลอกทั้งบล็อกนี้ เมื่อสำเร็จ Docker จะแสดงชื่อ container ที่เริ่ม:

~~~bash
cms up -d \
  asset-db monitoring-db alerting-db auth-db \
  notification-db security-report-db log-db \
  influxdb rabbitmq redis
~~~

**4.3 ตรวจสถานะ** — รอให้ PostgreSQL, RabbitMQ และ Redis แสดง `healthy`; InfluxDB ไม่มี healthcheck ใน Compose จึงตรวจด้วย URL ของมัน:

~~~bash
cms ps
curl -fsS http://127.0.0.1:8086/health
~~~

คำสั่ง `curl` ควรแสดงสถานะ InfluxDB เป็น JSON อย่าสั่ง `cms up -d` โดยไม่มีรายชื่อบริการ ณ ขั้นนี้ เพราะจะเริ่ม backend ก่อน migration หากบริการข้อมูลไม่พร้อมให้ดู `cms logs <ชื่อบริการ>` ก่อนทำต่อ

## 5. รัน migration ของฐานข้อมูลใหม่

บล็อกนี้ทำงานซ้ำกับบริการหกตัว: `npm-22 ci` ติดตั้งเครื่องมือของบริการนั้น และ `db:migrate` สร้าง/ปรับตารางฐานข้อมูล หากตัวใดล้มเหลว คำสั่งจะหยุดทันที อย่าข้ามไปขั้นตอน 6:

~~~bash
for service in asset-management-service monitoring-service alerting-service auth-service notification-service security_report-service; do
  echo "Migrating $service"
  (cd "services/$service" && npm-22 ci && npm-22 run db:migrate) || exit 1
done
~~~

`log-service` รัน SQL migration เองเมื่อ container เริ่มในขั้นตอน 7 หาก migration ล้มเหลวให้ตรวจ `DATABASE_URL` และสถานะ DB ก่อนเริ่มระบบต่อ

## 6. ออก TLS certificate ก่อนเปิด Nginx

ตรวจว่า DNS ชี้มายัง EC2 และพอร์ต 80 เปิดอยู่ จากนั้น:

~~~bash
DOMAIN=centralized-monitoring.duckdns.org
sudo certbot certonly --standalone -d "$DOMAIN"
sudo test -f "/etc/letsencrypt/live/$DOMAIN/fullchain.pem"
sudo test -f "/etc/letsencrypt/live/$DOMAIN/privkey.pem"
~~~

Certbot อาจถามอีเมลและการยอมรับเงื่อนไข ให้ทำตามหน้าจอ คำสั่ง `test -f` สองบรรทัดถัดมาจะเงียบเมื่อพบไฟล์ใบรับรอง หากออกใบรับรองไม่ได้ให้ตรวจ DNS, Security Group และ process ที่อาจจับพอร์ต 80

## 7. เริ่ม Production stack และสร้างแอดมิน

คำสั่ง `cms` ที่สร้างในขั้นตอน 4 รวม Compose สองไฟล์และเปิด proxy ไว้แล้ว `up -d --build` สร้าง image และเปิดบริการ; `ps` แสดงสถานะ; `exec` สั่งงานใน container ที่รันอยู่:

~~~bash
cms up -d --build
cms ps
cms exec nginx nginx -t
cms exec auth-service npm run db:bootstrap-admin
~~~

ผลที่ควรเห็น: `cms ps` แสดง Nginx, Dashboard, Gateway และบริการหลักเป็น `running`; `nginx -t` แจ้งว่า config ถูกต้อง; คำสั่งสร้างแอดมินแจ้งว่าสร้างสำเร็จหรือมีบัญชีนี้อยู่แล้ว

ค่า `INITIAL_ADMIN_*` ต้องอยู่ใน `services/auth-service/.env` **ก่อน** คำสั่ง `up` การแก้ `.env` หลังสร้าง container แล้วไม่เปลี่ยน environment ใน container เดิม สคริปต์ bootstrap จะข้ามอีเมลที่มีบัญชีอยู่แล้ว

## 8. ตรวจการใช้งาน

~~~bash
curl -I http://centralized-monitoring.duckdns.org
curl -fsS https://centralized-monitoring.duckdns.org/health
curl -fIs https://centralized-monitoring.duckdns.org/login
curl -fsS https://centralized-monitoring.duckdns.org/api/metrics | head
~~~

HTTP ควร redirect ไป HTTPS; `/health` ยืนยันเพียงว่า **Nginx** ตอบ ส่วน `/api/metrics` ตรวจทางผ่าน Dashboard → Gateway เพิ่ม จากนั้นเปิด `https://centralized-monitoring.duckdns.org/login` และล็อกอินด้วยแอดมินที่สร้างไว้ ตรวจ Dashboard และทดลองสร้าง Asset/Monitoring Target ตามงานที่จะใช้จริง การเปิดหน้า Login ได้อย่างเดียวไม่ยืนยันว่าทุกบริการพร้อม

ถ้าจะเก็บ metrics ของ Linux เครื่องอื่น ให้ติดตั้ง Node Exporter บน **เครื่องปลายทาง** ตาม [README ส่วนเชื่อมต่อ Linux Server](../README.md#เชื่อมต่อ-linux-server) แล้วให้ Monitoring Service เข้าถึง TCP 9100 ผ่าน private network หรือ VPN

## เปลี่ยนโดเมน

ก่อนขั้นตอน 3 และ 6 ให้ใช้โดเมนของคุณแทนค่า `DOMAIN` และแก้ **ทั้งสอง** `server_name` รวมทั้ง `ssl_certificate` และ `ssl_certificate_key` ใน `infrastructure/nginx/nginx.prod.conf` ให้ตรงกับชื่อโดเมนเดียวกัน ค่า `DASHBOARD_PUBLIC_URL` ใน `infrastructure/.env` ต้องเป็น `https://<โดเมนเดียวกัน>` หากแก้หลังสร้าง container ให้รันบล็อกสร้าง `cms` อีกครั้ง แล้วสั่ง `cms up -d --force-recreate`

## คำสั่งที่อาจไม่คุ้น

| คำสั่ง | ใช้ทำอะไรในหน้านี้ |
| --- | --- |
| `sudo` | ทำคำสั่งด้วยสิทธิ์ผู้ดูแล EC2 |
| `dnf install` | ติดตั้งโปรแกรมบน Amazon Linux |
| `cat > ... <<EOF` | สร้างไฟล์คอนฟิกจากข้อความในบล็อกคำสั่ง |
| `openssl rand` | สุ่มรหัสผ่านและ secret โดยไม่ใช้ค่าเดาง่าย |
| `cms up -d` | เปิด container ที่ระบุไว้และปล่อยให้ทำงานเบื้องหลัง |
| `cms ps` | ดูว่าบริการกำลังรันและมี healthcheck ผ่านหรือไม่ |
| `cms exec` | รันคำสั่งภายใน container ที่กำลังทำงาน |
| `curl` | ส่ง HTTP request เพื่อตรวจว่า URL ตอบได้ |
| `npm-22 ci` | ติดตั้ง dependencies ตาม lockfile ก่อน migration |

## แก้ปัญหาที่พบบ่อย

| อาการ | ตรวจอะไร |
| --- | --- |
| `docker compose` ใช้ไม่ได้ | ติดตั้ง Compose CLI plugin ตามขั้นตอน 1 |
| `config --quiet` แจ้งว่า `env_file` หาย | สร้าง service `.env` ทั้งเจ็ดไฟล์ตามขั้นตอน 3 และรันจากโฟลเดอร์ราก |
| Migration ต่อ DB ไม่ได้ | ตรวจ `ps`, host port และ `DATABASE_URL` ใน service `.env` |
| Notification Service restart วน | ตรวจ `SMTP_USER`/`SMTP_PASS` ใน `services/notification-service/.env` |
| Nginx restart วน | ตรวจ certificate, ชื่อโดเมนใน `nginx.prod.conf` และ logs ของ `nginx` |
| เว็บเปิดได้แต่ Login/API ไม่ได้ | ตรวจ JWT ของ Auth/Gateway, `DASHBOARD_PUBLIC_URL` และ logs ของ Auth, Gateway, Dashboard |

ตัวอย่างดู logs:

~~~bash
cms logs --tail=100 nginx auth-service api-gateway notification-service
~~~

## หลังติดตั้ง

- Compose ใช้ named volumes สำหรับ PostgreSQL, InfluxDB, RabbitMQ, Redis และไฟล์รายงาน จัดรอบ backup ก่อนอัปเดตหรือลบเครื่อง
- `cms down` หยุด stack โดยเก็บ volumes; **อย่าเติม `-v`** หากยังต้องใช้ข้อมูลเดิม
- ใบรับรองที่ออกด้วย `--standalone` ต้องใช้พอร์ต 80 อีกครั้งเมื่อ renew ขณะที่ Nginx จับพอร์ตนี้อยู่ จัดช่วงหยุดบริการเพื่อต่ออายุ:

~~~bash
cms stop nginx
sudo certbot renew
cms start nginx
sudo certbot certificates
~~~

ตรวจ HTTPS หลัง renew ขั้นตอนนี้ทำให้เว็บหยุดชั่วคราว; timer ของ Certbot อาจต่ออายุแบบ standalone ไม่สำเร็จขณะพอร์ต 80 ถูกใช้งาน หากต้องการต่ออายุอัตโนมัติโดยไม่หยุดบริการต้องปรับวิธี challenge และ Nginx เพิ่ม

แหล่งอ้างอิง: [AWS: ติดตั้ง Docker บน Amazon Linux 2023](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-docker.html), [AWS: Node.js บน Amazon Linux 2023](https://docs.aws.amazon.com/linux/al2023/ug/nodejs.html), [Docker: Compose plugin](https://docs.docker.com/compose/install/linux/), [Docker: รวม Compose หลายไฟล์](https://docs.docker.com/compose/how-tos/multiple-compose-files/merge/), [Certbot: standalone และ renewal](https://eff-certbot.readthedocs.io/en/stable/using.html)
