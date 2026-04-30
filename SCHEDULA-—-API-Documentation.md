# 🔌 SCHEDULA — API Documentation

## 📌 Overview

The SCHEDULA backend is built using **Node.js + Express.js** and follows REST API architecture.  
It handles authentication, timetable generation, swap requests, and AI-based analytics.

Base URL:
```

[https://your-backend-url.onrender.com/api](https://your-backend-url.onrender.com/api)

```

---

## 🔐 Authentication APIs

### 1. Register User
```

POST /auth/register

````

**Body:**
```json
{
  "name": "John Doe",
  "email": "john@gmail.com",
  "password": "123456",
  "role": "faculty"
}
````

**Response:**

```json
{
  "message": "User registered successfully"
}
```

---

### 2. Login User

```
POST /auth/login
```

**Body:**

```json
{
  "email": "john@gmail.com",
  "password": "123456"
}
```

**Response:**

```json
{
  "token": "JWT_TOKEN",
  "user": {
    "id": 1,
    "role": "faculty"
  }
}
```

---

## 📅 Timetable APIs

### 1. Generate Timetable

```
POST /timetable/generate
```

**Description:**
Triggers the **constraint-based scheduling engine**

**Response:**

```json
{
  "message": "Timetable generated successfully",
  "status": "success"
}
```

---

### 2. Get Timetable

```
GET /timetable
```

**Response:**

```json
{
  "Monday": {
    "CSE-A": [
      {
        "slot": 1,
        "subject": "DBMS",
        "faculty": "Dr. Sharma",
        "room": "A101"
      }
    ]
  }
}
```

---

## 🔄 Swap System APIs

### 1. Request Swap

```
POST /swap/request
```

**Body:**

```json
{
  "fromFacultyId": 1,
  "toFacultyId": 2,
  "timetableId": 10,
  "reason": "Personal work"
}
```

---

### 2. Approve Swap

```
POST /swap/approve/:id
```

---

### 3. Reject Swap

```
POST /swap/reject/:id
```

---

## 📊 Analytics APIs

### 1. Get Workload Stats

```
GET /analytics/workload
```

**Response:**

```json
{
  "faculty": [
    {
      "name": "Dr. Sharma",
      "hours": 18
    }
  ]
}
```

---

## 🤖 AI APIs (Groq Integration)

### 1. Timetable Optimization Insight

```
POST /ai/analyze
```

**Response:**

```json
{
  "insight": "Faculty workload imbalance detected",
  "suggestion": "Redistribute DBMS lectures"
}
```

---

## 🧠 Core Backend Concepts Used

* REST API architecture
* JWT authentication
* Role-based access control
* MVC-like separation
* Middleware-based security
* Async database operations
* Transaction-safe inserts

---

## ⚡ Performance Design

* In-memory scheduling engine
* O(1) conflict detection
* Batch DB inserts
* Cached lookup maps

---

## 🔐 Security

* JWT token validation
* Password hashing
* Environment variables (.env)
* SQL parameterized queries

---

## 🏁 Summary

The SCHEDULA API layer acts as a **central orchestration system** connecting frontend, scheduling engine, AI layer, and database into a unified intelligent platform.

````
