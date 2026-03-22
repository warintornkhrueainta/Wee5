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




