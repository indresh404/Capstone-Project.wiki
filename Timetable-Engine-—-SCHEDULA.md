# ⚙️ Timetable Engine — SCHEDULA

The **Timetable Engine** is the core intelligence layer of Schedula. It is responsible for automatically generating a complete, optimized, and conflict-free academic timetable.

---

## 🧠 Overview

The engine is built using a combination of:

- Constraint Satisfaction Problem (CSP)
- Greedy Scheduling Algorithm
- Heuristic Optimization
- Randomized Scheduling (to avoid bias)

It operates entirely in-memory for speed and efficiency, and then persists results to the database.

---

## 🎯 Objectives

The engine ensures:

- ✅ No faculty clashes  
- ✅ No room clashes  
- ✅ No batch overlaps  
- ✅ Balanced workload distribution  
- ✅ Proper lab and test scheduling  
- ✅ Realistic timetable structure (breaks, gaps, etc.)

---

## 🧩 Core Concepts

### 1. Constraint Satisfaction Problem (CSP)

Each lecture assignment must satisfy constraints:

- Faculty must be free
- Room must be available
- Division must be free
- Batch must not conflict

If any constraint fails → assignment is rejected.

---

### 2. Greedy Algorithm

The engine assigns:

> “First valid slot that satisfies all constraints”

This ensures fast generation.

---

### 3. Heuristic Optimization

- Limits subject repetition per day  
- Prevents 3 consecutive lectures of same subject  
- Distributes lectures evenly across the week  

---

### 4. Randomization (Shuffle)

Used to:

- Avoid fixed patterns  
- Improve fairness  
- Generate different valid timetables  

---

## ⚡ Occupancy Matrix System (O(1) Clash Detection)

The engine uses precomputed tracking arrays:
facultyOccupied[faculty][day][slot]
roomOccupied[room][day][slot]
divOccupied[division][day][slot]
batchOccupied[batch][day][slot]


### Benefit:

- Constant time (O(1)) conflict checking  
- No repeated database queries  
- High performance  

---

## 🔄 Scheduling Flow
Load Data
↓
Initialize Tracking System
↓
Schedule Tests
↓
Schedule Labs
↓
Schedule Theory Lectures
↓
Post Processing
↓
Fill Gaps
↓
Insert Breaks
↓
Save to Database


---

## 🧪 Module Breakdown

---

### 🧪 1. Test Scheduling

- 1 test per batch per week  
- Random day and slot selection  
- Uses available theory rooms  
- Avoids overlap across batches  

---

### 🔬 2. Lab Scheduling

Special constraints:

- Requires **2 consecutive slots**
- Runs **multiple batches in parallel**
- Uses **lab rooms only**

Features:

- Slot pairing logic
- Batch swapping for fairness
- Multi-resource allocation

---

### 📖 3. Theory Scheduling

Logic:

- Assign lectures per subject per week  
- Limit **1–2 lectures per day**  
- Prevent **3 consecutive same subject lectures**  

Approach:

- First pass → distribute evenly  
- Second pass → fill remaining slots  

---

## 🚫 Clash Detection Logic

Before assigning any session:
IF faculty is occupied → reject
IF room is occupied → reject
IF division is occupied → reject
IF batch is occupied → reject


---

## 🧹 Post Processing

After scheduling:

- Removes invalid sequences  
- Fixes ordering issues  
- Eliminates triple consecutive lectures  

---

## 🟡 Gap Filling

If a slot is empty:

- Insert **FREE PERIOD**
- Maintain timetable structure

---

## ☕ Break Insertion

Automatically adds:

- Lunch breaks  
- Non-teaching slots  

---

## 🗄️ Output Structure

Each session includes:

- Day  
- Slot  
- Subject  
- Faculty  
- Room  
- Division  
- Batch  

---

## ⚡ Performance Optimizations

- In-memory scheduling engine  
- Precomputed lookup maps  
- O(1) clash detection  
- Minimal database interaction  

---

## 🏆 Summary

The Timetable Engine is a:

> Constraint-based intelligent scheduling system that uses greedy optimization, real-time conflict detection, and heuristic balancing to generate efficient, clash-free academic timetables.

---

## 🔥 Key Highlights

- Fully automated scheduling  
- High performance  
- Scalable design  
- Real-world constraint handling  
- AI-ready architecture  

---
