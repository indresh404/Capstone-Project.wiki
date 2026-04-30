# ⚙️ Backend Architecture — SCHEDULA

The backend of Schedula is a **Node.js + Express.js REST API system** responsible for handling business logic, scheduling operations, data management, and AI integration.

---

## 🧠 Overview

The backend acts as the core processing layer that connects:

- Frontend (React UI)
- Scheduling Engine (Timetable Logic)
- Database (PostgreSQL - Supabase)
- AI Layer (Groq API)

---

## 🏗️ Architecture Flow
Client (React Frontend)
↓
REST API Layer (Express.js)
↓
Business Logic Layer (Timetable Engine)
↓
Database Layer (PostgreSQL - Supabase)
↓
External Services (Groq AI API)


---

## ⚙️ Tech Stack

- **Runtime**: Node.js  
- **Framework**: Express.js  
- **Database**: PostgreSQL (Supabase)  
- **Authentication**: JWT  
- **Environment Management**: dotenv  
- **Security**: CORS, parameterized queries  

---

## 🔐 Authentication & Authorization

### Features:

- User login & signup
- JWT-based authentication
- Role-based access control (Admin / Faculty)

### Flow:
User Login
↓
Validate Credentials
↓
Generate JWT Token
↓
Send Token to Client
↓
Protected API Access


---

## 🧠 Core Backend Modules

---

### 📅 1. Timetable Engine Module

- Generates timetable automatically
- Ensures constraint satisfaction
- Handles labs, theory, and tests
- Uses in-memory processing for speed

---

### ⚠️ 2. Clash Detection System

Before assigning any lecture:

- Check faculty availability
- Check room availability
- Check batch availability
- Check division availability

All checks are done in **O(1)** using occupancy matrices.

---

### 🔄 3. Faculty Swap System

#### Flow:

1. Faculty requests swap  
2. Request stored in database  
3. Target faculty accepts/rejects  
4. On approval → timetable updated  

#### Concepts:

- Event-driven updates  
- Conditional database operations  
- Real-time schedule changes  

---

### 🗄️ 4. Database Integration

#### Data Loaded:

- Rooms  
- Faculty  
- Subjects  
- Divisions  
- Batches  

#### Features:

- Transaction-based inserts (BEGIN / COMMIT)  
- Rollback on failure  
- Batch insert optimization  

---

### 🔄 Name → ID Resolution System

Handles cases where frontend sends names instead of IDs.

Example:
"Physics" → subject_id
"Dr. Sharma" → faculty_id


This improves:

- Flexibility  
- Data consistency  
- Frontend integration  

---

### 🤖 5. AI Integration (Groq API)

#### Backend sends:

- Timetable data  
- Selected subjects/divisions  

#### AI returns:

- Workload analysis  
- Optimization suggestions  
- Pattern detection  

#### Concepts:

- Prompt engineering  
- Structured input/output  
- LLM-based analytics  

---

## 🧪 Scheduling Logic Integration

The backend integrates the timetable engine with API endpoints:

- Trigger timetable generation  
- Fetch timetable data  
- Save generated timetable  
- Update schedules (swap/edit)  

---

## 🛡️ Security Practices

- JWT authentication  
- Role-based access control  
- Environment variables (.env)  
- CORS configuration  
- Parameterized SQL queries  

---

## ⚡ Performance Optimizations

- In-memory scheduling engine  
- Lookup maps for fast access  
- O(1) conflict detection  
- Reduced database calls  
- Batch database operations  

---

## 📦 API Design

Follows REST principles:

- `GET` → fetch data  
- `POST` → create data  
- `PUT/PATCH` → update data  
- `DELETE` → remove data  

---

## 🧠 Design Patterns Used

- Layered Architecture  
- Constraint-based system  
- State tracking (occupancy arrays)  
- Event-driven updates  
- Modular code structure  

---

## 🔥 Key Strengths

- Scalable backend design  
- Efficient scheduling logic  
- Real-time conflict handling  
- Clean API architecture  
- AI integration ready  

---

## 🏆 Summary

The backend is a:

> High-performance, scalable Node.js system that combines constraint-based scheduling, real-time conflict detection, database integration, and AI-driven insights to manage academic timetables efficiently.

---