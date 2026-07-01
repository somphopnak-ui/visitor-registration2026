# Visitor Registration Dashboard

Static dashboard for GitHub Pages.

## วิธีใช้งานบน GitHub Pages

1. สร้าง repository ใหม่ใน GitHub
2. อัปโหลดไฟล์ในโฟลเดอร์นี้ทั้งหมดไปที่ root ของ repository
3. ไปที่ `Settings` > `Pages`
4. เลือก `Deploy from a branch`
5. เลือก branch `main` และ folder `/root`
6. กด `Save`

หลังจาก deploy เสร็จ GitHub จะให้ URL สำหรับเปิด dashboard เช่น:

`https://USERNAME.github.io/REPOSITORY/`

## ไฟล์หลัก

- `index.html` dashboard พร้อมใช้งาน
- `.nojekyll` ป้องกัน GitHub Pages ประมวลผลด้วย Jekyll

Dashboard นี้แสดงเฉพาะข้อมูลสรุปจากคอลัมน์ `Country` และ `Expertise` ไม่แสดงชื่อ อีเมล หรือข้อมูลติดต่อส่วนบุคคล
