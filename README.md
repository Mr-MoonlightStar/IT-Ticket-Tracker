# IT Ticket Tracker 🎫

A MERN-stack IT Helpdesk / Ticket Management system with built-in **SLA tracking** — inspired by real-world enterprise support workflows.

Employees can raise IT issues, track their status, and communicate via comments. Admins manage all tickets, update statuses, and monitor SLA compliance (acknowledgement + resolution deadlines) in real time.

---

## 📌 Project Status
🚧 In Development — building in public. Follow the journey on [LinkedIn](#).

---

## ✨ Features (MVP)

- 🔐 User authentication (Signup/Login) with role-based access (`user` / `admin`)
- 🎫 Create, view, and track support tickets
- 💬 Comment thread on each ticket for user-admin communication
- 📊 Admin dashboard with ticket statistics
- ⏱️ **SLA Management**
  - 15-minute acknowledgement SLA
  - Priority-based resolution SLA (High: 4h · Medium: 24h · Low: 72h)
  - Automatic breach detection and flagging

---

## 🛠️ Tech Stack

**Frontend:** React
**Backend:** Node.js, Express
**Database:** MongoDB, Mongoose
**Auth:** JWT

---

## 📄 Documentation

- [Product Requirements Document (PRD)](./docs/PRD.md)
- [System Design (ER Diagram + API Docs)](./docs/SYSTEM_DESIGN.md)

---

## 📁 Project Structure

```
it-ticket-tracker/
├── client/     # React frontend
├── server/     # Express backend
├── docs/       # PRD, system design, diagrams
└── README.md
```

---

## 🚀 Getting Started

> Setup instructions will be added once initial development is complete.

```bash
git clone https://github.com/vipulgaikar/it-ticket-tracker.git
cd it-ticket-tracker
```

---

## 🗺️ Roadmap

- [x] Requirements gathering & PRD
- [x] System design (ER diagram + API docs)
- [ ] GitHub repo & project setup
- [ ] UI design (high-fidelity)
- [ ] Sprint planning
- [ ] Backend development
- [ ] Frontend development
- [ ] SLA logic implementation
- [ ] Deployment

---

## 👤 Author

**Vipul Gaikar**
Building toward Full-Stack Development.
[LinkedIn](#) · [GitHub](https://github.com/vipulgaikar)
