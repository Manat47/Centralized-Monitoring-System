# ติดตั้ง Node Exporter บน Ubuntu/Debian

คำสั่ง `apt` ด้านล่างใช้กับ **เครื่องปลายทาง Ubuntu/Debian** ที่ต้องการเก็บ Server Metrics; Amazon Linux 2023 ใช้ขั้นตอนติดตั้งแพ็กเกจคนละแบบ เครื่องที่รัน Monitoring Service ต้องเชื่อมไปยังพอร์ต `9100` ของเครื่องปลายทางได้

## ขั้นตอน

ติดตั้ง Prometheus Node Exporter บนเครื่องปลายทาง:

```bash
sudo apt update
sudo apt install prometheus-node-exporter -y
sudo systemctl enable prometheus-node-exporter
sudo systemctl restart prometheus-node-exporter
systemctl status prometheus-node-exporter
curl http://localhost:9100/metrics
```

อนุญาต TCP `9100` เฉพาะเครื่องหรือเครือข่ายที่ Monitoring Service ใช้งาน ตัวอย่าง UFW:

```bash
sudo ufw allow from MONITORING_SERVER_IP to any port 9100 proto tcp
```

จากเครื่องที่รัน Monitoring Service ให้ตรวจเส้นทางเครือข่าย:

```bash
curl http://SERVER_IP:9100/metrics
```

จากนั้นลงทะเบียน Server Asset สร้าง Monitoring Target, Verify scrape URL ที่หน้าเว็บแสดง และเปิด Monitoring

ควรให้พอร์ต `9100` อยู่ใน LAN, VPN หรือ private network ตรวจ URL จาก container ของ Monitoring Service ด้วย เพราะการ `curl` ผ่านจาก browser หรือ host อย่างเดียวไม่ยืนยันเส้นทางของ container
