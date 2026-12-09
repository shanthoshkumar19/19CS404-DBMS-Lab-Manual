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

<img width="1153" height="768" alt="image" src="https://github.com/user-attachments/assets/7533a8e4-ccd4-4d8f-a373-1b4989e2a53f" />


**Output:**

![Output1](output.png)

**Question 2**

<img width="1062" height="675" alt="image" src="https://github.com/user-attachments/assets/db46b72e-9daa-467e-be51-d7e4eed33747" />


**Output:**

<img width="738" height="593" alt="image" src="https://github.com/user-attachments/assets/a2d25a52-7ae2-48f5-8777-b395f62ce9fe" />

**Question 3**

<img width="1091" height="856" alt="image" src="https://github.com/user-attachments/assets/a14676c4-ca18-404e-9762-4c065f205afb" />

**Output:**

<img width="772" height="720" alt="image" src="https://github.com/user-attachments/assets/f87a7d94-b79f-4a63-8024-c8e74a826049" />

**Question 4**

<img width="1198" height="668" alt="image" src="https://github.com/user-attachments/assets/83c2de40-0b9d-45a7-9088-77cff27932bf" />

**Output:**

<img width="438" height="378" alt="image" src="https://github.com/user-attachments/assets/2657c887-2ae7-4ede-adf1-1e119b9800c5" />

**Question 5**

<img width="890" height="610" alt="image" src="https://github.com/user-attachments/assets/46a316ac-d52d-48ca-8e85-0ed976cec9bd" />


**Output:**

<img width="432" height="362" alt="image" src="https://github.com/user-attachments/assets/a5066945-f29f-45b5-862f-10084406a01b" />

**Question 6**

<img width="998" height="716" alt="image" src="https://github.com/user-attachments/assets/7b5334ab-74f5-4da0-a9a2-0d057b8ced5f" />

**Output:**

<img width="645" height="375" alt="image" src="https://github.com/user-attachments/assets/7b2ce0ee-9938-4f08-96b1-1dbcb2bd582c" />

**Question 7**

<img width="1132" height="686" alt="image" src="https://github.com/user-attachments/assets/f8b57790-4394-497b-ae0c-b520896e7d86" />


**Output:**

<img width="870" height="372" alt="image" src="https://github.com/user-attachments/assets/96ad6d9e-0765-4a21-a55c-ee20c20d846b" />

**Question 8**

<img width="1232" height="753" alt="image" src="https://github.com/user-attachments/assets/b76242a2-eaeb-4bf9-925c-983dd54f07ae" />


**Output:**

<img width="763" height="435" alt="image" src="https://github.com/user-attachments/assets/a855823e-2753-47c4-a8df-9672abe8fa03" />

**Question 9**

<img width="1173" height="611" alt="image" src="https://github.com/user-attachments/assets/f8d001d4-4ecd-4247-bb19-2fa81fb82a1e" />

**Output:**

<img width="783" height="495" alt="image" src="https://github.com/user-attachments/assets/bc6aacd4-111c-4ab0-9867-27a6ece0841e" />

**Question 10**
<img width="1208" height="792" alt="image" src="https://github.com/user-attachments/assets/2c908312-6af2-41ab-8c84-5179fcb975a8" />

**Output:**

<img width="696" height="490" alt="image" src="https://github.com/user-attachments/assets/3bf0448f-9e3d-4ba6-bc86-35d2e93c135c" />


## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
