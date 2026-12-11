# Employee CRUD App

A Python desktop app for managing employee records. You can add an employee, look up a record by ID, update a name or department, and delete a record.

I built this as a personal project to learn how to connect a Tkinter interface to a MySQL database.

<img src="docs/employee-crud.webp" alt="Employee CRUD App showing record 102 in the form alongside the employee list" width="600">

## Setup

You need Python 3 with Tkinter and a running MySQL server. Run the terminal commands from the project folder. On Windows, use `python` instead of `python3`.

1. Install the Python packages.

   ```bash
   python3 -m pip install -r requirements.txt
   ```

2. In your MySQL client, create the database and table.

   ```sql
   CREATE DATABASE employee;
   USE employee;

   CREATE TABLE empDetails (
       empID INT PRIMARY KEY,
       empName VARCHAR(50),
       empDept VARCHAR(50)
   );
   ```

3. Copy [`.env.example`](.env.example) to `.env` in the project folder. Set `DB_USER` and `DB_PASSWD` to your MySQL credentials. The example uses `localhost` and the `employee` database.

## Run

```bash
python3 employee_crud_app.py
```

In a new database, try entering `101`, `Ana Novak` and `Sales`, then click **Insert**. The record appears in the list. Enter `101` and click **Fetch** to load it back into the form.
