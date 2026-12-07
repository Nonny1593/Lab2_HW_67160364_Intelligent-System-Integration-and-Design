---
title: "Lab 02: My First Intelligent System Integration"
subtitle: "วิชา 89034367 Intelligent System Integration and Design · สัปดาห์ที่ 2 · งานเดี่ยว · 120 นาที · 100 คะแนน"
---

> **แนวคิดหลักของแล็บนี้:** *System Integration ไม่ใช่แค่การเรียก API แต่คือการทำให้หลายระบบทำงานร่วมกันเพื่อทำงานเดียวให้สำเร็จ*

# 1. ภาพรวมของแล็บ (Lab Overview)

## 1.1 วัตถุประสงค์

เมื่อจบแล็บนี้ คุณจะสามารถ

1. เข้าใจโครงสร้างของแอปที่ประกอบด้วยหลาย service
2. ส่ง HTTP request ไปยัง REST API ที่มีอยู่แล้ว
3. อ่านและประมวลผลข้อมูล JSON
4. รวมข้อมูลจากสองระบบที่เป็นอิสระต่อกัน
5. เขียน Intent Router แบบง่ายเพื่อแยกประเภทคำถาม
6. ใช้งานหน้าจอ (UI) ที่สร้างด้วย Gradio
7. วาดและอธิบายแผนภาพสถาปัตยกรรมของระบบที่คุณทำงานด้วย
8. ทดสอบทั้งกรณีปกติและกรณีผิดพลาด

## 1.2 สถานการณ์: Personal Smart Campus Assistant

มหาวิทยาลัยมีระบบที่ทำงานแยกกันสองระบบ

| ระบบ | หน้าที่ | Endpoint ตัวอย่าง | พอร์ต |
|---|---|---|---|
| **System A: Schedule Service** | ตารางเรียนของนักศึกษา | `GET /api/schedule?student_id=65010001` | 8001 |
| **System B: Room Availability Service** | ห้องที่ว่าง | `GET /api/rooms/available?date=2026-12-02&start=13:00&end=15:00` | 8002 |

คุณต้องสร้างแอป "ผู้ช่วยนักศึกษา" ที่ตอบคำถามสามแบบนี้ (**ต้องทำให้ได้ทั้งสามข้อ**)

| # | คำถามของผู้ใช้ | สิ่งที่แอปต้องทำ |
|---|---|---|
| 1 | "วันนี้ฉันมีเรียนวิชาอะไรบ้าง?" | เรียก Schedule Service |
| 2 | "ห้องไหนว่างช่วง 13:00–15:00?" | เรียก Room Service |
| 3 | "หลังจากเรียนเสร็จ มีห้องไหนว่างให้ทำงานกลุ่มบ้าง?" | **เรียกทั้งสองระบบ**: หาเวลาเลิกเรียนสุดท้าย แล้วค้นหาห้องว่างหลังจากนั้น |

ข้อ 3 สำคัญที่สุด เพราะเป็นการ "บูรณาการระบบ" จริงๆ

**วันที่อ้างอิง:** เพื่อให้ผลลัพธ์เหมือนกันทุกเครื่องและทุกวัน แล็บนี้ใช้วันที่คงที่ **2026-12-02 (วันพุธ)** เขตเวลา **Asia/Bangkok** (ตั้งไว้ใน `config.py` — คำว่า "วันนี้" ในแอป หมายถึงวันนี้เสมอ)

## 1.3 ผลลัพธ์ที่คาดหวัง

เมื่อทำเสร็จ ถามด้วยรหัส `65010001` ว่า "หลังจากเรียนเสร็จ มีห้องไหนว่างให้ทำงานกลุ่มบ้าง?" แอปต้องตอบประมาณนี้

```text
วันนี้คุณเรียนเสร็จเวลา 15:00
ค้นหาห้องว่างหลังเลิกเรียน:
ช่วงเวลา 15:00–17:00 (2026-12-02)
มีห้องว่าง 6 ห้อง:
- ENG-201 (Engineering Building, จุ 20 คน)
- ENG-204 (Engineering Building, จุ 25 คน)
- LIB-A1 (Library, จุ 8 คน)
- LIB-B1 (Library, จุ 12 คน)
- SC-102 (Science Building, จุ 30 คน)
- SC-301 (Science Building, จุ 60 คน)
```

## 1.4 เครื่องมือที่ต้องใช้

- Python 3.11 ขึ้นไป (ผู้สอนทดสอบกับ Python 3.13)
- VS Code (หรือ editor ที่ถนัด)
- FastAPI, Uvicorn (mock services), Requests (เรียก API), Gradio (UI), Pytest (ทดสอบ)
- เว็บเบราว์เซอร์ และโปรแกรมวาดภาพ (PowerPoint, draw.io หรือวาดมือแล้วถ่ายภาพก็ได้)

## 1.5 สิ่งที่ต้องส่ง (Deliverables)

1. โค้ดที่ทำ TODO ครบ (โฟลเดอร์ `03_Starter_Code`)
2. แผนภาพสถาปัตยกรรมของคุณ (Task E) เป็นไฟล์ `.png` หรือ `.pdf`
3. `README_submission.md` ที่คุณเขียนเอง และภาพหน้าจอผล `pytest`

รายละเอียดอยู่ใน `Lab02_Submission_Checklist.md`

## 1.6 แผนเวลา 120 นาที และ Checkpoint

| เวลา | กิจกรรม | Checkpoint (ต้องผ่านก่อนไปต่อ) |
|---|---|---|
| 0–15 | ติดตั้งและสำรวจ API | เปิด `/docs` ของทั้งสอง service ได้ และเรียก API จากหน้า docs ได้ |
| 15–40 | Task A: API Clients | `pytest tests/test_task_a_clients.py` ผ่านทั้งหมด |
| 40–65 | Task B: Integration Controller | `pytest tests/test_task_b_controller.py` ผ่านทั้งหมด |
| 65–90 | Task C: Intent Router | `pytest tests/test_task_c_router.py` ผ่านทั้งหมด |
| 90–105 | Task D: ทดสอบ UI | ถามคำถามบังคับ 3 ข้อในหน้า Gradio ได้ถูกต้อง และ `pytest` ผ่านครบ |
| 105–120 | Task E: แผนภาพ + ส่งงาน | ส่งไฟล์ครบตามรายการตรวจ |

> ถ้าคุณช้ากว่า checkpoint เกิน 10 นาที ให้ดูหัวข้อ "แก้ปัญหาเบื้องต้น" ของ task นั้น หรือถามผู้สอน อย่าติดอยู่กับจุดเดียวนานเกินไป

# 2. สถาปัตยกรรมของระบบ (System Architecture)

![สถาปัตยกรรมของระบบ (เส้นสีน้ำเงิน = HTTP/API, สีเขียวอมฟ้า = ข้อมูล, สีม่วง = AI ทางเลือก)](Lab02_Architecture_Reference.png){width=5.6in}

| ส่วนประกอบ | ไฟล์ | หน้าที่ |
|---|---|---|
| **Gradio UI** | `main.py` | รับ Student ID และคำถามจากผู้ใช้ แสดงคำตอบ (ให้มาครบแล้ว) |
| **Intent Router** | `intent_router.py` | ดูข้อความแล้วตัดสินว่าเป็นคำถามแบบ `schedule`, `room`, `integrated` หรือ `unknown` (**Task C**) |
| **Integration Controller** | `integration_controller.py` | ประสานงาน: เรียก API clients หลายครั้ง คำนวณ และสร้างคำตอบ (**Task B**) |
| **REST API Clients** | `api_clients.py` | ฟังก์ชันที่ส่ง HTTP request ไปยังแต่ละ service และจัดการ error (**Task A**) |
| **Schedule Service** | `04_Mock_Services/schedule_service.py` | System A: FastAPI ให้ข้อมูลตารางเรียน พอร์ต 8001 |
| **Room Service** | `04_Mock_Services/room_service.py` | System B: FastAPI ให้ข้อมูลห้องว่าง พอร์ต 8002 |
| **Mock Data** | `04_Mock_Services/data/*.json` | ข้อมูลสมมติของมหาวิทยาลัย |

สังเกตว่า Controller **คุยกับ service ผ่าน HTTP จริง** (ไม่ได้เรียกฟังก์ชัน Python ของ service โดยตรง) สองระบบนี้ไม่รู้จักกันเลย — มีเพียงแอปของเราที่เชื่อมสองระบบเข้าด้วยกัน นั่นคือแก่นของ integration

> **หมายเหตุ:** สถาปัตยกรรมนี้ไม่มี Event Bus เพราะโปรเจกต์นี้ไม่ได้ implement ไว้ ทุกการสื่อสารเป็น request/response แบบ synchronous

# 3. การเตรียมสภาพแวดล้อม (Environment Setup)

โครงสร้างโฟลเดอร์ (ชื่อโฟลเดอร์หลัก `Lab02_Intelligent_System_Integration`)

```text
Lab02_Intelligent_System_Integration/
├── 01_Student_Materials/   เอกสาร
├── 02_Lab_Slides/          สไลด์
├── 03_Starter_Code/        โค้ดที่คุณต้องเติม + tests/
└── 04_Mock_Services/       System A และ B (ไม่ต้องแก้)
```

## 3.1 ตรวจสอบ Python

macOS (Terminal):

```bash
python3 --version
```

Windows (PowerShell):

```powershell
py --version
```

ต้องเป็น 3.11 หรือใหม่กว่า ถ้าไม่ใช่ ให้ติดตั้งจาก python.org (Windows: ติ๊ก "Add python.exe to PATH" ตอนติดตั้ง)

## 3.2 สร้าง Virtual Environment (ทำครั้งเดียว ที่โฟลเดอร์หลักของแล็บ)

**macOS**

```bash
cd Lab02_Intelligent_System_Integration
python3 -m venv .venv
source .venv/bin/activate
pip install -r 03_Starter_Code/requirements.txt
```

**Windows (PowerShell)**

```powershell
cd Lab02_Intelligent_System_Integration
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r 03_Starter_Code\requirements.txt
```

ถ้า PowerShell ฟ้องว่า "running scripts is disabled" ให้พิมพ์ `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` แล้วลอง activate ใหม่ (หรือใช้ Command Prompt: `.venv\Scripts\activate.bat`)

เมื่อ activate สำเร็จ จะเห็น `(.venv)` ที่หน้า prompt **ทุก terminal ใหม่ที่เปิดต้อง activate ใหม่**

## 3.3 เปิดระบบ (ใช้ 3 terminal)

| Terminal | คำสั่ง (หลัง activate .venv และ `cd` ไปโฟลเดอร์ที่ระบุ) | ผลที่ควรเห็น |
|---|---|---|
| 1 | `cd 04_Mock_Services` แล้ว `python schedule_service.py` | `Uvicorn running on http://127.0.0.1:8001` |
| 2 | `cd 04_Mock_Services` แล้ว `python room_service.py` | `Uvicorn running on http://127.0.0.1:8002` |
| 3 | `cd 03_Starter_Code` แล้ว `python main.py` | `Running on local URL: http://127.0.0.1:7860` |

(ใน Windows ให้ใช้ `cd` แบบเดียวกัน ส่วน macOS/Windows คำสั่ง `python` ใน venv ใช้ได้เหมือนกัน)

เปิดเบราว์เซอร์ที่ `http://127.0.0.1:7860` จะเห็นหน้า UI ตอนนี้ถ้าถามอะไร จะได้ข้อความ **"[Not implemented yet] ..."** ซึ่งเป็นเรื่องปกติ เพราะคุณยังไม่ได้ทำ TODO

ปิดโปรแกรมด้วย `Ctrl+C` ใน terminal นั้น

> **เรื่อง Colab:** แล็บนี้ต้องรัน service หลายตัวพร้อมกันและต้องใช้พอร์ตคงที่ จึง **รองรับเฉพาะการรันบนเครื่องตัวเอง** (ไม่มี Colab pathway เพราะจะต้องเปิดพอร์ตออกอินเทอร์เน็ตซึ่งไม่ปลอดภัย)

# 4. สำรวจ API (Guided API Exploration) — ใช้เวลาประมาณ 10 นาที

1. **เปิด service ทั้งสอง** (Terminal 1 และ 2 ตามข้างบน)
2. **เปิดเอกสาร API อัตโนมัติของ FastAPI:**
   - Schedule Service: `http://127.0.0.1:8001/docs`
   - Room Service: `http://127.0.0.1:8002/docs`
3. **เรียก Schedule API:** ที่หน้า `/docs` กด `GET /api/schedule` → *Try it out* → ใส่ `student_id` = `65010001`, `date` = `2026-12-02` → *Execute* หรือเปิดลิงก์ตรงๆ ในเบราว์เซอร์:
   `http://127.0.0.1:8001/api/schedule?student_id=65010001&date=2026-12-02`
4. **เรียก Room API:**
   `http://127.0.0.1:8002/api/rooms/available?date=2026-12-02&start=13:00&end=15:00`
5. **ตรวจ JSON ที่ได้** ตัวอย่างผลลัพธ์ที่ถูกต้อง (ย่อ)

Schedule API:

```json
{
  "student": {"student_id": "65010001", "name": "สมชาย ใจดี", "faculty": "วิทยาการคอมพิวเตอร์"},
  "date": "2026-12-02",
  "day": "Wed",
  "count": 2,
  "classes": [
    {"course_code": "AI201", "course_name": "Introduction to AI", "day": "Wed", "start": "09:00", "end": "12:00", "room": "SC-301"},
    {"course_code": "IT310", "course_name": "Web Development", "day": "Wed", "start": "13:00", "end": "15:00", "room": "ENG-204"}
  ]
}
```

Room API:

```json
{
  "date": "2026-12-02", "start": "13:00", "end": "15:00", "count": 7,
  "rooms": [
    {"room_id": "ENG-201", "building": "Engineering Building", "capacity": 20},
    {"room_id": "ENG-301", "building": "Engineering Building", "capacity": 50}
  ]
}
```

(ผลจริงของ Room API มี 7 ห้อง ที่นี่แสดงย่อไว้ 2 ห้อง)

6. **ลองกรณีผิดพลาด** แล้วสังเกตรหัสสถานะ (HTTP status) และข้อความ

| URL | ผลที่ควรได้ |
|---|---|
| `/api/schedule?student_id=65099999` | 404 `ไม่พบรหัสนักศึกษา 65099999 ...` |
| `/api/schedule?student_id=abc` | 400 `student_id ต้องเป็นตัวเลข 8 หลัก` |
| `/api/rooms/available?date=2026-12-02&start=15:00&end=13:00` | 400 `เวลาเริ่มต้นต้องน้อยกว่าเวลาสิ้นสุด` |
| `/api/rooms/available?date=2026-12-02&start=07:00&end=09:00` | 400 `ขอได้เฉพาะช่วงเวลาทำการ 08:00-20:00` |

**คำถามให้ตอบใน README_submission.md** (ข้อละ 1–2 ประโยค)

- (ก) สองบริการนี้ต่างกันอย่างไร (ข้อมูลอะไร พารามิเตอร์อะไร)
- (ข) ทำไมคำถามข้อ 3 ("หลังเรียนเสร็จ...") ตอบด้วยบริการเดียวไม่ได้

**กติกาเวลา:** ช่วงเวลาเป็นแบบ *half-open* `[start, end)` — การจองที่จบ 13:00 **ไม่ชน** กับช่วงที่เริ่ม 13:00 และห้องจะ "ว่าง" ก็ต่อเมื่อไม่มีการจองซ้อนกับช่วงที่ขอ **ตลอดทั้งช่วง**

# 5. งานเขียนโค้ด (Coding Tasks)

ค้นหาเครื่องหมาย `# TODO: STUDENT IMPLEMENTATION` ใน VS Code (Ctrl/Cmd+Shift+F) จะเจอทุกจุดที่ต้องเติม ทุก TODO มีคำอธิบายและคำใบ้ในไฟล์อยู่แล้ว ส่วนที่ไม่มี TODO ใช้งานได้อยู่แล้ว **ไม่ต้องเขียนใหม่**

## Task A: REST API Clients (`api_clients.py`) — 25 นาที

เขียน 2 ฟังก์ชัน

```python
def get_schedule(student_id, date=None):
    # TODO: STUDENT IMPLEMENTATION (Task A-1)

def get_available_rooms(date, start, end):
    # TODO: STUDENT IMPLEMENTATION (Task A-2)
```

แนวทาง: ใช้ `requests.get(url, params=..., timeout=config.REQUEST_TIMEOUT)`; ตรวจ `resp.status_code`; แปลงเป็น JSON ด้วย `resp.json()`; ใช้ `connection_error(...)` และ `error_from_response(...)` ที่ให้มาแล้ว

**Checkpoint:** `python -m pytest tests/test_task_a_clients.py -v` ผ่านทั้งหมด (เรียกจาก `03_Starter_Code`; tests จะเปิด mock service ของตัวเองที่พอร์ต 18001/18002 จึงไม่ชนกับ service ที่คุณเปิดไว้)

**แก้ปัญหาเบื้องต้น:** `Connection refused` → service ยังไม่เปิด หรือพอร์ตผิด · `JSONDecodeError` → URL ผิดจนได้หน้า HTML ลองพิมพ์ URL ในเบราว์เซอร์ก่อน · ค้างนาน → ลืมใส่ `timeout`

## Task B: Integration Controller (`integration_controller.py`) — 25 นาที

```text
Get Schedule → Find Last Class End → Determine Search Interval → Query Available Rooms → Format Result
```

เขียน 3 ฟังก์ชัน: `find_last_class_end()`, `compute_search_interval()`, `handle_integrated()`

**นิยามช่วงค้นหา (ต้องทำตามนี้):**

- `start` = เวลาเลิกเรียนสุดท้ายของวัน
- `end` = `start` + 2 ชั่วโมง แต่ **ไม่เกินเวลาปิดทำการ 20:00**
- ถ้าช่วงที่เหลือ **น้อยกว่า 30 นาที** ให้ถือว่าค้นหาไม่ได้ (คืน `None`) และตอบผู้ใช้อย่างสุภาพ

| เลิกเรียน | ช่วงค้นหา |
|---|---|
| 15:00 | 15:00–17:00 |
| 19:00 | 19:00–20:00 (ตัดที่เวลาปิด) |
| 19:45 | ไม่มี (เหลือ 15 นาที) |

กรณีพิเศษที่ต้องจัดการ: ไม่มีคาบเรียนวันนี้ → ตอบว่าไม่มีคาบเรียน (ไม่ต้องเรียก Room Service)

**Checkpoint:** `python -m pytest tests/test_task_b_controller.py -v` ผ่านทั้งหมด

**แก้ปัญหา:** เปรียบเทียบเวลาผิด → เวลาเป็นข้อความ `"HH:MM"` ที่เติมศูนย์ครบ เปรียบเทียบด้วย `max()` ได้ แต่เมื่อต้อง *บวกเวลา* ให้ใช้ `to_minutes()` / `to_hhmm()` ที่ให้มา · ค่า `None` → เช็กก่อนใช้งานทุกครั้ง

## Task C: Intent Router (`intent_router.py`) — 25 นาที

เขียน `route_intent(text)` ให้คืนค่า `"schedule"`, `"room"`, `"integrated"` หรือ `"unknown"`

| คำถามตัวอย่าง | intent |
|---|---|
| วันนี้ฉันมีเรียนวิชาอะไรบ้าง? | schedule |
| ขอดูตารางเรียนหน่อย | schedule |
| ห้องไหนว่างช่วง 13:00–15:00? | room |
| มีห้องว่างตอน 10:00-12:00 ไหม | room |
| หลังจากเรียนเสร็จ มีห้องไหนว่างให้ทำงานกลุ่มบ้าง? | integrated |
| เลิกเรียนแล้วมีห้องว่างไหม | integrated |
| สวัสดี / ช่วยหน่อย / วันนี้อากาศเป็นอย่างไร / (ข้อความว่าง) | unknown |

เมื่อได้ `unknown` ระบบจะแสดงข้อความแนะนำวิธีถามให้อยู่แล้ว (ใน `answer()`) **ลำดับการตรวจสำคัญ:** ตรวจแบบ integrated ก่อน เพราะประโยคแบบ integrated ก็มีคำว่า "ห้อง" และ "เรียน" เหมือนกัน

**Checkpoint:** `python -m pytest tests/test_task_c_router.py -v` ผ่านทั้งหมด

## Task D: User Interface (`main.py`) — 15 นาที

UI ถูกสร้างไว้ให้แล้วด้วย Gradio มีครบ: ช่องกรอก Student ID, ช่องคำถาม, ปุ่มส่ง, กล่องแสดงคำตอบ งานของคุณคือ **ทดสอบใช้งานจริง**

1. เปิด service ทั้งสอง แล้วรัน `python main.py` → เปิด `http://127.0.0.1:7860`
2. ถามคำถามบังคับทั้ง 3 ข้อด้วย `65010001` เทียบผลกับหัวข้อ 1.3
3. ทดสอบกรณีผิดพลาด: รหัส `65099999`, ถามด้วยคำที่ไม่เกี่ยวข้อง, ปิด Room Service (Ctrl+C) แล้วถามใหม่ ต้องไม่ crash และมีข้อความอธิบาย
4. ถ่ายภาพหน้าจออย่างน้อย 2 ภาพ (กรณีปกติ 1 กรณีผิดพลาด 1) เก็บไว้ส่ง

**แก้ปัญหา:** พอร์ต 7860 ถูกใช้อยู่ → ปิดโปรแกรม Gradio ตัวเก่า · หน้า UI ว่างเปล่า → รีเฟรชเบราว์เซอร์ / ดู error ใน terminal

## Task E: แผนภาพสถาปัตยกรรม — 15 นาที (พร้อมส่งงาน)

ใช้ `Lab02_Architecture_Template.png` (หรือวาดใหม่เองก็ได้) แสดงอย่างน้อย: UI, Intent Router, Integration Controller, Schedule API, Room API, Data Sources พร้อม **ลูกศรและโปรโตคอล** (เช่น HTTP GET + JSON, พอร์ต) ให้ใส่ชื่อไฟล์/ฟังก์ชันที่ใช้จริงในโค้ดของคุณ

เพิ่มอีก 1 ภาพหรือส่วนของแผนภาพ: **ลำดับการเรียกของคำถามข้อ 3** (UI → Router → Controller → Schedule API → คำนวณเวลา → Room API → แสดงผล) แล้วเขียนอธิบาย 3–5 บรรทัดใน README_submission.md

**สีที่ใช้ในวิชา:** ลูกศรสีน้ำเงินทึบ = API call · สีม่วง = ส่วน AI · สีเขียวอมฟ้า = ที่เก็บข้อมูล

# 6. การทดสอบ (Testing)

รัน test ทั้งหมด (จากโฟลเดอร์ `03_Starter_Code` โดย activate venv แล้ว)

```bash
python -m pytest -v
```

ก่อนทำ TODO จะเห็น test ที่ **FAILED พร้อมข้อความ "ยังไม่ได้ทำ TODO: ..."** บอกว่าต้องทำ Task ใด เมื่อทำครบทุกอย่างต้องเห็น `passed` ทั้งหมด (ไม่มี failed)

รายละเอียดแต่ละ Test Case อยู่ใน `Lab02_Test_Cases.md` (TC01–TC10)

# 7. ส่วนเสริม (ไม่บังคับ): Gemini Router

ไม่มีผลต่อคะแนนหลัก 100 คะแนน (อาจารย์อาจให้คำชมเชยสำหรับความท้าทายเพิ่มเติม) ทำเมื่อเสร็จงานบังคับและทดสอบผ่านครบแล้วเท่านั้น

1. ติดตั้ง SDK: `pip install google-genai` (ผู้สอนทดสอบกับเวอร์ชัน 3.6.1)
2. สร้าง API key จาก Google AI Studio แล้วใส่ในไฟล์ `.env` (คัดลอกจาก `.env.example`) — **ห้าม commit/ส่งไฟล์ `.env` และห้ามเขียนคีย์ลงในโค้ด**
   ```text
   ROUTER_MODE=gemini
   GEMINI_API_KEY=...คีย์ของคุณ...
   ```
3. รัน `python main.py` ใหม่ (หรือเลือก Router mode เป็น `gemini` บน UI)
4. ถ้า Gemini ใช้ไม่ได้ (ไม่มีคีย์/ไม่มีอินเทอร์เน็ต/ตอบผิดรูปแบบ) แอปจะกลับไปใช้ Rule-Based Router เองโดยอัตโนมัติ

ไฟล์ `optional_gemini/gemini_router.py` ให้ Gemini เลือกได้แค่ intent จากรายการที่อนุญาต (structured output + ตรวจค่าซ้ำ) **ไม่ให้ LLM สร้าง URL หรือรันโค้ด** — การเรียก API จริงยังทำโดย Controller ที่เราเขียนเอง

| | Rule-Based Router | LLM-Based Router |
|---|---|---|
| ความแม่นยำกับประโยคแปลกๆ | ต่ำ (ต้องเดาคำที่ผู้ใช้อาจพิมพ์) | สูงกว่า เข้าใจความหมาย |
| ผลลัพธ์ | แน่นอน ซ้ำได้ทุกครั้ง | อาจต่างกันได้ ต้องตรวจผลลัพธ์ |
| ต้นทุน/ความเร็ว | ฟรี เร็วมาก ไม่ต้องใช้เน็ต | มีค่าใช้จ่าย/โควตา มี latency ต้องมีคีย์ |
| ความเสี่ยง | น้อย | prompt injection, ตอบนอกรูปแบบ |

**ข้อสำคัญ:** สถาปัตยกรรมการบูรณาการ (Controller + API Clients + สอง service) ใช้ได้เหมือนเดิมไม่ว่าจะมี LLM หรือไม่ — LLM เป็นเพียงชิ้นส่วนหนึ่งที่เลือกได้ว่าจะแทนที่ Router

# 8. การส่งงาน

ทำตาม `Lab02_Submission_Checklist.md` และเกณฑ์ให้คะแนน (รวม 100 คะแนน)

| เกณฑ์ | คะแนน |
|---|---:|
| Schedule API Integration (Task A-1 + ผลจาก UI) | 15 |
| Room API Integration (Task A-2 + ผลจาก UI) | 15 |
| Multi-Service Integration (Task B, คำถามข้อ 3) | 25 |
| Intent Router (Task C) | 20 |
| Architecture Diagram (Task E) | 15 |
| Testing and README | 10 |
| **รวม** | **100** |
