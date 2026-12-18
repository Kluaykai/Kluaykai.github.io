# Integrity Checking in Linux

> **ผู้จัดทำ:** [Piyongkul Tongrujiroj — ดูหน้า Profile](https://kluaykai.github.io/profile)  
> **Student ID:** 6730200618

## ขั้นตอนการทดลอง

1. **สร้างไฟล์มาก่อน**
   ```bash
   echo KUSRC >piyongkul.txt
   ```
2. **แสดง content ของไฟล์**
   ```bash
   cat piyongkul.txt
   # Output: KUSRC
   ```
3. **ตรวจสอบค่า Hash (ก่อนแก้ไข)**
   ```bash
   sha256sum piyongkul.txt
   # Output: 1596dc5fabfc20ecf1aefcddb99ba09ce73e44564eeba36ee725c49b59aa4511  piyongkul.txt
   ```
4. **แก้ไขไฟล์**
   ```bash
   echo maykinnarakmakmak > piyongkul.txt
   ```
5. **แสดง content หลังแก้ไข**
   ```bash
   cat piyongkul.txt
   # Output: maykinnarakmakmak
   ```
6. **ตรวจสอบค่า Hash ของไฟล์หลังแก้ไข**
   ```bash
   sha256sum piyongkul.txt
   # Output: af95314ace40240c4565147623151aaf27f95d893454c4d2e1c60e46a6c2dfff  piyongkul.txt
   ```

## ภาพหลักฐานการทดลอง (Screenshot)

![Integrity Checking in Linux](img/integrity-checking-linux.png)
