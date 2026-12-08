# พัฒนาระบบในเครื่อง (Windows PowerShell)

## ก่อนเริ่ม

ใช้ Windows PowerShell จากโฟลเดอร์รากของ repository เตรียม Docker Desktop ที่เปิดใช้งาน, Docker Compose, Node.js 22 และ npm คู่มือนี้ใช้ Compose stack สำหรับพัฒนา; การติดตั้ง EC2 พร้อม HTTPS อยู่ที่ [คู่มือ EC2](INSTALL_EC2.md)

เตรียม Gmail address และ App Password สำหรับ `SMTP_USER`/`SMTP_PASS` ก่อนเริ่ม Notification Service ต้องมีสองค่านี้จึงจะเริ่มได้ แม้ยังไม่ส่งอีเมล ส่วน LibreOffice บน host ใช้เฉพาะเมื่อรัน Security Report Service นอก Docker

## การตั้งค่า

สร้าง `infrastructure/.env` โดยคัดลอก [ไฟล์ตัวอย่าง](../infrastructure/.env.example) แล้วเพิ่มกลุ่มฐานข้อมูลที่ยังขาดให้ครบตามตาราง ทุกกลุ่มมีตัวแปร `_USER`, `_PASSWORD`, `_NAME`, `_PORT` เช่น `MONITORING_DB_USER` และ `MONITORING_DB_PORT` รหัสผ่านต้องตรงกับ `DATABASE_URL` ของบริการนั้น

| กลุ่มตัวแปร | USER | NAME | PORT |
| --- | --- | --- | ---: |
| `ASSET_DB` | `asset_user` | `asset_db` | `5433` |
| `MONITORING_DB` | `monitoring_user` | `monitoring_db` | `5434` |
| `ALERTING_DB` | `alerting_user` | `alerting_db` | `5435` |
| `AUTH_DB` | `auth_user` | `auth_db` | `5436` |
| `NOTIFICATION_DB` | `notification_user` | `notification_db` | `5437` |
| `SECURITY_REPORT_DB` | `security_report_user` | `security_report_db` | `5438` |
| `LOG_DB` | `log_user` | `log_db` | `5440` |

เปลี่ยนค่า `change-me` ของฐานข้อมูล, InfluxDB และ RabbitMQ รวมถึง `INTERNAL_SERVICE_SECRET` เป็นค่าของเครื่องนี้ ตั้ง `DASHBOARD_PUBLIC_URL=http://localhost:3010`; `LOG_INGEST_PUBLIC_URL` เว้นว่างได้

สร้างไฟล์บริการตามตารางก่อนรัน Compose บน Windows ให้ `DATABASE_URL` ใช้ `127.0.0.1` และ host port ตามตาราง เพราะ migration รันจาก host; Compose จะกำหนด URL ภายใน container ให้เอง

| ไฟล์ | ค่าที่ต้องมี |
| --- | --- |
| `services/asset-management-service/.env` | `DATABASE_URL` ของ Asset |
| `services/monitoring-service/.env` | `DATABASE_URL` ของ Monitoring |
| `services/alerting-service/.env` | `DATABASE_URL` ของ Alerting |
| `services/auth-service/.env` | `DATABASE_URL` ของ Auth, `JWT_ACCESS_SECRET`, `INITIAL_ADMIN_EMAIL`, `INITIAL_ADMIN_PASSWORD`, `INITIAL_ADMIN_DISPLAY_NAME` |
| `services/notification-service/.env` | `DATABASE_URL` ของ Notification, `SMTP_USER` และ `SMTP_PASS` ของ Gmail |
| `services/security_report-service/.env` | `DATABASE_URL` ของ Security Report |
| `services/api-gateway/.env` | `JWT_ACCESS_SECRET` ค่าเดียวกับ Auth |

รูปแบบ URL เช่น `DATABASE_URL=postgresql://monitoring_user:YOUR_PASSWORD@127.0.0.1:5434/monitoring_db` แทน `YOUR_PASSWORD` ด้วยรหัสของ `MONITORING_DB_PASSWORD` ถ้ารหัสมีอักขระพิเศษใน URL ต้อง URL-encode ก่อน ค่า `JWT_ACCESS_SECRET` ควรเป็นข้อความสุ่มยาวและเหมือนกันใน Auth/Gateway ดูตัวอย่าง Auth ใน [ไฟล์ตัวอย่าง](../services/auth-service/.env.example)

อย่า commit ไฟล์ `.env` หรือเผยแพร่ภาพหน้าจอที่เห็น secret ตรวจ Compose ก่อนรัน:

```powershell
docker compose --env-file infrastructure/.env -f infrastructure/compose.yaml config --quiet
if ($LASTEXITCODE -ne 0) { throw "Compose config failed" }
```

## รัน stack ในเครื่อง

### 1. เริ่ม Data Services

จากโฟลเดอร์หลักของโปรเจกต์:

```powershell
docker compose --env-file infrastructure/.env -f infrastructure/compose.yaml up -d `
  asset-db monitoring-db alerting-db auth-db notification-db security-report-db log-db `
  influxdb rabbitmq redis
```

### 2. ติดตั้ง Dependencies และรัน Migrations

บริการที่ใช้ PostgreSQL มี migrations ของตนเอง บนฐานข้อมูลใหม่ให้กำหนด `DATABASE_URL` ใน `.env` ของแต่ละบริการให้ชี้ไปยัง host port ของฐานข้อมูลนั้น แล้วรัน:

```powershell
$services = @(
  "asset-management-service",
  "monitoring-service",
  "alerting-service",
  "auth-service",
  "notification-service",
  "security_report-service"
)
foreach ($service in $services) {
  npm.cmd --prefix "services/$service" ci
  if ($LASTEXITCODE -ne 0) { throw "npm ci failed: $service" }
  npm.cmd --prefix "services/$service" run db:migrate
  if ($LASTEXITCODE -ne 0) { throw "migration failed: $service" }
}
```

`log-service` ใช้ SQL migration และรัน `db:migrate` ตอน container เริ่มทำงาน บริการอื่นในรายการนี้ไม่ได้รัน Drizzle migration อัตโนมัติใน production container

### 3. เริ่ม Backend และ Web Dashboard

```powershell
docker compose --env-file infrastructure/.env -f infrastructure/compose.yaml up -d --build
docker compose --env-file infrastructure/.env -f infrastructure/compose.yaml ps
```

ทดสอบ API Gateway ได้ที่ `http://localhost:3005/api/metrics` และเปิดเว็บที่ [http://localhost:3010](http://localhost:3010) สร้างบัญชี ADMIN คนแรกหลังบริการเริ่มด้วยค่า `INITIAL_ADMIN_*` ในไฟล์ Auth:

```powershell
docker compose --env-file infrastructure/.env -f infrastructure/compose.yaml exec auth-service npm run db:bootstrap-admin
```

เก็บรหัสผ่านเริ่มต้นจาก `services/auth-service/.env` ให้ปลอดภัย

### 4. รัน Dashboard แบบ Development จากเครื่อง (ทางเลือก)

Compose เริ่ม `web-dashboard` ที่พอร์ต `3010` อยู่แล้ว หากจะใช้ Next.js dev server ให้หยุด container เว็บก่อน:

```powershell
docker compose --env-file infrastructure/.env -f infrastructure/compose.yaml stop web-dashboard
npm.cmd --prefix apps/web-dashboard ci
npm.cmd --prefix apps/web-dashboard run dev
```

### 5. ดู Logs หรือหยุด Stack

```powershell
docker compose --env-file infrastructure/.env -f infrastructure/compose.yaml logs -f
docker compose --env-file infrastructure/.env -f infrastructure/compose.yaml down
```

อย่าเติม `-v` ใน `down` หากยังต้องเก็บ PostgreSQL, InfluxDB, RabbitMQ และ report volumes

## Tests และ Builds

รันคำสั่งจากแพ็กเกจที่แก้ เช่น:

```powershell
# ตัวอย่าง Backend
npm.cmd --prefix services/monitoring-service test -- --runInBand
npm.cmd --prefix services/monitoring-service run build

# Frontend
npm.cmd --prefix apps/web-dashboard run lint
npm.cmd --prefix apps/web-dashboard run build
```

Repository มี unit tests หลายส่วน และแต่ละ NestJS service มีโครงทดสอบ end-to-end เบื้องต้น แต่ผล build หรือ scaffold E2E เพียงอย่างเดียวไม่ใช่หลักฐานว่าทุก flow ของระบบผ่าน ต้องทดสอบกรณีใช้งานจริงแยกต่างหาก
