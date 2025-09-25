# Task 3: Basic SQL SELECT Queries

This project demonstrates the process of retrieving and filtering data from a MySQL database using a `SELECT` query with multiple clauses.

---

## 🛠️ Project Steps

The task was completed by following these three main steps:

1.  **Table Creation**: The `Create_Table.sql` script was executed to build the structure for the `employees` table within the MySQL database.
2.  **Data Population**: The table was populated by importing data from the `Employees.csv` file. The `Full_table.png` image shows the table after this step.
3.  **Data Filtering**: The query inside `Application.sql` was run against the table. This produced the filtered and sorted data shown in the `Queried_table.png` image.

---

## 🗂️ File Descriptions

* **`Create_Table.sql`**: This script contains the SQL command to define and create the `employees` table schema, including all columns and their data types.
* **`Employees.csv`**: This is the dataset file containing the raw employee records that were imported into the database table.
* **`Application.sql`**: This script contains the `SELECT` query used to perform the main data filtering and retrieval task.
* **`Full_table.png`**: A screenshot showing the entire `employees` table after being populated with the data from the CSV file.
* **`Queried_table.png`**: A screenshot showing the final, targeted output after the query in `Application.sql` was executed.

---

## 🔍 What the Query Does

The query in the **`Application.sql`** file performs a specific search on the `employees` table. It is designed to find employees who meet one of two complex conditions:

1.  Employees whose first name starts with 'J' **AND** whose salary is between $60,000 and $90,000.
2.  **OR**, any employee who belongs to department number 500.

After finding all employees that match these criteria, the final list is sorted by salary from highest to lowest, and the output is limited to only the top five results.