# เกมวันเด็ก ZANA (ภารกิจกล่องของเล่น)

เกมจับคู่การ์ด 5 ด่าน เล่นจบแล้วได้โค้ด ให้คุณแม่ทัก LINE OA รับรางวัล
ขึ้นเป็นเว็บเดี่ยวที่ Netlify project `zanajapantrips` (https://zanajapantrips.netlify.app)

| ไฟล์ | คืออะไร |
|---|---|
| `index.html` | ตัวเกม ไฟล์เดียว HTML/CSS/JS ไม่ต้อง build |
| `og.png` | ภาพแชร์ 1200x630 สำหรับ Facebook / LINE |

## เติมค่าก่อนใช้จริง (`CONFIG` ใน index.html)

| ค่า | ตัวอย่าง |
|---|---|
| `lineOaId` | `'@zana'` (รวม @) |
| `prize` | รางวัล |
| `terms` | เงื่อนไข ขั้นต่ำการซื้อ สินค้าที่ร่วมรายการ |
| `expires` | วันและเวลาหมดเขต เวลาไทย |

ช่องไหนว่าง หน้าจบจะขึ้น "เวอร์ชันทดลอง" ถ้า `lineOaId` ว่าง จะเหลือแค่ปุ่มคัดลอกข้อความ
ปุ่ม LINE เปิด `https://line.me/R/oaMessage/{LINE ID}/?{ข้อความ}` (encode ทั้งสองส่วน)
`code` = `WANDEK2570` ต้องสร้างคูปองชื่อเดียวกันในระบบหน้าร้าน shop.zanadynasty.com

ถ้าผูกโดเมนของตัวเอง ให้แก้ `og:url` และ `og:image` ให้เป็นโดเมนนั้น (ต้องเป็น URL เต็ม)

## ขึ้นเว็บ
ลากโฟลเดอร์ที่มี `index.html` และ `og.png` (หรือ zip) ไปวางที่ Netlify project `zanajapantrips`
การลากวางจะ **แทนที่เว็บเดิมของ project นั้นทั้งหมด**

## ย้อนกลับ
Netlify → Deploys → เลือก deploy ก่อนหน้า → Publish deploy
