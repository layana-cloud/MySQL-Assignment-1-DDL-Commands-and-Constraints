# MySQL-Assignment-1-DDL-Commands-and-Constraints
https://drive.google.com/drive/folders/1QztkcOu4gJOzwuxDypnKWftOl7Cn_ScA?usp=drive_link

DDL Commands
1)	Table Creation (CREATE): Write the SQL statements to create a database named “employee” and the following tables based on the provided schema:
	Departments 
## Creating the Employee Database
The following screenshot shows the creation of the `employee` database using MySQL Workbench.
```sql
CREATE DATABASE employee;
![Department Table Screenshot](images/your-image-name.png)
## Creating the Location Table

The following screenshot shows the `location` table created in MySQL Workbench. The table contains two columns: `location_id` and `location`.

![Location Table](./location-table.png)
## Employee Table

![Employee Table](images/employee_table.png)
2)	Table Alteration (ALTER): Consider the following scenarios and write the SQL statements to alter the structure of the tables accordingly:
	Add a new column named "email" to the Employees table to store employee email addresses.
## Employee Table Columns

![Employee Table Columns](images/employee_columns.png)
	Modify the data type of the "designation" column in the Employees table to support a wider range of values.
	Drop the “age” column from the Employees table.
	Rename the “hire_date” column to “date_of_joining”.
## Alter Employee Table

The following SQL operations were performed on the `employees` table:

- Modified the `designation` column to `VARCHAR(250)`
- Dropped the `age` column
- Renamed `hire_date` to `date_of_joining`

![Alter Employee Table](images/alter_employee_table.png)
3)	Table Renaming (RENAME): Rewrite the SQL statements to rename the following tables:
	Rename the "Departments" table to "Departments_Info".
## Database Tables

The database contains the following tables:

- `departments_info`
- `employees`
- `location`

![Database Tables](images/database_tables.png)
	Rename the "Location" table to "Locations".
## Database Schema Tables

The `employee` schema contains the following tables:

- `departments_info`
- `employees`
- `locations`

![Database Schema Tables](images/schema_tables.png)
4)	Table Truncation (TRUNCATE): Write an SQL statement to truncate the Employees table.
Ans: truncate table employees;
5)	Database & Table Dropping (DROP): Write the SQL statements to drop the Employees table and then the “employee” database.
## Updated Database Schema

The `employee` schema contains the following tables:

- `departments_info`
- `locations`

![Updated Database Schema](images/schema_tables_updated.png)
## Drop Database

The database was successfully dropped. The remaining databases are:

- `student_db`
- `testb`

![Drop Database](images/drop_database.png)
Constraints
1)	Database Recreation
employee_database.png
## Employee Database

The screenshot below shows the `employee` database schema.

![Employee Database](images/employee_database.png)
2)	Departments Table:
	Ensure that the "department_id" uniquely identifies each department.
	Set up constraints on the "department_name" to avoid duplicate and null entries.
create_departments_table.png
## Create Departments Table

The following SQL query creates the `departments` table with:

- `department_id` as the primary key
- `department_name` as a unique and NOT NULL field

```sql
CREATE TABLE departments (
    department_id INT PRIMARY KEY,
    department_name VARCHAR(100) NOT NULL UNIQUE
);
3)	Location Table:
	Establish a mechanism to automatically generate unique identifiers for each location, ensuring that they are incremented sequentially.
	Implement constraints to prevent the insertion of null and duplicate locations.
create_location_table.png
## Create Location Table

The following SQL query creates the `location` table with:

- `location_id` as an AUTO_INCREMENT primary key
- `location` as a unique and NOT NULL field

```sql
CREATE TABLE location (
    location_id INT AUTO_INCREMENT PRIMARY KEY,
    location VARCHAR(30) NOT NULL UNIQUE
);
4)	Employees Table:
	Guarantee that each employee has a distinct identifier.
	Create a restriction to ensure that the employee's name is always provided.
	Limit the acceptable values for the "gender" field to only 'M' or 'F'.
	Enforce a condition to ensure that the employee's age is 18 or above.
	Automatically assign the current date to the "hire_date" field if not specified.
	Establish links between the "department_id" and "location_id" fields in the "employees" table and their respective tables.
create_employees_table.png
## Create Employees Table

The `employees` table is created with employee details and relationships to the `departments` and `location` tables.

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(50) NOT NULL,
    gender ENUM('M', 'F'),
    age INT CHECK (age >= 18),
    hire_date DATE DEFAULT (CURRENT_DATE),
    designation VARCHAR(100),
    department_id INT,
    location_id INT,
    salary DECIMAL(10,2),

    FOREIGN KEY (department_id)
        REFERENCES departments(department_id),

    FOREIGN KEY (location_id)
        REFERENCES location(location_id)
);

