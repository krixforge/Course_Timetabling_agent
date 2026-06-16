# Course Timetabling Agent (CTA)

AI-powered academic timetable generation using Search and Evolutionary Algorithms.

![Overview](screenshots/overview.png)

---

## Overview

Course Timetabling Agent (CTA) automates the process of assigning:

- Courses
- Faculty
- Time Slots
- Classrooms

while satisfying hard constraints and minimizing soft constraint violations.

The system compares multiple AI search strategies and evaluates their performance.

---

## Features

✅ Faculty-Subject Allocation

✅ Timetable Generation

✅ BFS Search

✅ DFS Search

✅ A* Search

✅ Hill Climbing

✅ Genetic Algorithm

✅ Algorithm Performance Comparison

✅ Constraint Satisfaction

---

## Tech Stack

### Frontend

- React
- Vite

### Backend

- Flask
- Python

### Algorithms

- BFS
- DFS
- A*
- Hill Climbing
- Genetic Algorithm

---

## System Architecture

```text
User
 │
 ▼
React Frontend
 │
 ▼
Flask Backend
 │
 ├── Faculty Allocation
 │
 └── Search Engine
      ├── BFS
      ├── DFS
      ├── A*
      ├── Hill Climbing
      └── Genetic Algorithm
 │
 ▼
Generated Timetable
```

---

## Screenshots

### Overview

![Overview](screenshots/overview.png)

### Faculty Allocation

![Allocation](screenshots/allocate.png)

### Timetable Generation

![Generation](screenshots/generate.png)

### Generated Timetable

![Timetable](screenshots/timetable.png)

### Algorithm Comparison

![Comparison](screenshots/comparison.png)

---

## Installation

### Backend

```bash
cd backend

pip install -r requirements.txt

python app.py
```

### Frontend

```bash
cd frontend

npm install

npm run dev
```

---

## Algorithms Compared

| Algorithm | Type |
| ---------- | ---------- |
| BFS | Uninformed Search |
| DFS | Uninformed Search |
| A* | Informed Search |
| Hill Climbing | Local Search |
| Genetic Algorithm | Evolutionary Search |

---

## Future Improvements

- Constraint Propagation
- Hybrid GA + Local Search
- Dynamic Room Allocation
- Faculty Preference Optimization

---

