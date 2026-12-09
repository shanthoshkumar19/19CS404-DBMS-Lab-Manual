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

<img width="1158" height="873" alt="image" src="https://github.com/user-attachments/assets/3a8bfd62-5720-4be2-9d1b-578358435aab" />

**Output:**

<img width="1156" height="282" alt="image" src="https://github.com/user-attachments/assets/a5814a38-2b00-4747-8636-193e241980ba" />

**Question 2**

<img width="1308" height="815" alt="image" src="https://github.com/user-attachments/assets/ee59522a-408b-409d-bf17-36d11d5aa484" />


**Output:**

<img width="773" height="372" alt="image" src="https://github.com/user-attachments/assets/58f5dd4f-bc2d-47e6-a22a-97ee25df21cd" />

**Question 3**

<img width="1110" height="823" alt="image" src="https://github.com/user-attachments/assets/b9bf16f4-26bd-4bdc-9e46-e621b38a190a" />


**Output:**

<img width="771" height="453" alt="image" src="https://github.com/user-attachments/assets/3d24ad8c-1b86-45ac-9499-76a552c2b30a" />

**Question 4**

<img width="1152" height="791" alt="image" src="https://github.com/user-attachments/assets/960fb121-be70-4a5f-949f-e28a755dc958" />


**Output:**

<img width="911" height="450" alt="image" src="https://github.com/user-attachments/assets/2eb25d6e-5ef4-499e-a512-633756e500bc" />

**Question 5**

<img width="1162" height="782" alt="image" src="https://github.com/user-attachments/assets/9ae4702d-871b-4860-9519-9b659ac2fcfc" />


**Output:**

<img width="947" height="487" alt="image" src="https://github.com/user-attachments/assets/b7cfccf1-8a2c-431f-a50b-c3806642d604" />

**Question 6**

<img width="1201" height="823" alt="image" src="https://github.com/user-attachments/assets/1435a4ac-4801-49c2-b011-0fd6b4c04290" />


**Output:**

<img width="1252" height="350" alt="image" src="https://github.com/user-attachments/assets/5abd6def-8255-4af8-b060-ec42ad869e0a" />

**Question 7**

<img width="1030" height="752" alt="image" src="https://github.com/user-attachments/assets/b68eb6ea-5473-40f4-890a-e453f703b606" />

**Output:**

<img width="727" height="440" alt="image" src="https://github.com/user-attachments/assets/b5913588-c14e-4b3e-bd69-74cb1c9bd0ba" />

**Question 8**

 <img width="1252" height="717" alt="image" src="https://github.com/user-attachments/assets/779184d1-f1ed-4d93-a4b8-7797b68cc7d9" />


**Output:**

<img width="1222" height="365" alt="image" src="https://github.com/user-attachments/assets/e3da23bc-44fd-4949-9424-abf75c91bd0f" />

**Question 9**

<img width="1282" height="715" alt="image" src="https://github.com/user-attachments/assets/ea3b6034-f2b7-4d2f-a5ea-722c596d2971" />


**Output:**

<img width="923" height="370" alt="image" src="https://github.com/user-attachments/assets/19a228b7-642e-42fe-98de-9847830205a9" />

**Question 10**

<img width="1157" height="817" alt="image" src="https://github.com/user-attachments/assets/699ba997-012e-4b73-9f4e-9bc25b1d72ef" />

**Output:**

<img width="1277" height="503" alt="image" src="https://github.com/user-attachments/assets/eb286bc0-c263-44b5-ae46-1f549058eeec" />



## RESULT
Thus, the SQL queries to implement subqueries and views have been executed successfully.
