# ระบบตรวจสอบสถานะเซิร์ฟเวอร์ (Server Status Monitor)

ระบบสำหรับตรวจสอบสถานะการเชื่อมต่อของเซิร์ฟเวอร์แบบ Real-time

## สมาชิกผู้พัฒนา
- นายชนาดม ราชเจริญ (รหัสนักศึกษา 6814951003)

## วิธีการติดตั้งและรันระบบ
1. Clone repository นี้ไปยังเครื่องคอมพิวเตอร์ของคุณ
2. ตั้งค่าเซิร์ฟเวอร์ที่ต้องการทดสอบใน `config/servers.json`
3. รันคำสั่ง:
   ```bash
   docker-compose up -d
   ผลการทดสอบการทำงาน
ภาพแสดงสถานะระบบตอนปกติ (Online)
Server Online
<img width="1917" height="757" alt="Screenshot 2026-12-04 095115" src="https://github.com/user-attachments/assets/2f22453d-b45c-48ef-a2d0-c5c7fac52134" />

ภาพแสดงสถานะระบบตอนจำลองการล่ม (Offline)
Server Offline ```
![Uploading Screenshot 2026-12-04 095449.png…]()
