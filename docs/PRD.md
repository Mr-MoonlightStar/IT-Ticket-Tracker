# Product Requirements Document (PRD)
## IT Helpdesk / Ticket Tracker

**Author:** Vipul Gaikar
**Status:** Planning
**Version:** 1.0

---

## 1. Project Overview

IT Ticket Tracker is a web-based helpdesk system that allows employees to raise IT support tickets (hardware, software, network issues) and allows support staff/admins to manage, track, and resolve those tickets — with SLA (Service Level Agreement) tracking to ensure timely response and resolution.

This project is inspired by real-world IT support workflows (Application Support / Desktop Support environments) and is built to simulate an enterprise-grade helpdesk tool.

---

## 2. Problem Statement

In many organizations, IT issues are reported informally (email, chat, verbal) with no tracking, no accountability, and no visibility into response times. This leads to:
- Delayed issue resolution
- No historical record of past issues
- No accountability for response/resolution time (SLA)

This app solves that by providing a structured, trackable, SLA-driven ticketing system.

---

## 3. Target Users

| Role | Description |
|------|-------------|
| **Employee (User)** | Raises tickets for IT issues, tracks their own ticket status, communicates via comments |
| **Engineer** | Receives assigned tickets, acknowledges and resolves them, communicates via comments. SLA acknowledgement is tracked against the assigned engineer's action |
| **Admin** | Full access — creates engineer accounts, views all tickets, manually reassigns tickets, monitors SLA compliance across the team |

---

## 4. Objectives

- Build a full-stack MERN application demonstrating real-world CRUD, authentication, and business logic (SLA)
- Simulate an actual enterprise support workflow
- Showcase practical experience from Application Support background translated into software
- Serve as a public portfolio project with a documented build journey

---

## 5. Scope — MVP Features

- [ ] User authentication (Signup/Login) with roles: `user`, `engineer`, `admin`
- [ ] Admin can create engineer accounts
- [ ] User can create a new ticket (title, description, category, priority)
- [ ] User can view list/status of their own tickets
- [ ] Ticket auto-assignment: round-robin to the least-loaded engineer on creation
- [ ] Admin can manually reassign a ticket to a different engineer (with each engineer's current load shown)
- [ ] Engineer can view tickets assigned to them and acknowledge/update status
- [ ] Admin can view all tickets across all users and engineers
- [ ] Comment/remark thread on each ticket (user, engineer, and admin can post)
- [ ] Basic dashboard with ticket counts (Open / In Progress / Resolved)
- [ ] SLA tracking:
  - Acknowledgement SLA: 15 minutes from ticket creation, tracked against the assigned engineer's acknowledgement action
  - Resolution SLA by priority: High – 4 hrs, Medium – 24 hrs, Low – 72 hrs
  - Automatic breach detection and flagging
  - SLA breach count visible on admin dashboard

---

## 6. Out of Scope (for MVP)

- Email/SMS notifications
- File/screenshot attachments
- Advanced analytics/charts
- Search and filtering
- Team lead / senior engineer tier above regular engineers

*(These may be added in a future version after MVP is complete.)*

---

## 7. Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React |
| Backend | Node.js + Express |
| Database | MongoDB (Mongoose) |
| Authentication | JWT |
| Hosting (planned) | Frontend: Vercel/Netlify · Backend: Render/Railway |

---

## 8. Success Criteria

- All MVP features functional end-to-end
- SLA breach logic correctly calculates and flags breaches
- Deployed live with a public URL
- Clean, documented GitHub repository
- Published as a build-in-public journey on LinkedIn

---

## 9. Open Questions / Future Considerations

- Should SLA timers pause outside business hours? *(Not for MVP — treated as running 24/7 for now)*
- Should there be a "reopen ticket" flow if user is unsatisfied post-resolution? *(Future consideration)*
