# 👨‍💼 Employee Management System

A simple desktop-based **Employee Management System** built with **Python, Tkinter, and MySQL**. It provides a graphical interface to manage employee records and stores the data in a MySQL database.

---

## ✨ Features

- **Add Employee** – Save a new employee record.
- **View Employees** – Display saved employee records in a table.
- **Update Employee** – Select a record and edit its details.
- **Delete Employee** – Remove a selected employee record after confirmation.
- **Clear Form** – Clear the input fields.
- **Refresh Records** – Reload employee data from the database.
- **Input Validation** – Check required fields and validate salary and age.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Application logic |
| Tkinter | Desktop graphical user interface |
| MySQL | Database and data storage |
| `mysql-connector-python` | Python-to-MySQL connection |

## 📁 Project Structure

```text
Employee-Management-System/
│
├── app.py          # Tkinter interface and employee actions
├── database.py     # MySQL connection and database operations
└── README.md       # Project documentation
```

## ⚙️ Requirements

Before running the project, make sure you have:

- Python 3 installed
- MySQL Server installed and running
- Access to a MySQL user that can create a database and tables
- Python package `mysql-connector-python`

## 🚀 Installation & Setup

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd Employee-Management-System
```

### 2. Install the required package

```bash
python -m pip install mysql-connector-python
```

### 3. Configure MySQL

Open `database.py` and update the `DB_CONFIG` settings to match your local MySQL setup:

```python
DB_CONFIG = {
    "host": "127.0.0.1",
    "port": 3306,
    "user": "your_mysql_username",
    "password": "your_mysql_password",
    "use_pure": True
}
```

**Important:** Do not commit real database passwords or other credentials to a public repository. Keep your local credentials private. For a shared or production project, use environment variables or another secure configuration method.

The application creates the `employee_management` database and the `employees` table automatically when it connects, if they do not already exist.

### 4. Run the application

```bash
python app.py
```

The Employee Management System window should open.

## 🗄️ Database Structure

The project uses a database named `employee_management` and a table named `employees`.

| Column | Data Type | Description |
|---|---|---|
| `employee_id` | INT, AUTO_INCREMENT, PRIMARY KEY | Unique employee ID |
| `employee_name` | VARCHAR(100) | Employee name |
| `salary` | DECIMAL(10, 2) | Employee salary |
| `department` | VARCHAR(100) | Employee department |
| `age` | INT | Employee age |
| `gender` | VARCHAR(20) | Employee gender |

## 🖥️ How to Use

1. Start the application using `python app.py`.
2. Enter the employee's name, salary, department, age, and gender.
3. Click **Add Employee** to save a new record.
4. Select an employee from the table to load their details into the form.
5. Edit the fields and click **Update Employee** to save changes.
6. Select a record and click **Delete Employee** to remove it.
7. Use **Clear** to empty the form or **Refresh** to reload the table.

## 🧾 Validation

- All employee fields are required.
- Salary must be a non-negative number.
- Age must be a positive whole number.
- An employee must be selected before updating or deleting a record.

## 🔧 Troubleshooting

**MySQL connection error**
- Confirm that the MySQL server is running.
- Check the host, port, username, and password in `database.py`.
- Confirm that the MySQL user has permission to create and use the database.

**Missing connector module**

```bash
python -m pip install mysql-connector-python
```

**Tkinter is unavailable**

Tkinter is included with many standard Python installations. On some Linux distributions, it may need to be installed separately using the operating system's package manager.

## 🔮 Future Improvements

- Search and filter employee records
- Add sorting and pagination
- Improve the interface with a modern theme
- Add login and role-based access
- Export employee records to CSV or Excel

## 👨‍💻 Author

**Your Name**

- GitHub: [Your GitHub Profile](<your-github-profile-url>)

---

If you find this project useful, consider giving the repository a ⭐.
