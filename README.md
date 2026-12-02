# Defect Report Generator

เว็บหน้าเดียวสำหรับสร้างรายงานจอเสีย (Defective Equipment Report) เป็นไฟล์ Word (.docx)
กรอกจำนวนจอ ซีเรียล และรูป แล้วกดสร้างไฟล์ได้เลย ทำงานในเบราว์เซอร์ทั้งหมด ไม่มีการส่งข้อมูลไปเซิร์ฟเวอร์

## วิธีใช้งานบน GitHub Pages
1. อัปโหลด `index.html` และ `README.md` ขึ้น repo
2. Settings → Pages → Source: Deploy from a branch → Branch: `main` / `(root)`
3. เปิดลิงก์ `https://<ชื่อผู้ใช้>.github.io/<ชื่อ repo>/`

## หมายเหตุ
- ใช้ไลบรารี [docx](https://github.com/dolanmiu/docx) 7.8.2 จาก jsDelivr (ต้องมีอินเทอร์เน็ต)
- ข้อมูลที่กรอก (ไม่รวมรูป) จะถูกจำไว้ใน localStorage ของเบราว์เซอร์
