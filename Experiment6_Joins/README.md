# Experiment 6: Joins

## AIM
To study and implement different types of joins.

## THEORY

SQL Joins are used to combine records from two or more tables based on a related column.

### 1. INNER JOIN
Returns records with matching values in both tables.

**Syntax:**
```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

### 2. LEFT JOIN
Returns all records from the left table, and matched records from the right.

**Syntax:**

```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```
### 3. RIGHT JOIN
Returns all records from the right table, and matched records from the left.

**Syntax:**

```sql
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```
### 4. FULL OUTER JOIN
Returns all records when there is a match in either left or right table.

**Syntax:**

```sql
SELECT columns
FROM table1
FULL OUTER JOIN table2
ON table1.column = table2.column;
```

**Question 1**

<img width="1110" height="857" alt="image" src="https://github.com/user-attachments/assets/4fec2e48-f47a-4901-a615-9ecba4c27e5b" />

**Output:**

<img width="932" height="575" alt="image" src="https://github.com/user-attachments/assets/ad85938e-bf9f-45ed-a1a2-a525f31e72a0" />

**Question 2**

<img width="1288" height="657" alt="image" src="https://github.com/user-attachments/assets/0a1b3cbf-d716-4579-8550-d586b408e243" />


**Output:**

<img width="1257" height="380" alt="image" src="https://github.com/user-attachments/assets/9f7dc0de-d031-430b-a6e3-11ad4d8c40fe" />

**Question 3**

<img width="1238" height="830" alt="image" src="https://github.com/user-attachments/assets/7deaadbe-bcc7-4c7b-9919-3056f8576518" />

<img width="1095" height="713" alt="image" src="https://github.com/user-attachments/assets/d4fd5370-dfbb-4328-8946-f89fa9f8fa0d" />


**Output:**

<img width="1311" height="871" alt="image" src="https://github.com/user-attachments/assets/0e2a6617-a9c6-43cf-bfc8-a3313fcd3edf" />

**Question 4**

<img width="1338" height="865" alt="image" src="https://github.com/user-attachments/assets/cc47cf59-1805-4f2b-8e62-551a82680d62" />
<img width="1350" height="462" alt="image" src="https://github.com/user-attachments/assets/d37aa6dc-9401-4911-9e54-442f72caaff4" />


**Output:**

<img width="1287" height="622" alt="image" src="https://github.com/user-attachments/assets/5d760afb-65fc-4321-9dc9-037e8d493d2f" />

**Question 5**

<img width="1337" height="777" alt="image" src="https://github.com/user-attachments/assets/529ea7c2-2d31-47f6-9b0a-5ce3ec1fe12d" />
<img width="1108" height="421" alt="image" src="https://github.com/user-attachments/assets/41a7be8f-7bab-44df-9f5a-7a4305d45097" />


**Output:**

<img width="1253" height="620" alt="image" src="https://github.com/user-attachments/assets/88e96dd4-ab3d-46b7-8003-7d95940e6c48" />

**Question 6**

<img width="1317" height="837" alt="image" src="https://github.com/user-attachments/assets/00966b33-e7a9-4f43-9710-07d66e18e748" />

**Output:**

<img width="1170" height="530" alt="image" src="https://github.com/user-attachments/assets/92486366-92db-45e9-89f1-f8dfd7339694" />

**Question 7**

<img width="1346" height="527" alt="image" src="https://github.com/user-attachments/assets/af979443-0d76-420b-a5a2-6004b2b42b8e" />

**Output:**

<img width="1287" height="413" alt="image" src="https://github.com/user-attachments/assets/358cdef6-4b99-44c5-920f-428c4fb31f22" />

**Question 8**

<img width="1333" height="807" alt="image" src="https://github.com/user-attachments/assets/44cc9cfe-f195-4c44-ac84-b6bfc94fb7e8" />

**Output:**

<img width="1298" height="461" alt="image" src="https://github.com/user-attachments/assets/9b0ab5fc-a3e7-46d0-8ad3-540339330c1e" />

**Question 9**

<img width="1327" height="853" alt="image" src="https://github.com/user-attachments/assets/3b2cb5d9-51d9-4899-b125-546a23ed6bf1" />


**Output:**

<img width="1372" height="470" alt="image" src="https://github.com/user-attachments/assets/e5f66116-1d5d-4a06-897c-6d5a8242226f" />

**Question 10**

<img width="1332" height="782" alt="image" src="https://github.com/user-attachments/assets/b5a0b054-84fd-4ec6-9487-8bcea8d20b3a" />
<img width="1160" height="297" alt="image" src="https://github.com/user-attachments/assets/e6ee5b64-1516-468d-85ed-f31899457d95" />


**Output:**

<img width="1307" height="686" alt="image" src="https://github.com/user-attachments/assets/8d60938f-6940-4a00-816e-aa082bba435a" />

![Output10](output.png)


## RESULT
Thus, the SQL queries to implement different types of joins have been executed successfully.
