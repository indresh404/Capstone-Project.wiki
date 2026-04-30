# 🏗️ System Architecture — SCHEDULA

Schedula is designed as a **full-stack, cloud-native distributed system** that integrates frontend, backend, database, AI, and DevOps layers to deliver an intelligent academic scheduling solution.

---

## 🧠 High-Level Overview

The system follows a **layered architecture**:
Frontend (React)
↓
Backend API (Node.js + Express)
↓
Business Logic (Timetable Engine)
↓
Database (PostgreSQL - Supabase)
↓
AI Layer (Groq API)


---

## 🧩 Architecture Components

---

### 🎨 1. Frontend Layer

**Technologies:**
- React (Vite)
- TailwindCSS
- Recharts (analytics)

**Responsibilities:**

- User interface (Admin & Faculty dashboards)
- Timetable visualization
- Drag-and-drop scheduling
- API communication with backend
- Display analytics and AI insights

---

### ⚙️ 2. Backend Layer

**Technologies:**
- Node.js
- Express.js

**Responsibilities:**

- REST API handling
- Authentication (JWT)
- Business logic processing
- Timetable generation trigger
- Swap system management
- AI integration

---

### 🧠 3. Business Logic Layer (Core Engine)

**Module:**
- Timetable Engine

**Responsibilities:**

- Constraint-based scheduling
- Clash detection
- Resource allocation (faculty, rooms, batches)
- Workload balancing
- Timetable optimization

---

### 🗄️ 4. Database Layer

**Technology:**
- PostgreSQL (Supabase)

**Stores:**

- Users (Admin / Faculty)
- Subjects
- Rooms
- Divisions & Batches
- Timetable entries
- Swap requests
- Attendance

---

### 🤖 5. AI Layer

**Technology:**
- Groq API (LLaMA model)

**Responsibilities:**

- Analyze timetable data
- Detect workload imbalance
- Suggest optimizations
- Provide academic insights

---

## 🔄 Data Flow
User Action (Admin / Faculty)
↓
Frontend (React UI)
↓
API Request (HTTP)
↓
Backend (Express Server)
↓
Timetable Engine Processing
↓
Database Read/Write (PostgreSQL)
↓
Optional AI Analysis (Groq API)
↓
Response Sent to Frontend
↓
UI Updates in Real-Time


---

## ☁️ Deployment Architecture
User (Browser)
↓
Frontend (Vercel)
↓
Backend API (Render)
↓
Database (Supabase PostgreSQL)


---

## ☸️ Scalable Architecture (Kubernetes Layer)
User Request
↓
Ingress Controller
↓
Service (Load Balancer)
↓
Backend Pods (Multiple Instances)
↓
Database (Supabase)


---

## 🔐 Security Architecture

- JWT-based authentication
- Role-based access (Admin / Faculty)
- Secure API communication
- Environment variables for secrets
- CORS configuration

---

## ⚡ Performance Optimization

- In-memory scheduling engine
- O(1) clash detection using occupancy matrices
- Reduced database calls
- Efficient API design

---

## 🧠 Design Principles Used

- Layered Architecture
- Separation of Concerns
- Modular Design
- Scalable System Design
- Stateless API design

---

## 🔥 Key Highlights

- Fully distributed system
- AI-integrated backend
- Scalable cloud deployment
- Real-time data handling
- Production-ready architecture

---

## 🏆 Summary

Schedula’s architecture is:

> A scalable, cloud-native, full-stack system that integrates intelligent scheduling logic, AI-based analysis, and modern DevOps practices to deliver an efficient and automated academic timetable solution.

---