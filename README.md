# EduPass E-Vote · Prototype แดชบอร์ด (Moodboard Blue 01)

Prototype แดชบอร์ดของ Admin ก.ค.ศ. ตาม User Journey ระบบรับสมัครและเลือกตั้งของ ก.ค.ศ.
เว็บแบบ static (HTML + CSS + JavaScript เล็กน้อย) ไม่ต้อง build · ปรับตามจอ Desktop / Tablet / Mobile

| หน้า | ไฟล์ | กรองได้ |
|---|---|---|
| 1 · แดชบอร์ดรับสมัคร (ระบบ 1) | `registration.html` | สถานะการตรวจสอบ |
| 2 · แดชบอร์ดยืนยันสิทธิ (ระบบ 2) | `verification.html` | สถานะคำร้อง |
| 3 · แดชบอร์ดลงคะแนน (ระบบ 2) | `voting.html` | สังกัด |

ตัวเลข ชื่อคน และชื่อหน่วยงานทั้งหมดเป็นข้อมูลตัวอย่าง

## ดูบนเครื่อง

```bash
npx serve .
```

## Deploy บน Vercel

1. Push repository นี้ขึ้น GitHub
2. ที่ vercel.com เลือก **Add New → Project** แล้ว Import repository นี้
3. Framework Preset: **Other** · Build Command: เว้นว่าง · Output Directory: `.`
4. กด **Deploy** — หน้าแรก (`/`) จะพาไปที่ `/registration`

หรือใช้ CLI: `npx vercel --prod`
