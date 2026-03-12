# 🏢 Payroll Management System — BSc IT Final Year Project

A multi-company Payroll Management System built as a **Final Year College Project** for BSc IT.  
Built with **Python** and **SQLite** with complete database design and implementation.

---

## ✨ Features

- 🏢 **Multi-Company Support** — Manage payroll for multiple companies
- 🏬 **Department Management** — Organize employees by department
- 👥 **Employee Management** — Complete employee records
- 💰 **Salary Management** — Process and track employee salaries
- 👤 **User Authentication** — Secure login system
- 🗄️ **SQLite Database** — Fully normalized relational database

---

## 🛠️ Tech Stack

| Technology | Usage |
|------------|-------|
| Python 3.x | Core programming language |
| Tkinter | Desktop GUI framework |
| SQLite | Local relational database |
| SQL | Database queries and operations |

---

## 📋 Requirements

**Python Version:** Python 3.8 or above

> Tkinter and SQLite come built-in with Python — no separate install needed.

```bash
# No additional packages required
# Just install Python 3.8+ and run directly
```

---

## 📁 Project Structure

```
payroll-system-main/
├── PMS_Main.py              # Main application — run this file
├── db.py                    # Database connection and operations
├── PAYROLL.db               # SQLite database file
│
└── SQL Files/
    ├── create_tables.sql    # Creates all database tables
    ├── insert_company.sql   # Sample company data
    ├── insert_department.sql # Sample department data
    ├── insert_employee.sql  # Sample employee data
    ├── insert_salary.sql    # Sample salary data
    └── insert_user.sql      # Sample user login data
```

---

## 🗄️ Database Design

**Tables in the database:**

| Table | Description |
|-------|-------------|
| Company | Stores company information |
| Department | Stores department records linked to company |
| Employee | Stores all employee details |
| Salary | Stores monthly salary records |
| Users | Stores login credentials |

---

## 🚀 How to Run

**Step 1 — Clone the repository**
```bash
git clone https://github.com/cheeseKenji/payroll-system-main.git
cd payroll-system-main
```

**Step 2 — Set up the database (first time only)**

Open SQLite or run the SQL files in order:
```
1. create_tables.sql
2. insert_company.sql
3. insert_department.sql
4. insert_employee.sql
5. insert_salary.sql
6. insert_user.sql
```

**Step 3 — Run the application**
```bash
python PMS_Main.py
```

---

## 📌 Project Info

| Detail | Info |
|--------|------|
| Project Type | BSc IT Final Year College Project |
| College | Yashwantrao Chavan College, Navi Mumbai |
| Year | 2025 - 2026 |
| Subject | Project Implementation |

---

## 👨‍💻 Developer

**Aniket Katke**  
BSc IT Final Year — Mumbai, Maharashtra  
📧 aniketkatke0709@gmail.com  
🌐 [Portfolio](https://cheeseKenji.github.io)  
💻 [GitHub](https://github.com/cheeseKenji)

---

## 📄 License

This project is open source and available for educational purposes.
