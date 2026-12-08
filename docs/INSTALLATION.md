# ติดตั้ง Centralized Monitoring System ใหม่บน Amazon Linux 2023

คู่มือนี้สำหรับผู้ที่ clone repository ลง EC2 เครื่องใหม่และต้องการเปิดระบบผ่าน HTTPS โดยใช้ `infrastructure/compose.yaml` ร่วมกับ `infrastructure/compose.prod.yaml` คำสั่งทั้งหมดใช้ Bash บน Amazon Linux 2023 และหลัง clone ให้รันจาก **โฟลเดอร์รากของ repository**

> ตัวอย่างใช้โดเมน `centralized-monitoring.duckdns.org` ซึ่งเขียนไว้ใน Nginx ของโปรเจกต์ หากใช้โดเมนอื่นให้อ่านหัวข้อ [เปลี่ยนโดเมน](#เปลี่ยนโดเมน) ก่อนออกใบรับรอง

## สิ่งที่ต้องเตรียม

- EC2 Amazon Linux 2023 ที่มีสิทธิ์ `sudo`, Public IP คงที่หรือ DNS ที่อัปเดตตาม IP และพื้นที่สำหรับหลาย container กับฐานข้อมูล
- DNS ของ `centralized-monitoring.duckdns.org` ชี้มายัง EC2 แล้ว
- Security Group ขาเข้า: TCP 22 เฉพาะ IP ผู้ดูแล, TCP 80/443 สำหรับผู้ใช้; **อย่าเปิด** พอร์ต 3000–3007, 3010, 5432–5440, 5672, 8086 หรือ 15672 สู่สาธารณะ เพราะ Compose publish พอร์ตเหล่านี้บน host
- Gmail address และ App Password สำหรับส่งอีเมล: Notification Service ต้องมี `SMTP_USER` และ `SMTP_PASS` ตั้งแต่เริ่ม ไม่เช่นนั้นบริการจะเริ่มไม่ขึ้น
- อีเมลที่จะใช้เป็นบัญชีแอดมินเริ่มต้น

ทำขั้นตอน 1–8 ตามลำดับ โดยเฉพาะ **ออก TLS certificate ก่อนเริ่ม Nginx**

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
git clone https://github.com/Manat47/Centralized-Monitoring-System.git
cd Centralized-Monitoring-System
~~~

ถ้าเปิด SSH ใหม่ ให้ `cd` กลับมาที่โฟลเดอร์นี้ก่อนทำขั้นถัดไป

## 3. สร้างคอนฟิกทั้งหมด

บล็อกแรกสร้าง `infrastructure/.env` ให้ครบทุกฐานข้อมูล โดยสุ่มรหัสผ่านเป็นเลขฐานสิบหกซึ่งใช้ใน URL ได้โดยไม่ต้อง encode ตัวอย่างใช้ host port ไม่ซ้ำกันและ `NGINX_PORT=80`:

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

บล็อกที่สองสร้าง service `.env` ทั้งเจ็ดไฟล์ที่ Compose อ่าน ตั้ง JWT ของ Auth และ Gateway ให้ตรงกัน และสร้าง `DATABASE_URL` สำหรับ migration จาก host คำสั่งจะถามอีเมลแอดมินกับ Gmail credential; ไม่แสดง App Password ขณะพิมพ์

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

เก็บรหัสผ่านแอดมินจาก `services/auth-service/.env` ไว้ในที่ปลอดภัย หากต้องดูเฉพาะอีเมลและรหัสผ่านบนเครื่อง:

~~~bash
grep -E '^INITIAL_ADMIN_(EMAIL|PASSWORD)=' services/auth-service/.env
~~~

อย่า commit หรือส่งไฟล์ `.env` หรือภาพหน้าจอที่เห็นรหัสผ่านให้ผู้อื่น ค่า `DATABASE_URL` ใน service `.env` ชี้ `127.0.0.1` และ **host port** สำหรับรัน migration บน EC2; เมื่อเริ่ม container Compose จะกำหนดทับให้ใช้ชื่อ DB container กับพอร์ต 5432 ภายใน ค่า `DASHBOARD_PUBLIC_URL` ใน `infrastructure/.env` จะถูกส่งไปยัง Auth, Gateway และ Notification

## 4. ตรวจคอนฟิกและเริ่มเฉพาะบริการข้อมูล

~~~bash
docker compose --env-file infrastructure/.env -f infrastructure/compose.yaml -f infrastructure/compose.prod.yaml config --quiet
docker compose --env-file infrastructure/.env -f infrastructure/compose.yaml -f infrastructure/compose.prod.yaml up -d asset-db monitoring-db alerting-db auth-db notification-db security-report-db log-db influxdb rabbitmq redis
docker compose --env-file infrastructure/.env -f infrastructure/compose.yaml -f infrastructure/compose.prod.yaml ps
curl -fsS http://127.0.0.1:8086/health
~~~

PostgreSQL, RabbitMQ และ Redis ที่มี healthcheck ควรแสดง `healthy`; InfluxDB ไม่มี healthcheck ใน Compose นี้จึงตรวจแยกด้วย `curl` อย่าสั่ง `docker compose up -d` โดยไม่มีรายชื่อบริการ ณ ขั้นนี้ เพราะจะเริ่ม backend ก่อน migration หากบริการข้อมูลไม่พร้อมให้ดู `docker compose ... logs <service>` ก่อนทำต่อ

## 5. รัน migration ของฐานข้อมูลใหม่

บริการหกตัวใช้ Drizzle migration จาก host เพราะ production image ไม่มี `drizzle-kit` คำสั่งหยุดทันทีหากตัวใดล้มเหลว:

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

Certbot อาจถามอีเมลและการยอมรับเงื่อนไข ให้ทำตามหน้าจอ หากออกใบรับรองไม่ได้ให้ตรวจ DNS, Security Group และ process ที่อาจจับพอร์ต 80

## 7. เริ่ม Production stack และสร้างแอดมิน

ใช้ Compose **สองไฟล์** ทุกครั้งที่จัดการ stack นี้ เพราะ `compose.prod.yaml` เพิ่ม HTTPS และตั้ง Auth เป็น production:

~~~bash
docker compose --env-file infrastructure/.env -f infrastructure/compose.yaml -f infrastructure/compose.prod.yaml --profile proxy up -d --build
docker compose --env-file infrastructure/.env -f infrastructure/compose.yaml -f infrastructure/compose.prod.yaml --profile proxy ps
docker compose --env-file infrastructure/.env -f infrastructure/compose.yaml -f infrastructure/compose.prod.yaml --profile proxy exec nginx nginx -t
docker compose --env-file infrastructure/.env -f infrastructure/compose.yaml -f infrastructure/compose.prod.yaml exec auth-service npm run db:bootstrap-admin
~~~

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

ก่อนขั้นตอน 3 และ 6 ให้ใช้โดเมนของคุณแทนค่า `DOMAIN` และแก้ **ทั้งสอง** `server_name` รวมทั้ง `ssl_certificate` และ `ssl_certificate_key` ใน `infrastructure/nginx/nginx.prod.conf` ให้ตรงกับชื่อโดเมนเดียวกัน ค่า `DASHBOARD_PUBLIC_URL` ใน `infrastructure/.env` ต้องเป็น `https://<โดเมนเดียวกัน>` หากแก้หลังสร้าง container ให้สั่ง `up -d --force-recreate` พร้อมไฟล์ Compose ทั้งสอง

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
docker compose --env-file infrastructure/.env -f infrastructure/compose.yaml -f infrastructure/compose.prod.yaml --profile proxy logs --tail=100 nginx auth-service api-gateway notification-service
~~~

## หลังติดตั้ง

- Compose ใช้ named volumes สำหรับ PostgreSQL, InfluxDB, RabbitMQ, Redis และไฟล์รายงาน จัดรอบ backup ก่อนอัปเดตหรือลบเครื่อง
- `docker compose down` หยุด stack โดยเก็บ volumes; **อย่าเติม `-v`** หากยังต้องใช้ข้อมูลเดิม
- ใบรับรองที่ออกด้วย `--standalone` ต้องใช้พอร์ต 80 อีกครั้งเมื่อ renew ขณะที่ Nginx จับพอร์ตนี้อยู่ จัดช่วงหยุดบริการเพื่อต่ออายุ:

~~~bash
docker compose --env-file infrastructure/.env -f infrastructure/compose.yaml -f infrastructure/compose.prod.yaml --profile proxy stop nginx
sudo certbot renew
docker compose --env-file infrastructure/.env -f infrastructure/compose.yaml -f infrastructure/compose.prod.yaml --profile proxy start nginx
sudo certbot certificates
~~~

ตรวจ HTTPS หลัง renew ขั้นตอนนี้ทำให้เว็บหยุดชั่วคราว; timer ของ Certbot อาจต่ออายุแบบ standalone ไม่สำเร็จขณะพอร์ต 80 ถูกใช้งาน หากต้องการต่ออายุอัตโนมัติโดยไม่หยุดบริการต้องปรับวิธี challenge และ Nginx เพิ่ม

แหล่งอ้างอิง: [AWS: ติดตั้ง Docker บน Amazon Linux 2023](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-docker.html), [AWS: Node.js บน Amazon Linux 2023](https://docs.aws.amazon.com/linux/al2023/ug/nodejs.html), [Docker: Compose plugin](https://docs.docker.com/compose/install/linux/), [Docker: รวม Compose หลายไฟล์](https://docs.docker.com/compose/how-tos/multiple-compose-files/merge/), [Certbot: standalone และ renewal](https://eff-certbot.readthedocs.io/en/stable/using.html)
