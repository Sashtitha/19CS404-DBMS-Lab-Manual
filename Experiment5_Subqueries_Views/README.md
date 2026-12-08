# Experiment 5: Subqueries and Views

## AIM
To study and implement subqueries and views.

## THEORY

### Subqueries
A subquery is a query inside another SQL query and is embedded in:
- WHERE clause
- HAVING clause
- FROM clause

**Types:**
- **Single-row subquery**:
  Sub queries can also return more than one value. Such results should be made use along with the operators in and any.
- **Multiple-row subquery**:
  Here more than one subquery is used. These multiple sub queries are combined by means of ‘and’ & ‘or’ keywords.
- **Correlated subquery**:
  A subquery is evaluated once for the entire parent statement whereas a correlated Sub query is evaluated once per row processed by the parent statement.

**Example:**
```sql
SELECT * FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```
### Views
A view is a virtual table based on the result of an SQL SELECT query.
**Create View:**
```sql
CREATE VIEW view_name AS
SELECT column1, column2 FROM table_name WHERE condition;
```
**Drop View:**
```sql
DROP VIEW view_name;
```

**Question 1**
--
From the following tables write a SQL query to find the order values greater than the average order value of 10th October 2012. Return ord_no, purch_amt, ord_date, customer_id, salesman_id.

Note: date should be yyyy-mm-dd format

ORDERS TABLE

name            type
----------     ----------
ord_no          int
purch_amt    real
ord_date       text
customer_id  int
salesman_id  int

For example:
Result

ord_no      purch_amt   ord_date    customer_id  salesman_id
----------  ----------  ----------  -----------  -----------
70005       2400.6      2012-07-27  3007         5001
70008       5760.0      2012-09-10  3002         5001
70003       2480.4      2012-10-10  3009         5003
70013       3045.6      2012-04-25  3002         5001


```sql
select ord_no,purch_amt,ord_date,customer_id,salesman_id
FROM ORDERS
WHERE purch_amt>(
 SELECT AVG(purch_amt) FROM ORDERS 
 WHERE ord_date = '2012-10-10');
```

**Output:**

<img width="1125" height="407" alt="image" src="https://github.com/user-attachments/assets/9fb49a56-3b0c-4f1f-81cf-ea4653ad6012" />


**Question 2**
---
Write a SQL query to Retrieve the names and cities of customers who have the same city as customers with IDs 3 and 7

SAMPLE TABLE: customer

name             type
---------------  ---------------
id               INTEGER
name             TEXT
city             TEXT
email            TEXT
phone            INTEGER

For example:
Result

name   city
-----  ---------------
Neha   Bangalore
Rohit  Bangalore
Manoj  Bangalore
Vivek  Chandigarh


```sql
select name , city
from customer
where city IN (
select city 
from customer
where id IN (3,7));
```

**Output:**

<img width="1072" height="426" alt="image" src="https://github.com/user-attachments/assets/f8085a58-fb96-4e76-91ab-f7ee9871cb63" />


**Question 3**
---
Write a SQL query that retrieve all the columns from the table "Grades", where the grade is equal to the maximum grade achieved in each subject.

Sample table: GRADES (attributes: student_id, student_name, subject, grade)

For example:
Result

student_id       student_name     subject          grade
---------------  ---------------  ---------------  ---------------
3                Charlie          Math             95
5                Emma             Science          92
7                John             Social           85



```sql
select * from Grades g1
where grade = (
select max(grade)
from Grades g2
where g1.subject = g2.subject);
```

**Output:**

<img width="1132" height="418" alt="image" src="https://github.com/user-attachments/assets/0831b8aa-3736-405f-9abd-cd6dd454ae6a" />



**Question 4**
---
Write a SQL query to Find employees who have an age less than the average age of employees with incomes over 1 million

Employee Table

name             type

------------   ---------------

id                    INTEGER

name              TEXT

age                 INTEGER

city                 TEXT

income           INTEGER

For example:
Result

id     name             age              city             income
-----  ---------------  ---------------  ---------------  ----------
101    Peter            32               NewYork          200000
102    Mark             32               California       300000
103    Donald           25               Arizona          1000000
105    Linklon          32               Georgia          250000


```sql
select * from Employee where age < (
select AVG(age)
from Employee 
where income > 1000000);
```

**Output:**

<img width="1177" height="402" alt="image" src="https://github.com/user-attachments/assets/6ae8b3ad-e3bb-4aad-bb38-9f61fa27219c" />


**Question 5**
---
Write a SQL query to Retrieve the medications with dosages equal to the highest dosage

Table Name: Medications (attributes: medication_id, medication_name, dosage)

For example:
Result

medic  medication_name  dosage
-----  ---------------  ---------------
4      Acetaminophen    600mg

```sql
select * from Medications where dosage = (select max(dosage) from Medications);
```

**Output:**

<img width="807" height="406" alt="image" src="https://github.com/user-attachments/assets/00cbbe95-3568-43c8-a3a9-2f2dd9ce4d21" />


**Question 6**
---
Write a SQL query to Identify customers whose city is different from the city of the customer with the highest ID

SAMPLE TABLE: customer

name             type
---------------  ---------------
id               INTEGER
name             TEXT
city             TEXT
email            TEXT
phone            INTEGER

For example:
Result

id     name             city             email            phone
-----  ---------------  ---------------  ---------------  ----------
6      Aarti Desai      Pune             aarti@gmail.com  890123456
7      Vivek Sharma     Chandigarh       vivek@gmail.com  980154021
8      Nisha Patel      Noida            nisha@gmail.com  901234567
9      Rajesh Singh     Hyderabad        rajesh@gmail.co  91765430

```sql
select * from customer
where city != (
SELECT city 
from customer
where id = (select max(id) from customer ));
```

**Output:**

<img width="1231" height="450" alt="image" src="https://github.com/user-attachments/assets/68eee7fb-0fee-4883-bea5-dbec32cce93c" />


**Question 7**
---
Write a SQL query to retrieve all columns from the CUSTOMERS table for customers whose salary is greater than $4500.

Sample table: CUSTOMERS

ID          NAME        AGE         ADDRESS     SALARY
----------  ----------  ----------  ----------  ----------

1          Ramesh     32              Ahmedabad     2000
2          Khilan        25              Delhi                 1500
3          Kaushik      23              Kota                  2000
4          Chaitali       25             Mumbai            6500
5          Hardik        27              Bhopal              8500
6          Komal         22              Hyderabad       4500

7           Muffy          24              Indore            10000
 

 

For example:
Result

ID          NAME        AGE         ADDRESS     SALARY
----------  ----------  ----------  ----------  ----------
4           Chaitali    25          Mumbai      6500
5           Hardik      27          Bhopal      8500
7           Muffy       24          Indore      10000


```sql
select * from CUSTOMERS where SALARY > 4500;
```

**Output:**
<img width="1055" height="417" alt="image" src="https://github.com/user-attachments/assets/f6da0aa5-9e67-4e9c-bb13-83df0a4c5113" />


**Question 8**
---
Write a SQL query to retrieve all columns from the CUSTOMERS table for customers whose Address as Delhi

Sample table: CUSTOMERS

ID          NAME        AGE         ADDRESS     SALARY
----------  ----------  ----------  ----------  ----------

1          Ramesh     32              Ahmedabad     2000
2          Khilan        25              Delhi                 1500
3          Kaushik      23              Kota                  2000
4          Chaitali       25             Mumbai            6500
5          Hardik        27              Bhopal              8500
6          Komal         22              Hyderabad       4500

7           Muffy          24              Indore            10000
 

 

For example:
Result

ID          NAME        AGE         ADDRESS     SALARY
----------  ----------  ----------  ----------  ----------
2           Khilan      25          Delhi       1500


```sql
select * from CUSTOMERS where Address = 'Delhi';
```

**Output:**

<img width="1050" height="346" alt="image" src="https://github.com/user-attachments/assets/f5774651-8355-4f0a-bfc7-b92cb008ee8a" />


**Question 9**
---
From the following tables write a SQL query to find salespeople who had more than one customer. Return salesman_id and name.

salesman table

name                 type
---------------   ---------------
salesman_id       numeric(5)
name                  varchar(30)
city                     varchar(15)
commission       decimal(5,2)

customer table

name              type
-----------       ----------
customer_id   int
cust_name     text
city                text
grade            int
salesman_id  int

For example:
Result

salesman_id  name
-----------  ----------
5001         James Hoog
5002         Nail Knite


```sql
select s.salesman_id, s.name
from salesman s
join customer c ON s.salesman_id = c.salesman_id
group by s.salesman_id, s.name
having COUNT(c.customer_id) > 1;
```

**Output:**

<img width="633" height="452" alt="image" src="https://github.com/user-attachments/assets/e886d9ce-7084-4ac5-ab4b-a81b28e24679" />


**Question 10**
---
Write a SQL query to Retrieve the names of customers who have a phone number that is not shared with any other customer.

SAMPLE TABLE: customer

name             type
---------------  ---------------
id               INTEGER
name             TEXT
city             TEXT
email            TEXT
phone            INTEGER

For example:
Result

name
---------------
Aarti Desai
Vivek Sharma
Nisha Patel
Rajesh Singh
Radha Iyer


```sql
select name 
from customer
where phone IN (
 SELECT phone
 from customer
 group by phone
 having COUNT(phone) = 1);
```

**Output:**

<img width="462" height="433" alt="image" src="https://github.com/user-attachments/assets/eb7dbab0-93d0-446d-b040-0633ebd26b06" />



## RESULT
Thus, the SQL queries to implement subqueries and views have been executed successfully.
