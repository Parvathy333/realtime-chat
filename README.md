<p align="center">
  <img src="assets/realtime-chat-banner.svg" alt="Real-Time Chat — Instant Rooms &amp; Socket.IO Messaging" width="100%" />
</p>

<p align="center">
  <strong>A real-time, room-based web chat application powered by Node.js, Express 5, Socket.IO, and MySQL.</strong><br/>
  Generate room codes, join live conversations instantly, and manage rooms with session-backed authentication.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-Express%205-339933?style=flat-square&logo=node.js&logoColor=white" alt="Express 5" />
  <img src="https://img.shields.io/badge/Realtime-Socket.IO%204.8-010101?style=flat-square&logo=socket.io&logoColor=white" alt="Socket.IO" />
  <img src="https://img.shields.io/badge/Database-MySQL%20(mysql2)-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/Auth-express--session%20%2B%20bcrypt-2563EB?style=flat-square" alt="Auth" />
  <img src="https://img.shields.io/badge/Deploy-Render-46E3B7?style=flat-square&logo=render&logoColor=0F172A" alt="Render" />
</p>

---

## ✨ Features

- **⚡ Real-Time Messaging** — instant bidirectional communication using **Socket.IO** with zero page reloads.
- **🔑 Shareable Room Codes** — generate unique random room codes (`crypto`), join by code, or pick from the **Available Rooms** list.
- **🗑️ Room Management** — create new rooms and delete existing rooms right from the sidebar.
- **🔐 Session Authentication** — user registration and login backed by **`bcrypt`** password hashing and HTTP-only **`express-session`** cookies.
- **🟢 Live Presence Notifications** — system notices announce when users join or leave a room.
- **💾 MySQL Persistence** — stores users, rooms, and application data using `mysql2/promise` (schema included in [`schema.sql`](schema.sql)).
- **☁️ Ready for Render** — includes [`render.yaml`](render.yaml) for one-step cloud deployment.

---

## 📸 Screenshots

<p align="center">
  <img src="screenshots/three.png.png" alt="Side-by-side live room messaging between two users" width="96%" />
</p>
<p align="center"><em>Two users chatting live in room <code>5BF2DE</code> with instant Socket.IO delivery and room management sidebar.</em></p>

<details>
<summary><b>More screenshots (Login screen)</b></summary>
<p align="center">
  <img src="screenshots/one.png.png" alt="Login screen" width="420" />
</p>
</details>

---

## 🏗️ Architecture

```mermaid
flowchart LR
    U1["Client A<br/>public/chat.html"] <-- "WebSocket / HTTP" --> S["Express 5 + Socket.IO<br/>server.js (:3000)"]
    U2["Client B<br/>public/chat.html"] <-- "WebSocket / HTTP" --> S
    S --> A["express-session + bcrypt<br/>Auth Middleware"]
    S --> DB[("MySQL<br/>chat_app_db")]
```

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | HTML5, CSS3 (`public/style.css`), Vanilla JavaScript (`public/auth.js`, `public/chat.js`) |
| **Backend** | Node.js, Express 5 |
| **Real-Time** | Socket.IO 4.8 |
| **Authentication** | `express-session`, `bcrypt`, HTTP-only cookies |
| **Database** | MySQL (`mysql2`) — see [`schema.sql`](schema.sql) |
| **Deployment** | Render (`render.yaml`) |

---

## 🚀 Getting Started

### 1. Prerequisites
- **Node.js** (LTS recommended)
- **MySQL** (WAMP / XAMPP / local MySQL Server)

### 2. Install & Configure

```bash
git clone https://github.com/Parvathy333/realtime-chat.git
cd realtime-chat
npm install
```

Import [`schema.sql`](schema.sql) into MySQL (`chat_app_db`) and configure your database credentials & session secret in `.env` or `server.js`.

### 3. Run Locally

```bash
npm start
```

Open **`http://localhost:3000`** in two browser tabs, register/log in, generate a room code, and start chatting in real time!

---

## 📁 Project Structure

```text
realtime-chat/
├── assets/
│   └── realtime-chat-banner.svg   # Custom vector hero banner
├── public/
│   ├── login.html                 # User login page
│   ├── register.html              # User registration page
│   ├── chat.html                  # Two-column live chat & room manager
│   ├── auth.js                    # Auth form logic
│   ├── chat.js                    # Socket.IO client & room actions
│   └── style.css                  # Responsive card & chat styling
├── screenshots/                   # Live app screenshots
├── server.js                      # Express 5 + Socket.IO + MySQL server
├── schema.sql                     # MySQL database schema
├── render.yaml                    # Render deployment blueprint
└── package.json
```

---

<p align="center">
  Built by <a href="https://github.com/Parvathy333">Parvathy333</a> · Real-time messaging with Socket.IO &amp; MySQL
</p>
