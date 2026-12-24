# Dispatch Room Bot (ห้องจ่ายงาน)

บอทจ่ายงานและติดตามงานบน Telegram สร้างด้วย [n8n](https://n8n.io) ใช้ Google Sheets เป็นฐานข้อมูล
พิมพ์คำสั่งในกลุ่ม กรอกฟอร์มเว็บ แล้วบอทจะสร้าง Topic (ห้องงาน) ติดตามสถานะ แจ้งเตือน และสรุปผลบน Dashboard

## ตัวอย่างหน้าจอ (ข้อมูลสมมติ)

### ฟอร์มมอบหมายงาน
![ฟอร์มมอบหมายงาน](docs/form.png)

### Dashboard
![Dashboard](docs/dashboard.png)

## สารบัญ
- [ความสามารถ](#ความสามารถ)
- [ภาพรวมการทำงาน](#ภาพรวมการทำงาน)
- [โครงสร้างไฟล์](#โครงสร้างไฟล์)
- [การติดตั้ง](#การติดตั้ง)
- [วิธีใช้งาน](#วิธีใช้งาน)
- [โครงสร้าง Google Sheet](#โครงสร้าง-google-sheet)
- [Webhook](#webhook)
- [การปรับแต่ง](#การปรับแต่ง)
- [แก้ปัญหาเบื้องต้น](#แก้ปัญหาเบื้องต้น)
- [ความปลอดภัยและข้อจำกัด](#ความปลอดภัยและข้อจำกัด)

## ความสามารถ
- รับคำสั่ง `#PROJECT_A`, `#PROJECT_B`, `#PROJECT_C` เฉพาะใน Topic ที่อนุญาต
- ฟอร์มมอบหมายงาน: ผู้พัฒนา ชื่องาน วันเริ่ม วันสิ้นสุด และรายละเอียด
- สร้าง Topic ใหม่พร้อมรายละเอียดงาน และส่งลิงก์ห้องกลับไปยังคนสั่ง
- เปลี่ยนไอคอน Topic ตามสถานะ (‼️ งานใหม่, ✍️ กำลังดำเนินการ, ✅ เสร็จแล้ว)
- ส่งงานด้วย `#success` และตรวจรับ/ปิดห้องด้วย `#fix` โดยแยกสิทธิ์กัน
- แจ้งเตือนเวลา 09:00: งานที่จะเริ่มภายใน 7 วัน และงานที่ครบหรือเลยกำหนด
- เตือนทุกวันเมื่อถึงวันเริ่มพัฒนาแล้วแต่ยังไม่มีคนรับงาน
- สร้างงานจาก Dashboard ได้ โดยเลือกโปรเจกต์และผู้พัฒนาในฟอร์ม
- Dashboard: ตัวกรอง KPI กราฟ ตารางสรุป และส่งสรุปรายผู้พัฒนาเข้า Telegram

## ภาพรวมการทำงาน

```mermaid
flowchart TD
    A["พิมพ์ #โปรเจกต์ ชื่องาน"] --> B{"Topic อยู่ใน AllowedRooms?"}
    B -- ไม่ใช่ --> X["บอทไม่ตอบ"]
    B -- ใช่ --> C["บอทส่งลิงก์ฟอร์ม"]
    C --> D["กรอกและส่งฟอร์ม"]
    D --> E["สร้าง Topic + บันทึกชีต (OPEN)"]
    E --> F["มีข้อความแรกในห้อง (In Progress)"]
    F --> G["ผู้พัฒนาพิมพ์ #success (รอตรวจรับ)"]
    G --> H["ผู้ตรวจรับพิมพ์ #fix (COMPLETE)"]
    H --> I["ปิด Topic"]
```

## โครงสร้างไฟล์

```
.
├── README.md
├── .gitignore
├── sheet-template.xlsx            # แม่แบบชีต (มีแต่หัวคอลัมน์)
└── workflows/
    └── dispatch-room-bot.json     # workflow สำหรับ import เข้า n8n
```

## การติดตั้ง

### สิ่งที่ต้องมี
- n8n ที่เข้าถึงได้ผ่าน HTTPS (Telegram ต้องเรียก webhook ได้)
- Telegram Bot และกลุ่มแบบ Supergroup ที่เปิดใช้ Topics
- Google Cloud Service Account ที่เปิดใช้ Google Sheets API

### 1. สร้าง Telegram Bot
1. คุยกับ [@BotFather](https://t.me/BotFather) ใช้ `/newbot` แล้วเก็บ token ไว้
2. ใช้ `/setprivacy` แล้วเลือก **Disable** เพื่อให้บอทเห็นข้อความทั่วไปในกลุ่ม
3. เพิ่มบอทเข้ากลุ่ม ตั้งเป็น Admin และให้สิทธิ์ **Manage Topics**

### 2. เตรียม Google Sheet
1. อัปโหลด `sheet-template.xlsx` ขึ้น Google Drive แล้วเปิดเป็น Google Sheets
2. แชร์ชีตให้อีเมลของ Service Account แบบ **Editor**
3. คัดลอก Sheet ID จาก URL: `https://docs.google.com/spreadsheets/d/<GOOGLE_SHEET_ID>/edit`

### 3. Import workflow
ใน n8n เลือก **Import from File** แล้วเลือก `workflows/dispatch-room-bot.json`

### 4. สร้าง Credentials ใน n8n
| ประเภท | ใช้กับ node |
|---|---|
| Telegram API (ใส่ bot token) | `Telegram Trigger (#งาน)` และ node `Telegram - ...` ทุกตัว รวมถึง `Bot Reply with Form Link` |
| Google Service Account | node `Google Sheets - ...` และ `Update Sheet (...)` ทุกตัว |

### 5. แทนที่ค่า placeholder

| Placeholder | ความหมาย | ตำแหน่ง |
|---|---|---|
| `<TELEGRAM_BOT_TOKEN>` | token จาก BotFather | URL ของ node HTTP Request ทุกตัว |
| `<GOOGLE_SHEET_ID>` | ID ของชีต | node Google Sheets ทุกตัว |
| `<YOUR_N8N_DOMAIN>` | โดเมน n8n (ไม่ต้องใส่ `https://`) | `Code - ตรวจคำสั่ง # และแยกข้อมูล` |
| `<NOTIFY_CHAT_ID>` | chat ID ของกลุ่มแจ้งเตือน (ขึ้นต้น `-100`) | node แจ้งเริ่มงาน และส่งสรุปผู้พัฒนา |
| `<NOTIFY_THREAD_ID>` | ID ของ Topic แจ้งเตือน | node เดียวกับด้านบน |
| `<DISPATCH_THREAD_ID>` | ID ของ Topic ที่รับลิงก์ห้องของงานที่สร้างจาก Dashboard | `Telegram - แจ้งลิงก์ห้อง (จาก Dashboard)` |

จากลิงก์ Topic `https://t.me/c/1234567890/5` จะได้ chat ID `-1001234567890` และ thread ID `5`

วิธีง่ายที่สุดคือแก้ในสำเนาไฟล์ JSON บนเครื่องด้วย Find & Replace ก่อน import และ **ห้าม commit สำเนานั้น**

### 6. ตั้งค่า Timezone และเปิดใช้งาน
1. ตั้ง timezone ของ workflow เป็น `Asia/Bangkok`
2. กรอกแท็บ `AllowedRooms` และ `Developers`
3. กด **Activate**

## วิธีใช้งาน

### สร้างงาน
พิมพ์ใน Topic ที่อนุญาต (พิมพ์ใน General ไม่ได้):

```
#PROJECT_A ปรับหน้ารายงานยอดขาย
```

กดลิงก์ที่บอทส่งให้ กรอกฟอร์ม แล้วกด **สร้างห้องงาน** ชื่องานหลังคำสั่งจะถูกเติมในฟอร์มให้ (ไม่ใส่ก็ได้)

### ส่งงานและปิดงาน

| คำสั่ง | ผู้พัฒนา (อยู่ในแท็บ `Developers`) | คนอื่น |
|---|---|---|
| `#success` | บันทึกการส่งงาน และแท็กผู้สร้างงานให้ตรวจรับ | บอทแจ้งว่าใช้ได้เฉพาะผู้พัฒนา |
| `#fix` | บอทแจ้งว่าปิดงานเองไม่ได้ | ปิดงานและปิด Topic ทันที |

> ใครที่ไม่อยู่ในแท็บ `Developers` สามารถปิดงานได้ จึงควรลงชื่อผู้พัฒนาให้ครบ

### การแจ้งเตือน (ทุกวัน 09:00)
- **ก่อนเริ่มงาน:** งานที่จะเริ่มใน 0–7 วัน ส่งเข้าห้องแจ้งเริ่มงาน แจ้งครั้งเดียวต่องาน
- **ครบ/เลยกำหนด:** ส่งเข้า Topic ของงาน วันละครั้งจนกว่าจะปิด โดยแท็กคนที่ตอบในห้องเป็นคนแรก ถ้ายังไม่มีจะแท็กผู้สร้างงาน
- **ยังไม่มีคนรับงาน:** งานที่ถึงหรือเลยวันเริ่มพัฒนาและยังไม่มีข้อความในห้อง จะแท็กผู้พัฒนาวันละครั้ง จนกว่าจะมีคนพิมพ์ตอบ (ถ้าเลยวันสิ้นสุดด้วย จะได้รับการเตือนครบกำหนดอีกข้อความ)

### Dashboard
เปิดที่ `https://<YOUR_N8N_DOMAIN>/webhook/dispatch-dashboard-v1`

สร้างงานใหม่จากปุ่มบน Dashboard ได้ (ต้องมีงานในชีตอย่างน้อย 1 งาน เพื่อให้ระบบรู้ chat ID ของกลุ่ม)

## โครงสร้าง Google Sheet

### `Dispatch_data` (ข้อมูลงาน 1 แถวต่อ 1 งาน)

| กลุ่ม | คอลัมน์ |
|---|---|
| งาน | `timestamp`, `ticket_status`, `project`, `task_name`, `detail`, `start_date`, `end_date` |
| Telegram | `chat_id`, `chat_title`, `message_id`, `topic_id`, `messageLink` |
| ผู้สร้างงาน | `requester_id`, `requester_name`, `requester_username` |
| เริ่มดำเนินการ | `ticket_inprogress_time`, `ticket_inprogress_userid`, `ticket_inprogress_user` |
| ส่งงาน | `developer`, `ticket_success_time`, `ticket_success_user`, `ticket_success_userid` |
| ปิดงาน | `ticket_complete_time`, `ticket_complete_userid`, `ticket_complete_user`, `ticket_complete_message`, `topic_closed_time` |
| แจ้งเตือน | `last_reminder_date`, `start_notified_date`, `last_unaccepted_reminder_date` |

ค่า `ticket_status`: `OPEN`, `In Progress`, `COMPLETE`

### `AllowedRooms`
| คอลัมน์ | คำอธิบาย |
|---|---|
| `topic_id` | ID ของ Topic ที่ใช้คำสั่งได้ |
| `chat_id` | ID ของกลุ่ม (เว้นว่างได้) |
| `note` | หมายเหตุ |

### `Developers`
| คอลัมน์ | คำอธิบาย |
|---|---|
| `user_id` | Telegram user ID (ตัวเลข ไม่ใช่ username) |
| `name` | ชื่อ |
| `active` | ใส่ `FALSE` เพื่อปิดใช้งาน |

## Webhook

ทุก path อยู่ใต้ `https://<YOUR_N8N_DOMAIN>/webhook/`

| Method | Path | หน้าที่ |
|---|---|---|
| GET | `dispatch-form-v1` | เปิดฟอร์มมอบหมายงาน |
| POST | `dispatch-form-v1` | รับข้อมูลและสร้าง Topic |
| GET | `dispatch-members-v1` | รายชื่อผู้พัฒนาสำหรับฟอร์มที่เปิดจาก Dashboard |
| GET | `dispatch-dashboard-v1` | หน้า Dashboard |
| GET | `dispatch-dashboard-data-v1` | ข้อมูล JSON ของ Dashboard |
| POST | `dispatch-summary-send-v1` | ส่งสรุปผู้พัฒนาเข้า Telegram |

## การปรับแต่ง

| ต้องการ | แก้ที่ |
|---|---|
| เพิ่มโปรเจกต์ | regex และตัวแปร `MAP` ใน `Code - ตรวจคำสั่ง # และแยกข้อมูล` |
| เปลี่ยนจำนวนวันแจ้งล่วงหน้า | `DAYS_BEFORE` ใน `Code - กรองงานใกล้เริ่ม` |
| เปลี่ยนเวลาแจ้งเตือน | node Schedule Trigger ทั้งสามตัว |

## แก้ปัญหาเบื้องต้น

| อาการ | สิ่งที่ควรตรวจ |
|---|---|
| พิมพ์คำสั่งแล้วบอทเงียบ | workflow เปิดอยู่ไหม, ปิด privacy mode แล้วไหม, `topic_id` อยู่ใน `AllowedRooms` ไหม |
| สร้าง Topic ไม่ได้ | กลุ่มเปิด Topics ไหม, บอทมีสิทธิ์ Manage Topics ไหม, token ใน HTTP Request ถูกไหม |
| บันทึกชีตไม่ได้ | แชร์ชีตให้ Service Account แล้วไหม, ชื่อแท็บและหัวคอลัมน์ตรงไหม |
| แจ้งเตือนผิดเวลา | timezone ของ workflow |

## ความปลอดภัยและข้อจำกัด
- **Webhook ทั้งหมดยังไม่มีการยืนยันตัวตน** ใครที่รู้ URL สามารถดูข้อมูลงาน ส่งฟอร์มปลอม หรือส่งข้อความสรุปเข้ากลุ่มได้ ก่อนใช้จริงควรจำกัดการเข้าถึง (Basic Auth, VPN หรือ IP allowlist) และตรวจข้อมูลผู้ส่งฝั่ง n8n
- `dispatch-members-v1` เปิดเผยชื่อ, username และ Telegram ID ของผู้ที่เคยสร้างงาน
- การอัปเดตแถวอ้างอิงจาก `topic_id` อย่างเดียว ถ้าใช้หลายกลุ่มในชีตเดียว ID อาจซ้ำกันได้
- ห้าม commit bot token, ไฟล์ key ของ Service Account หรือข้อมูลจริงจากชีต
