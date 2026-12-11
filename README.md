# Employee CRUD App

A Python desktop app for managing employee records. You can add an employee, look up a record by ID, update a name or department, and delete a record.

I built this as a personal project to learn how to connect a Tkinter interface to a MySQL database.

<img src="docs/employee-crud.webp" alt="Employee CRUD App showing record 102 in the form alongside the employee list" width="600">

## Prerequisites

Before you start, make sure you have:

- [Python 3](https://www.python.org/downloads/) with Tkinter for the graphical interface.
- [MySQL Server](https://dev.mysql.com/downloads/mysql/) installed and running on your computer.
- A MySQL account that can create databases and tables. You’ll need its username and password.

## Installation and setup

### 1. Download the project

On GitHub, click **Code → Download ZIP** and extract the ZIP file.

In VS Code, choose **File → Open Folder** and open the extracted folder containing `requirements.txt`. Then choose **Terminal → New Terminal**.

### 2. Install the Python packages

On Windows, use `python` instead of `python3` in both terminal commands.

```bash
python3 -m pip install -r requirements.txt
```

This installs the packages that connect the app to MySQL and read the settings from `.env`.

### 3. Create the database

Open a MySQL client such as MySQL Workbench and connect to your server. Run the following SQL in a new query tab:

```sql
CREATE DATABASE employee;
USE employee;

CREATE TABLE empDetails (
    empID INT PRIMARY KEY,
    empName VARCHAR(50),
    empDept VARCHAR(50)
);
```

### 4. Configure the database connection

In VS Code, create a file named `.env` in the project root (the same folder as `employee_crud_app.py`).

Copy the following settings into `.env`:

```text
DB_HOST=localhost
DB_USER=your_user
DB_PASSWD=your_password
DB_DATABASE=employee
```

Replace `your_user` and `your_password` with your MySQL username and password, then save the file.

## Run the application

With MySQL running, return to the same terminal and run:

```bash
python3 employee_crud_app.py
```

## Try it out

The new database starts empty. To add your first employee, enter:

| Field | Value |
| --- | --- |
| Employee ID | 101 |
| Employee Name | Ana Novak |
| Employee Dept | Sales |

Click **Insert**. The record appears in the list. Enter `101` and click **Fetch** to load it back into the form.
