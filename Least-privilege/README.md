# Int'l Computer Security Day — Least Privilege

> **ผู้จัดทำ:** [Piyongkul Tongrujiroj — ดูหน้า Profile](https://kluaykai.github.io/Profile/)

## 1. Keyword ที่เลือก
- **Least privilege** (หลักการให้สิทธิ์น้อยที่สุด)

---

## 2. นิยามตาม CISSP Glossary
> "The practice of only granting a user the minimal permissions necessary to perform their explicit job function."
>
> *อ้างอิง: ISC2 — CISSP Glossary (Student Guide)*

---

## 3. นิยามจากแหล่งอื่นที่น่าเชื่อถือ
> "A security principle that a system should restrict the access privileges of users (or processes acting on behalf of users) to the minimum necessary to accomplish assigned tasks."
>
> *อ้างอิง: NIST Computer Security Resource Center (CSRC) / CNSSI 4009-2022*

---

## 4. คำแปลด้วย GenAI (2 เครื่องมือ)

### Gemini
- **แปลจาก CISSP Glossary:** แนวปฏิบัติที่ให้สิทธิ์แก่ผู้ใช้งานเพียงขั้นต่ำสุดเท่าที่จำเป็นต่อการทำหน้าที่ตามงานที่ระบุไว้อย่างชัดเจนเท่านั้น
- **แปลจาก NIST:** หลักการด้านความปลอดภัยที่ระบบควรจำกัดสิทธิ์การเข้าถึงของผู้ใช้ หรือโปรเซสที่ทำงานแทนผู้ใช้ ให้เหลือเพียงขั้นต่ำสุดที่จำเป็นต่องานที่ได้รับมอบหมาย

### ChatGPT
- **แปลจาก CISSP Glossary:** การกำหนดสิทธิ์ให้ผู้ใช้เฉพาะเท่าที่น้อยที่สุดที่จำเป็นสำหรับปฏิบัติหน้าที่ในงานของตน
- **แปลจาก NIST:** หลักการความปลอดภัยที่ระบบต้องจำกัดสิทธิ์การเข้าถึงของทั้งผู้ใช้และโปรเซสที่ทำงานแทน ให้มีเพียงเท่าที่จำเป็นต่อการทำงานที่ได้รับมอบหมายให้สำเร็จ

---

## 5. ตัวอย่างในโลกความเป็นจริง
- **ชีวิตประจำวัน:** เวลาแชร์ไฟล์หรือโฟลเดอร์บน Google Drive ให้เพื่อนดูงาน ให้ตั้งเป็น **Viewer** (ดูได้อย่างเดียว) แทน **Editor** เพื่อป้องกันการเผลอแก้หรือลบข้อมูลต้นฉบับ
- **การทำงานด้าน IT / Security:** บัญชีผู้ใช้งานทั่วไปหรือผู้ดูแลระบบไม่ควรใช้บัญชีที่มีสิทธิ์สูงสุดทำงานประจำวัน และไม่ควรเปิดสิทธิ์เข้าถึงระบบหรือข้อมูลที่ไม่ได้ใช้ในงาน เพื่อลดความเสียหายหากบัญชีถูกยึดหรือเกิดข้อผิดพลาด

