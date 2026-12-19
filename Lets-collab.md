# [ Let's Collab ] งานกลุ่ม SSH

> **ผู้จัดทำ:** [Piyongkul Tongrujiroj — ดูหน้า Profile](https://kluaykai.github.io/profile)  
> **Student ID:** 6730200618

## สรุปรายชื่อสมาชิกและช่องทางการเชื่อมต่อ

| ลำดับ | User ที่สร้างขึ้นเอง | แอป / ระบบที่ใช้ SSH | Terminal (`pts`) | IP ต้นทางใน `who` |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `piyongkul` | PuTTY (Windows) | `pts/0` | `172.20.10.9` |
| 2 | `matnalin` | Terminal / a-Shell (iPadOS) | `pts/1` | `172.20.10.2` |
| 3 | `jakkapat` | Termius (iOS) | `pts/2` | `gateway` |
| 4 | `nathawat` | WebSSH (iPadOS) | `pts/3` | `172.20.10.4` |

## ขั้นตอนการดำเนินการ

1. **สร้าง User ของสมาชิกแต่ละคนด้วยสิทธิ์ `root`**
   ```bash
   useradd piyongkul
   passwd piyongkul
   ```
   *(ดำเนินการสร้าง user และตั้งรหัสผ่านให้ครบทั้ง `piyongkul`, `matnalin`, `jakkapat`, `nathawat`)*

2. **SSH เข้ามาที่เครื่องเซิร์ฟเวอร์เดียวกัน (`172.20.10.3`) จากต่างแอป / ต่างระบบ**
   ```bash
   ssh <username>@172.20.10.3
   ```

3. **ตรวจสอบผู้ที่ล็อกอินอยู่พร้อมกันด้วยคำสั่ง `who`**
   ```text
   [root@localhost ~]# who
   root     tty1         2026-12-19 15:36
   piyongkul pts/0       2026-12-19 15:45 (172.20.10.9)
   matnalin  pts/1       2026-12-19 15:57 (172.20.10.2)
   jakkapat  pts/2       2026-12-19 15:58 (gateway)
   nathawat  pts/3       2026-12-19 16:01 (172.20.10.4)
   ```

## ภาพหลักฐาน (Screenshots)

### 1. ผลลัพธ์คำสั่ง `who` บนเครื่องเซิร์ฟเวอร์
![who output on server](img/ssh-collab-who.jpg)

### 2. `piyongkul` — PuTTY (Windows)
![piyongkul PuTTY Windows](img/ssh-collab-piyongkul.jpg)

### 3. `matnalin` — Terminal (iPadOS)
![matnalin Terminal iPadOS](img/ssh-collab-matnalin.jpg)

### 4. `jakkapat` — Termius (iOS)
![jakkapat Termius iOS](img/ssh-collab-jakkapat.jpg)

### 5. `nathawat` — WebSSH (iPadOS)
![nathawat WebSSH iPadOS](img/ssh-collab-nathawat.jpg)
