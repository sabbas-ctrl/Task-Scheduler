# Task Scheduler (Priority Queue - Min Heap)

This project is a console based **C++ Task Scheduler** built as a Data Structures and Algorithms (DSA) semester project.  
It uses a **Priority Queue** implemented with a **Min Heap** (based on linked lists) to manage tasks by priority and supports operations like adding, updating, deleting, and sorting tasks by deadline.

---

## 📌 Features
- Add tasks with a **priority** and **deadline**.
- Update:
  - Task title
  - Task description
  - Task deadline
- Delete a task by its title.
- Display tasks **sorted by deadline** using **Merge Sort**.
- Automatically reorders tasks in the priority queue after insertions/deletions.
- Interactive console menu for user operations.

---

## 🛠️ How It Works
- **Priority Queue (Min Heap):**  
  - Tasks with the **lowest priority value** are handled first.
  - Implemented using a linked list structure with `heapifyDown()` logic.
- **Merge Sort:**  
  - Sorts tasks by **deadline date** when displaying them.

---

## 📂 Project Structure
```
task_scheduler.cpp   # Main source code
README.md            # Documentation
```
You can add other files (e.g., `.gitignore`) if needed.

---

## 🚀 How to Run
### 1. Compile the program
```bash
g++ task_scheduler.cpp -o task_scheduler
```

### 2. Run the program
```bash
./task_scheduler
```

---

## 📋 Menu Options
When you run the program, you will see:
```
Press
    1) To add task
    2) To update task
    3) To delete task
    4) To display task
    5) To exit
```
Choose the option and follow the prompts.

---

## 📊 Example
**Adding a Task:**
```
Enter the priority of the task: 1
Title: Assignment
Description: Complete DSA assignment
Enter deadline date
Date (dd): 15
Month (mm): 8
Year (yyyy): 2025
Enter deadline time
Hours (hh): 23
Minutes (mm): 59
```

**Displaying Tasks Sorted by Deadline:**
```
Task #: 1
Title: Assignment
Description: Complete DSA assignment
Priority: 1
Deadline: 15-8-2025    23:59
```

---

## 🧑‍💻 Author
- **Sabbas Ahmad**
- **Syed Wasif Ali Shah**
- **Muhammad Ahmad Naeem**
- BSCS Student, Air University Islamabad

---