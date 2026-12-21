# [ Let's Collab ] งานกลุ่ม SSH

งานกลุ่มให้สมาชิกทุกคนสร้าง User เป็นชื่อของตัวเอง และ SSH เข้ามาอยู่ร่วมกันบนเซิร์ฟเวอร์เครื่องเดียวกันพร้อมกันจากต่างแอป/ระบบ แล้วตรวจสอบด้วยคำสั่ง `who`

## ภาพรวมระบบ

| รายการ | ค่าที่ใช้ |
| :--- | :--- |
| เซิร์ฟเวอร์ | CentOS Linux 7 (Core) บน VirtualBox |
| IP เซิร์ฟเวอร์ | `172.20.10.3` |
| พอร์ต SSH | `22` |
| เครือข่าย | Wi-Fi / Hotspot วงเดียวกัน (VirtualBox Bridged Adapter) |
| คำสั่งเชื่อมต่อ | `ssh <user>@172.20.10.3` |

## สมาชิกและช่องทางการเชื่อมต่อ

| User | แอป / ระบบที่ใช้ SSH | Terminal | IP ต้นทาง (`who`) |
| :--- | :--- | :--- | :--- |
| `jakkapat` | Termius (iOS) | `pts/0` | `172.20.10.1` |
| `matnalin` | a-Shell (iPadOS) | `pts/1` | `172.20.10.2` |
| `piyongkul` | PuTTY (Windows) | `pts/2` | `172.20.10.9` |
| `nathawat` | WebSSH (iPadOS) | `pts/3` | `172.20.10.4` |

## วิธีที่ทำ

1. **สร้าง User ตามชื่อของสมาชิกแต่ละคนและตั้งรหัสผ่านบนเซิร์ฟเวอร์:**
   ```bash
   useradd piyongkul && passwd piyongkul
   useradd matnalin && passwd matnalin
   useradd jakkapat && passwd jakkapat
   useradd nathawat && passwd nathawat
   ```
2. **ตั้งค่า SSH Server ให้แสดงหมายเลข IP ต้นทางจริงใน `who`:**
   ตั้งค่า `UseDNS no` ใน `/etc/ssh/sshd_config` แล้วรีสตาร์ทบริการ SSH
   ```bash
   sed -i 's/^#*UseDNS.*/UseDNS no/' /etc/ssh/sshd_config
   systemctl restart sshd
   ```
3. **เชื่อมต่อพร้อมกันจากต่างแอป / ระบบ:**
   สมาชิกแต่ละคนเชื่อมต่อ `ssh <user>@172.20.10.3` จากแอปและอุปกรณ์ของตนเองพร้อมกัน แล้วตรวจสอบด้วยคำสั่ง `whoami` และ `who`

## หลักฐานการใช้งาน

### 1. การสร้าง User ของสมาชิกทั้ง 4 คนบนเซิร์ฟเวอร์
![การสร้าง User บนเซิร์ฟเวอร์](img/ssh-collab-useradd.png)

### 2. ผลลัพธ์ `hostname -I` และ `who` บนเซิร์ฟเวอร์ (`172.20.10.3`)
![ผลลัพธ์ who บนเซิร์ฟเวอร์](img/ssh-collab-who.png)

### 3. มุมมองจากฝั่งผู้ใช้งานแต่ละคน

#### `piyongkul` — PuTTY (Windows)
![piyongkul PuTTY Windows](img/ssh-collab-piyongkul.png)

#### `matnalin` — a-Shell (iPadOS)
![matnalin a-Shell iPadOS](img/ssh-collab-matnalin.jpg)

#### `jakkapat` — Termius (iOS)
![jakkapat Termius iOS](img/ssh-collab-jakkapat.jpg)

#### `nathawat` — WebSSH (iPadOS)
![nathawat WebSSH iPadOS](img/ssh-collab-nathawat.jpg)
