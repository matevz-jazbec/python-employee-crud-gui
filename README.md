# Employee CRUD App

A Python desktop application for managing employee records.

I built this as a personal project to learn how to connect a Tkinter interface to a MySQL database.

## Features

- Insert - Add a new employee record.
- Update - Update an employee’s name or department.
- Fetch - Retrieve an employee record by ID.
- Delete - Delete an employee record by ID.
- Reset - Clear all input fields without affecting stored records.

<img src="docs/employee-crud.webp" alt="Employee CRUD App showing record 102 in the form alongside the employee list" width="600">

## Prerequisites

Before you start, make sure you have:

- Python 3 with Tkinter for the graphical interface.
- MySQL Server installed and running on your computer.
- A MySQL account that can create databases and tables. You’ll need its username and password.

## Installation and setup

### 1. Download the project

On GitHub, click Code → Download ZIP and extract the ZIP file.

### 2. Install the Python packages

Open a terminal in the extracted project folder. On Windows, use `python` instead of `python3` in terminal commands.

Run the following command to install the Python dependencies listed in `requirements.txt`. The app uses `mysql-connector-python` to connect to MySQL and `python-dotenv` to read settings from `.env`.

```
python3 -m pip install -r requirements.txt
```

If both packages are already installed for the Python version you use to run the app, you can skip this step.

### 3. Create the database

Connect to your MySQL server using any MySQL client, such as MySQL Workbench. Run the following SQL:

```
CREATE DATABASE employee;
USE employee;

CREATE TABLE empDetails (
    empID INT PRIMARY KEY,
    empName VARCHAR(50),
    empDept VARCHAR(50)
);
```

### 4. Configure the database connection

Create a file named `.env` in the extracted project folder.

Copy the following settings into `.env`:

```text
DB_HOST=localhost
DB_USER=your_user
DB_PASSWD=your_password
DB_DATABASE=employee
```

Replace `your_user` and `your_password` with your MySQL username and password, then save the file.

## Run the application

Make sure MySQL Server is running. From the extracted project folder, run:

```
python3 employee_crud_app.py
```

## Try it out

The new database starts empty. To add your first employee, enter:

<table>
  <thead>
    <tr>
      <th>Field</th>
      <th>Value</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Employee ID</td>
      <td>101</td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <td>Employee Name</td>
      <td>Ana Novak</td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <td>Employee Dept</td>
      <td>Sales</td>
    </tr>
  </tbody>
</table>

Click Insert. The record appears in the list. Enter `101` and click Fetch to load it back into the form.

## Note

I used AI tools to help revise the code and documentation for this project.
