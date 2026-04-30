# 🗄️ Database Design — SCHEDULA

The database layer of Schedula is built using **PostgreSQL (Supabase)** and is designed to handle structured academic scheduling data with high consistency and scalability.

---

## 🧠 Overview

The database stores all core entities required for timetable generation, user management, and analytics.

It follows a **relational schema design** with normalized tables to avoid redundancy and ensure data integrity.

---

## 🏗️ Database Architecture
Frontend
↓
Backend API
↓
PostgreSQL (Supabase)
↓
Tables + Relationships


---

## 📦 Core Tables

---

### 👤 1. Users Table

Stores Admin and Faculty data.

**Fields:**
- id (PK)
- name
- email
- password (hashed)
- role (admin / faculty)

---

### 📚 2. Subjects Table

Stores academic subjects.

**Fields:**
- id (PK)
- name
- code
- type (theory / lab / test)
- lectures_per_week
- faculty_id (FK)

---

### 🏫 3. Rooms Table

Stores classroom and lab information.

**Fields:**
- id (PK)
- name
- type (theory / lab)
- capacity

---

### 🧑‍🎓 4. Divisions Table

Represents student groups.

**Fields:**
- id (PK)
- name

---

### 👥 5. Batches Table

Used for lab splitting.

**Fields:**
- id (PK)
- name
- division_id (FK)

---

### 📅 6. Timetable Table

Core output table.

**Fields:**
- id (PK)
- day
- slot_id
- subject_id (FK)
- faculty_id (FK)
- room_id (FK)
- division_id (FK)
- batch_id (FK)
- created_at

---

### 🔄 7. SwapRequests Table

Handles faculty lecture swap system.

**Fields:**
- id (PK)
- from_faculty_id
- to_faculty_id
- timetable_id
- status (pending / accepted / rejected)

---

### 📊 8. Attendance Table (Optional Extension)

Tracks faculty attendance.

**Fields:**
- id
- faculty_id
- date
- status (present / absent)

---

## 🔗 Relationships
Subjects → Faculty (Many to One)
Batches → Division (Many to One)
Timetable → Subjects, Faculty, Rooms, Divisions, Batches
SwapRequests → Faculty ↔ Timetable


---

## ⚙️ Key Design Decisions

---

### 1. Normalization

- Avoided duplicate data
- Separated entities into independent tables

---

### 2. Foreign Key Usage

- Ensures referential integrity
- Prevents invalid timetable entries

---

### 3. Flexibility Design

- Supports dynamic subject-faculty mapping
- Allows batch-based lab scheduling
- Enables future AI expansion

---

## ⚡ Performance Optimizations

- Indexed primary keys for fast lookup
- Reduced joins in scheduling engine using in-memory maps
- Batch inserts for timetable saving

---

## 🔐 Security Considerations

- Passwords stored in hashed format
- Role-based access control
- API-level validation before DB writes
- Parameterized queries to prevent SQL injection

---

## 🧠 How Backend Uses DB
Load Data → Process in Engine → Generate Timetable → Save in DB → Fetch for UI


---

## 📈 Scalability Support

Database design supports:

- Multiple departments
- Large faculty pools
- Parallel timetable generation
- Future multi-college expansion

---

## 🏆 Summary

The database layer in Schedula is:

> A structured, relational PostgreSQL system designed to efficiently store academic entities, support constraint-based scheduling, and enable scalable AI-powered timetable generation.

---