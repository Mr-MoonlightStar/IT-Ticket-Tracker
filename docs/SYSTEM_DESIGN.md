# System Design — IT Ticket Tracker

## 1. ER Diagram (Entity Relationship)

```mermaid
erDiagram
    USER ||--o{ TICKET : creates
    USER ||--o{ COMMENT : writes
    TICKET ||--o{ COMMENT : has

    USER {
        ObjectId _id
        string name
        string email
        string password
        string role "user | engineer | admin"
        date createdAt
    }

    TICKET {
        ObjectId _id
        string title
        string description
        string category "Hardware | Software | Network | Other"
        string priority "High | Medium | Low"
        string status "Open | In Progress | Resolved"
        ObjectId createdBy FK
        ObjectId assignedTo FK "engineer, auto-assigned or reassigned by admin"
        boolean acknowledged
        date createdAt
        date slaAckDeadline
        date slaResolveDeadline
        boolean ackBreached
        boolean resolveBreached
        date resolvedAt
    }

    COMMENT {
        ObjectId _id
        ObjectId ticketId FK
        ObjectId userId FK
        string message
        date createdAt
    }
```

**Relationships:**
- One **User** (role: user) can create many **Tickets** (`createdBy`)
- One **User** (role: engineer) can be assigned many **Tickets** (`assignedTo`)
- One **User** (role: admin) can create **Engineer** accounts and reassign any **Ticket**
- One **Ticket** can have many **Comments**
- One **User** can write many **Comments**

---

## 2. API Documentation

Base URL: `/api`

### Auth

| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| POST | `/auth/signup` | Register new user | Public |
| POST | `/auth/login` | Login, returns JWT | Public |

**POST /auth/signup**
```json
// Request
{ "name": "Vipul", "email": "vipul@test.com", "password": "••••••" }

// Response 201
{ "id": "...", "name": "Vipul", "email": "vipul@test.com", "role": "user" }
```

**POST /auth/login**
```json
// Request
{ "email": "vipul@test.com", "password": "••••••" }

// Response 200
{ "token": "jwt_token_here", "user": { "id": "...", "role": "user" } }
```

**POST /auth/create-engineer**
```json
// Request (Admin only)
{ "name": "Rahul Kadam", "email": "rahul@test.com", "password": "••••••" }

// Response 201
{ "id": "...", "name": "Rahul Kadam", "role": "engineer" }
```

---

### Tickets

| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| POST | `/tickets` | Create new ticket (auto-assigns least-loaded engineer) | User |
| GET | `/tickets` | Get own tickets (user) / assigned tickets (engineer) / all tickets (admin) | User/Engineer/Admin |
| GET | `/tickets/:id` | Get single ticket detail | User (own) / Engineer (assigned) / Admin |
| PATCH | `/tickets/:id/status` | Update ticket status (acknowledge = first status change) | Engineer/Admin |
| PATCH | `/tickets/:id/assign` | Reassign ticket to a different engineer | Admin |

**POST /tickets**
```json
// Request
{ "title": "VPN not connecting", "description": "Error 619", "category": "Network", "priority": "High" }

// Response 201
{
  "id": "...", "title": "VPN not connecting", "status": "Open",
  "slaAckDeadline": "2026-08-19T10:15:00Z",
  "slaResolveDeadline": "2026-08-19T14:00:00Z"
}
```

**GET /tickets**
```json
// Response 200
[
  { "id": "...", "title": "VPN not connecting", "status": "Open", "priority": "High", "ackBreached": false }
]
```

**PATCH /tickets/:id/status**
```json
// Request
{ "status": "In Progress" }

// Response 200
{ "id": "...", "status": "In Progress", "acknowledged": true }
```

**PATCH /tickets/:id/assign**
```json
// Request (Admin only)
{ "engineerId": "..." }

// Response 200
{ "id": "...", "assignedTo": "..." }
```

---

### Comments

| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| POST | `/tickets/:id/comments` | Add comment to a ticket | User/Admin |
| GET | `/tickets/:id/comments` | Get all comments for a ticket | User/Admin |

**POST /tickets/:id/comments**
```json
// Request
{ "message": "Restarted VPN service, please retry." }

// Response 201
{ "id": "...", "message": "Restarted VPN service, please retry.", "userId": "...", "createdAt": "..." }
```

---

### Dashboard

| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| GET | `/dashboard/stats` | Ticket counts + SLA breach summary | Admin |

**GET /dashboard/stats**
```json
// Response 200
{
  "open": 18,
  "inProgress": 7,
  "resolved": 42,
  "total": 67,
  "ackBreached": 3,
  "resolveBreached": 5
}
```

---

## 3. High-Level Architecture Flow

```mermaid
flowchart LR
    A[React Frontend] -- REST API calls --> B[Express Backend]
    B -- Mongoose --> C[(MongoDB)]
    B -- JWT verify --> A
    D[Cron Job: SLA Checker] --> C
```

- Frontend (React) talks to Backend (Express) via REST API
- Backend authenticates via JWT, reads/writes to MongoDB via Mongoose
- A scheduled cron job periodically scans tickets to flag SLA breaches
