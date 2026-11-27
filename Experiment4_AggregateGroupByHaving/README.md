# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
--
-- Paste Question 1 here
How many patients are there in each city?

Sample table: Patients Table

<img width="1076" height="161" alt="image" src="https://github.com/user-attachments/assets/667757e5-8e4a-448d-86af-c29bc9eac639" />

```sql
select Address,COUNT(*) AS TotalPatients
from Patients
GROUP BY Address;
```

**Output:**

![Output1](output.png)
<img width="662" height="522" alt="image" src="https://github.com/user-attachments/assets/f892e164-e951-4560-a735-38f79df89948" />


**Question 2**
---
-- Paste Question 2 here
How many medical records were created in each month?

Sample table:MedicalRecords Table
<img width="1089" height="164" alt="image" src="https://github.com/user-attachments/assets/18c4588f-d0ad-4882-bd71-9180850cb1eb" />

```sql
-- Paste your SQL code below for Question 2
SELECT 
    YEAR(Date) AS Year,
    MONTH(Date) AS Month,
    COUNT(RecordID) AS TotalRecords
FROM MedicalRecords
GROUP BY YEAR(Date), MONTH(Date)
ORDER BY Year, Month;
```

**Output:**

![Output2](output.png)

**Question 3**
---
-- Paste Question 3 here
How many appointments are scheduled for each doctor?

Sample table:Appointments Table

<img width="998" height="163" alt="image" src="https://github.com/user-attachments/assets/4bc49065-f7dd-4012-ba0b-fc683ea80d9d" />


```sql
-- Paste your SQL code below for Question 3
select DoctorID, COUNT(*) AS TotalAppointments
FROM Appointments
Group by DoctorID;
```

**Output:**

![Output3](output.png)
<img width="740" height="702" alt="image" src="https://github.com/user-attachments/assets/5b9258a8-5777-4354-9ff3-bee2d9a40c65" />


**Question 4**
---
-- Paste Question 4 here
Write a SQL query to determine the number of customers who received at least one grade for their activity.

Sample table: customer

customer_id |   cust_name    |    city    | grade | salesman_id 

-------------+----------------+------------+-------+-------------

        3002 | Nick Rimando   | New York   |   100 |        5001

        3007 | Brad Davis     | New York   |   200 |        5001

        3005 | Graham Zusi    | California |   200 |        5002

 

```sql
-- Paste your SQL code below for Question 4
select COUNT(ALL grade) AS COUNT
FROM customer;
```

**Output:**

![Output4](output.png)
<img width="432" height="398" alt="image" src="https://github.com/user-attachments/assets/14100426-b614-4d2e-a1fd-379faab7df19" />


**Question 5**
---
-- Paste Question 5 here
Write a SQL query to find Who has the highest income among employee living in California?

Table: employee

name        type
----------  ----------
id          INTEGER
name        TEXT
age         INTEGER
city        TEXT
income      INTEGER

```sql
-- Paste your SQL code below for Question 5
select name, max(income)
FROM employee
WHERE city = 'California';
```

**Output:**

![Output5](output.png)
<img width="642" height="401" alt="image" src="https://github.com/user-attachments/assets/9c0727a7-be80-4ce4-9d75-5836ebc76872" />


**Question 6**
---
-- Paste Question 6 here
Write a SQL query to return the total number of rows in the 'customer' table where the city is not Noida.

Sample table: customer
<img width="668" height="138" alt="image" src="https://github.com/user-attachments/assets/12cd92f8-dd72-4d52-b023-cc6e868705c7" />


```sql
-- Paste your SQL code below for Question 6
select COUNT(*) AS COUNT FROM customer WHERE city != 'Noida';
```

**Output:**

![Output6](output.png)
<img width="437" height="397" alt="image" src="https://github.com/user-attachments/assets/59d2b661-e2b6-44cc-9d2f-9941fff40977" />


**Question 7**
---
-- Paste Question 7 here
Write a SQL query to calculate total purchase amount of all orders. Return total purchase amount.

Sample table: orders

ord_no      purch_amt   ord_date    customer_id  salesman_id

----------  ----------  ----------  -----------  -----------

70001       150.5       2012-10-05  3005         5002

70009       270.65      2012-09-10  3001         5005

70002       65.26       2012-10-05  3002         5001

```sql
-- Paste your SQL code below for Question 7
select SUM(purch_amt) AS TOTAL
FROM orders;
```

**Output:**

![Output7](output.png)
<img width="427" height="416" alt="image" src="https://github.com/user-attachments/assets/346c8e99-d380-44aa-81a2-e63baa2f77ca" />


**Question 8**
---
-- Paste Question 8 here
Write the SQL query that achieves the grouping of data by age intervals using the expression (age/5)5, calculates the average age for each group, and excludes groups where the average age is not less than 24.

Sample table: customer1
<img width="992" height="173" alt="image" src="https://github.com/user-attachments/assets/be3d7e25-253b-44b0-8da6-f1b9d72a2c6e" />


```sql
-- Paste your SQL code below for Question 8
select (age/5)*5 AS age_group, AVG(age)
FROM customer1
GROUP BY (age/5)*5
HAVING AVG(age)<24;
```

**Output:**

![Output8](output.png)
<img width="652" height="407" alt="image" src="https://github.com/user-attachments/assets/266d1404-ac60-4a7d-a7f3-74072590313b" />


**Question 9**
---
-- Paste Question 9 here
Write a SQL query to identify the cities (addresses) where the average salary is greater than Rs. 5000, as per the "customer1" table.

Sample table: customer1
<img width="992" height="173" alt="image" src="https://github.com/user-attachments/assets/3ce40454-7a22-48ae-8dc7-f2d5a0255584" />


```sql
-- Paste your SQL code below for Question 9
select address, AVG(salary)
FROM customer1
GROUP BY address
HAVING AVG(salary)> 5000;
```

**Output:**

![Output9](output.png)
<img width="632" height="527" alt="image" src="https://github.com/user-attachments/assets/2b6f07c5-c24c-42d4-a641-64a57c9e03c8" />


**Question 10**
---
-- Paste Question 10 here
Write the SQL query to find how many patients have more than 3 medical records?.

Sample table: MedicalRecords

name        type
----------  ----------
RecordID    INTEGER
PatientID   INTEGER
DoctorID    INTEGER
Date        DATE
Diagnosis   TEXT
Treatment   TEXT
Medication  TEXT

```sql
-- Paste your SQL code below for Question 10
select PatientID, COUNT(*) AS TotalRecords
FROM MedicalRecords
GROUP BY PatientID
HAVING COUNT(*) > 3;
```

**Output:**

![Output10](output.png)
<img width="676" height="427" alt="image" src="https://github.com/user-attachments/assets/126a8727-daa3-4d8f-8eb4-06bb96480a0e" />



## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
