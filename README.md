# CertiFlow

เว็บสร้างเกียรติบัตรจำนวนมากแบบอัตโนมัติ (ไฟล์เดียว `index.html`)

## เปิดใช้งานในเครื่อง
ดับเบิลคลิก `index.html` หรือรันเซิร์ฟเวอร์ง่าย ๆ:

```
npx serve .
```

## เว็บออนไลน์
เผยแพร่ด้วย GitHub Pages จาก branch `main` (โฟลเดอร์ root)

## Deploy บน Netlify
มี `netlify.toml` พร้อมแล้ว (ไม่มีขั้น build, publish โฟลเดอร์ root)
1. เข้า https://app.netlify.com → **Add new site → Import an existing project**
2. เลือก **GitHub** → repo `CertiFlow`
3. ปล่อยค่า Build command ว่าง, Publish directory = `.` → **Deploy**

หลังจากนั้นทุกครั้งที่ `git push` เว็บบน Netlify จะอัปเดตอัตโนมัติ
