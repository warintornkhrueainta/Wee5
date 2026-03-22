# 📋 Task Board — Week 5

> **Client-Server Architecture** · REST API · Ubuntu VM + Local Browser

---

## 🗺️ Architecture Overview

Week 5 ขยาย architecture จาก Week 4 โดยแยก Client และ Server ออกเป็นคนละเครื่อง สื่อสารกันผ่าน HTTP/REST API

### Week 4 — Layered (Single Machine)
```
Browser  ──►  Node.js (all layers)  ──►  Database
              localhost:3000
```

### Week 5 — Client-Server (Two Machines)
```
Local Browser      HTTP / REST API      Ubuntu VM
localhost:8080  ──────────────────►  192.168.x.x:3000  ──►  SQLite DB
  (Client)              ▲                (Server)
                   Network boundary
```

---

## 📁 Project Structure

```
📦 Week 5
│
├── 💻 Local Machine (Client)
│   └── public/
│       ├── index.html      # โครงสร้างหน้าเว็บ
│       ├── style.css       # การตกแต่ง UI
│       ├── app.js          # Fetch API logic
│       └── config.js       # ⚙️ ตั้งค่า IP ของ Server
│
└── 🖥️ Ubuntu VM (Server)
    └── task-board-api/
        ├── week4-layerd/
        │   ├── server.js   # Entry point + CORS config
        │   └── src/
        │       ├── controllers/
        │       ├── services/
        │       └── repositories/
        └── database/
            └── tasks.db    # SQLite database
```

---

## 🚀 Getting Started

### Step 1 — ตั้งค่า VM (Server)

ดูรายละเอียดทั้งหมดได้ที่ [DEPLOYMENT.md](DEPLOYMENT.md)

### Step 2 — ตั้งค่า IP ของ Server

แก้ไขไฟล์ `public/config.js`:

```javascript
const API_CONFIG = {
  BASE_URL: 'http://YOUR_VM_IP:3000'   // ← เปลี่ยนเป็น IP จริงของ VM
};
```

### Step 3 — รัน Frontend (Local)

```bash
cd public
python -m http.server 8080
```

เปิดเบราว์เซอร์ที่ `http://localhost:8080`

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Client** | HTML5, CSS3, JavaScript ES6+, Fetch API |
| **Server OS** | Ubuntu Server 22.04 LTS |
| **Runtime** | Node.js 20+ |
| **Framework** | Express.js 4.18+ |
| **Database** | SQLite3 |
| **Process Manager** | PM2 |
| **Cross-Origin** | CORS |

---

## 📡 API Reference

**Base URL:** `http://<VM_IP>:3000`

### Tasks

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/tasks` | ดึง task ทั้งหมด |
| `GET` | `/api/tasks/:id` | ดึง task ตาม ID |
| `POST` | `/api/tasks` | สร้าง task ใหม่ |
| `PUT` | `/api/tasks/:id` | แก้ไข task |
| `DELETE` | `/api/tasks/:id` | ลบ task |
| `PATCH` | `/api/tasks/:id/next-status` | เลื่อน status ถัดไป |
| `GET` | `/api/tasks/stats` | ดูสถิติ task |

### Request Body (POST / PUT)

```json
{
  "title": "ชื่องาน",
  "description": "รายละเอียด",
  "priority": "HIGH"
}
```

### ตัวอย่าง — สร้าง Task

```javascript
const res = await fetch('http://192.168.1.11:3000/api/tasks', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    title: 'New Task',
    description: 'Description here',
    priority: 'HIGH'
  })
});

const data = await res.json();
console.log(data);
```

---

## 🔑 Key Concepts

- **CORS** — เปิดใช้ฝั่ง Server เพื่ออนุญาตให้ Browser จากต่าง origin เรียก API ได้
- **REST API** — interface กลางที่ทำให้ Client กับ Server แยกกันทำงานได้อิสระ
- **PM2** — คอย restart server อัตโนมัติ หาก process crash

---

> **Related:** [Week 4 — Layered Architecture](../week4/) · [DEPLOYMENT.md](DEPLOYMENT.md)
