# Experiment 2: DDL Commands

## AIM
To study and implement DDL commands and different types of constraints.

## THEORY

### 1. CREATE
Used to create a new relation (table).

**Syntax:**
```sql
CREATE TABLE (
  field_1 data_type(size),
  field_2 data_type(size),
  ...
);
```
### 2. ALTER
Used to add, modify, drop, or rename fields in an existing relation.
(a) ADD
```sql
ALTER TABLE std ADD (Address CHAR(10));
```
(b) MODIFY
```sql
ALTER TABLE relation_name MODIFY (field_1 new_data_type(size));
```
(c) DROP
```sql
ALTER TABLE relation_name DROP COLUMN field_name;
```
(d) RENAME
```sql
ALTER TABLE relation_name RENAME COLUMN old_field_name TO new_field_name;
```
### 3. DROP TABLE
Used to permanently delete the structure and data of a table.
```sql
DROP TABLE relation_name;
```
### 4. RENAME
Used to rename an existing database object.
```sql
RENAME TABLE old_relation_name TO new_relation_name;
```
### CONSTRAINTS
Constraints are used to specify rules for the data in a table. If there is any violation between the constraint and the data action, the action is aborted by the constraint. It can be specified when the table is created (using CREATE TABLE) or after it is created (using ALTER TABLE).
### 1. NOT NULL
When a column is defined as NOT NULL, it becomes mandatory to enter a value in that column.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) NOT NULL
);
```
### 2. UNIQUE
Ensures that values in a column are unique.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) UNIQUE
);
```
### 3. CHECK
Specifies a condition that each row must satisfy.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) CHECK (logical_expression)
);
```
### 4. PRIMARY KEY
Used to uniquely identify each record in a table.
Properties:
Must contain unique values.
Cannot be null.
Should contain minimal fields.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) PRIMARY KEY
);
```
### 5. FOREIGN KEY
Used to reference the primary key of another table.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size),
  FOREIGN KEY (column_name) REFERENCES other_table(column)
);
```
### 6. DEFAULT
Used to insert a default value into a column if no value is specified.

Syntax:
```sql
CREATE TABLE Table_Name (
  col_name1 data_type,
  col_name2 data_type,
  col_name3 data_type DEFAULT 'default_value'
);
```

**Question 1**
--
Write a SQL query to Add a new ParentsNumber column  as number and Adhar_Number as Number in the Student_details table.

For example:
Test 	Result

pragma table_info('Student_details');

	

cid    name             type             notnu  dflt_value  pk
-----  ---------------  ---------------  -----  ----------  ----------
0      RollNo           int              0                  1
1      Name             VARCHAR(100)     1                  0
2      Gender           TEXT             1                  0
3      Subject          VARCHAR(30)      0                  0
4      MARKS            INT (3)          0                  0
5      ParentsNumber    number           0                  0
6      Adhar_Number     number           0                  0


```sql
alter table Student_details ADD COLUMN ParentsNumber number;
alter table Student_details ADD COLUMN Adhar_Number number;
```

**Output:**

<img width="1210" height="476" alt="image" src="https://github.com/user-attachments/assets/c7d7a5a4-a0f0-4580-b89b-451386aef2e2" />
<img width="803" height="455" alt="image" src="https://github.com/user-attachments/assets/c597af52-7b32-4df0-bd8a-8ea3a4574b55" />


**Question 2**
---
Create a table named Products with the following columns:

    ProductID as INTEGER
    ProductName as TEXT
    Price as REAL
    Stock as INTEGER

For example:
Test 	Result

pragma table_info('Products');

	

cid   name        type        notnull     dflt_value  pk
----  ----------  ----------  ----------  ----------  ----------
0     ProductID   INTEGER     0                       0
1     ProductNam  TEXT        0                       0
2     Price       REAL        0                       0
3     Stock       INTEGER     0                       0


```sql
create table Products
( ProductID INTEGER,
ProductName TEXT,
Price REAL,
Stock INTEGER
);
```

**Output:**

<img width="1210" height="266" alt="image" src="https://github.com/user-attachments/assets/c8d8c365-3da7-4eb3-b126-050060a37087" />


**Question 3**
---
Create a table named Attendance with the following constraints:

    AttendanceID as INTEGER should be the primary key.
    EmployeeID as INTEGER should be a foreign key referencing Employees(EmployeeID).
    AttendanceDate as DATE.
    Status as TEXT should be one of 'Present', 'Absent', 'Leave'.

For example:
Test 	Result

INSERT INTO Attendance (AttendanceID, EmployeeID, AttendanceDate, Status) VALUES (1, 1, '2024-08-01', 'Present');
SELECT * FROM Attendance;

	

AttendanceID  EmployeeID  AttendanceDate  Status
------------  ----------  --------------  ----------
1             1           2024-08-01      Present


```sql
CREATE TABLE Attendance (
    AttendanceID INTEGER PRIMARY KEY,
    EmployeeID INTEGER,
    AttendanceDate DATE,
    Status TEXT CHECK (Status IN ('Present', 'Absent', 'Leave')),
    FOREIGN KEY (EmployeeID) REFERENCES Employees(EmployeeID)
);
```

**Output:**



**Question 4**
---
Create a table named Shipments with the following constraints:

    ShipmentID as INTEGER should be the primary key.
    ShipmentDate as DATE.
    SupplierID as INTEGER should be a foreign key referencing Suppliers(SupplierID).
    OrderID as INTEGER should be a foreign key referencing Orders(OrderID).

For example:
Test 	Result

INSERT INTO Shipments (ShipmentID, ShipmentDate, SupplierID, OrderID) VALUES (2, '2024-08-03', 99, 1);

	

Error: FOREIGN KEY constraint failed


```sql
create table Shipments(
ShipmentID INTEGER PRIMARY KEY,
ShipmentDate DATE,
SupplierID INTEGER,
OrderID INTEGER,
FOREIGN KEY (SupplierID) REFERENCES Suppliers(SupplierID),
FOREIGN KEY (OrderID) REFERENCES Orders(OrderID)
);
```

**Output:**

<img width="1262" height="242" alt="Screenshot 2026-12-08 181719" src="https://github.com/user-attachments/assets/07479294-0f32-4bf2-911e-e05d63398de4" />


**Question 5**
---
Insert the following customers into the Customers table:

CustomerID  Name         Address     City        ZipCode
----------  -----------  ----------  ----------  ----------
302         Laura Croft  456 Elm St  Seattle     98101
303         Bruce Wayne  789 Oak St  Gotham      10001

For example:
Test 	Result

SELECT * FROM Customers;

	

CustomerID  Name         Address     City        ZipCode
----------  -----------  ----------  ----------  ----------
302         Laura Croft  456 Elm St  Seattle     98101
303         Bruce Wayne  789 Oak St  Gotham      10001


```sql
insert into Customers(CustomerID,Name,Address,City,Zipcode) values (302,"Laura Croft","456 Elm St","Seattle",98101);
insert into Customers(CustomerID,Name,Address,City,Zipcode) values (303,"Bruce Wayne","789 Oak St","Gotham",10001);
```

**Output:**

<img width="1270" height="371" alt="image" src="https://github.com/user-attachments/assets/0ad373f2-b549-47f3-b1e7-03cc51a0fe8c" />


**Question 6**
---
Insert all books from Out_of_print_books into Books

Table attributes are ISBN, Title, Author, Publisher, YearPublished

For example:
Test 	Result

select * from Books;

	

ISBN            Title           Author              Publisher      YearPublished
--------------  --------------  ------------------  -------------  -------------
978-1234567890  The Lost World  Arthur Conan Doyle  Vintage Books  1912
978-0987654321  Gone with the   Margaret Mitchell   Macmillan      1936
978-1122334455  Moby Dick       Herman Melville     Harper & Brot  1851


```sql
insert into Books(ISBN,Title,Author,Publisher,YearPublished)
select ISBN,Title,Author,Publisher,YearPublished from Out_of_print_books;
```

**Output:**

<img width="1265" height="292" alt="image" src="https://github.com/user-attachments/assets/b0dbbe4b-8cca-40a1-b9a9-ce07fedabceb" />


**Question 7**
---
Create a table named Department with the following constraints:

    DepartmentID as INTEGER should be the primary key.
    DepartmentName as TEXT should be unique and not NULL.
    Location as TEXT.

For example:
Test 	Result

INSERT INTO Department (DepartmentID, DepartmentName, Location) VALUES (1, 'Human Resources', 'New York');
select * from Department;

	

DepartmentID  DepartmentName   Location
------------  ---------------  ----------
1             Human Resources  New York


```sql
CREATE TABLE Department ( DepartmentID INTEGER PRIMARY KEY,
DepartmentName TEXT NOT NULL UNIQUE,
Location TEXT);
```

**Output:**

<img width="1262" height="285" alt="image" src="https://github.com/user-attachments/assets/9295591f-0c4d-40bc-8578-b56e618b605e" />


**Question 8**
---
Insert a new product with ProductID 101, Name Laptop, Category Electronics, Price 1500, and Stock 50 into the Products table.

For example:
Test 	Result

SELECT * FROM Products WHERE ProductID = 101;

	

ProductID   Name        Category     Price       Stock
----------  ----------  -----------  ----------  ----------
101         Laptop      Electronics  1500        50


```sql
INSERT INTO Products (ProductID,Name, Category,Price,Stock) VALUES (101, 'Laptop', 'Electronics',1500,50);
```

**Output:**

<img width="1277" height="242" alt="image" src="https://github.com/user-attachments/assets/8cda20b0-ea29-4f28-940a-38028de3fe0b" />


**Question 9**
---
Create a new table named item with the following specifications and constraints:

    item_id as TEXT and as primary key.
    item_desc as TEXT.
    rate as INTEGER.
    icom_id as TEXT with a length of 4.
    icom_id is a foreign key referencing com_id in the company table.
    The foreign key should set NULL on updates and deletes.
    item_desc and rate should not accept NULL.

For example:
Test 	Result

INSERT INTO item VALUES("ITM5","Charlie Gold",700,"COM4");
UPDATE company SET com_id='COM5' WHERE com_id='COM4';
SELECT * FROM item;

	

item_id     item_desc     rate        icom_id
----------  ------------  ----------  ----------
ITM5        Charlie Gold  700


```sql
create table item(
item_id TEXT PRIMARY KEY,
item_desc TEXT NOT NULL,
rate INTEGER NOT NULL,
icom_id TEXT check (length(icom_id) = 4),
FOREIGN KEY (icom_id) REFERENCES company(com_id)
   ON UPDATE SET NULL
   ON DELETE SET NULL
);
```

**Output:**

<img width="1281" height="342" alt="image" src="https://github.com/user-attachments/assets/50ddd98b-54bd-4af3-9408-391c88a797a3" />


**Question 10**
---
Write a SQL Query  to change the name of attribute "name" to "first_name"  and add mobilenumber as number ,DOB as Date in the table Companies. 

 

 

For example:
Test 	Result

pragma table_info('Companies');

	

cid         name        type        notnull     dflt_value  pk
----------  ----------  ----------  ----------  ----------  ----------
0           id          int         0                       0
1           first_name  varchar(50  0                       0
2           address     text        0                       0
3           email       varchar(50  0                       0
4           phone       varchar(10  0                       0
5           mobilenumb  number      0                       0
6           DOB         Date        0                       0


```sql
alter table Companies RENAME COLUMN name TO first_name;
alter table Companies ADD COLUMN mobilenumber number;
alter table Companies ADD COLUMN DOB Date;
```

**Output:**

<img width="1293" height="375" alt="image" src="https://github.com/user-attachments/assets/814a80df-52a6-4eae-8ece-42e1bb5ebed8" />



## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
