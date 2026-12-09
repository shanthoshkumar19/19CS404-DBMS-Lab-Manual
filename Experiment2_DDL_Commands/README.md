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
<img width="1217" height="451" alt="image" src="https://github.com/user-attachments/assets/c22a13cf-11c2-4fd9-9296-944f80d4583c" />


**Output:**

<img width="1182" height="242" alt="image" src="https://github.com/user-attachments/assets/b362361e-4ea5-46a3-be44-d95d8f2dc78c" />

**Question 2**
<img width="1180" height="451" alt="image" src="https://github.com/user-attachments/assets/c8d06a9f-0dff-4df1-b2a7-ceaff4403736" />


**Output:**

<img width="1197" height="267" alt="image" src="https://github.com/user-attachments/assets/61eb3eab-4ce3-47f3-8af8-8c1ccc286da2" />

**Question 3**
<img width="1235" height="712" alt="image" src="https://github.com/user-attachments/assets/c1f2eadd-be33-4475-9a1c-bdbcad7b5004" />


**Output:**

<img width="1225" height="427" alt="image" src="https://github.com/user-attachments/assets/e19686c8-5661-41c0-83b1-d7cac2c344d4" />

**Question 4**
<img width="1258" height="617" alt="image" src="https://github.com/user-attachments/assets/c5582f18-c614-4745-9156-eac036014797" />


**Output:**

<img width="1188" height="355" alt="image" src="https://github.com/user-attachments/assets/f04ed08c-e50a-4f90-a397-3452a683e88a" />

**Question 5**
<img width="1240" height="701" alt="image" src="https://github.com/user-attachments/assets/a2154b13-df53-415c-a1c8-c9d285923b6b" />


**Output:**

<img width="1177" height="280" alt="image" src="https://github.com/user-attachments/assets/0144bbee-9649-4c5b-a367-43df1b90524e" />

**Question 6**
<img width="1211" height="787" alt="image" src="https://github.com/user-attachments/assets/00e67507-cdcf-4652-ab51-3cba8a0426d0" />


**Output:**

<img width="1182" height="267" alt="image" src="https://github.com/user-attachments/assets/bf88c5d4-5051-498b-b54a-d8f7e3db8521" />

**Question 7**
<img width="937" height="722" alt="image" src="https://github.com/user-attachments/assets/5b9ee522-e3d6-42e5-97a1-a83afaeefa96" />

**Output:**

<img width="1177" height="273" alt="image" src="https://github.com/user-attachments/assets/ba90c867-6798-42bf-939e-3248f80a05c8" />

**Question 8**
<img width="1227" height="592" alt="image" src="https://github.com/user-attachments/assets/de7401c9-6981-49e1-9d40-6e3894a1bce1" />


**Output:**

<img width="1182" height="343" alt="image" src="https://github.com/user-attachments/assets/418b8684-e513-4204-baed-c8f7e2343699" />

**Question 9**
<img width="1118" height="732" alt="image" src="https://github.com/user-attachments/assets/e601ab26-26ab-4a03-88c1-181b0942aef3" />


**Output:**

<img width="1182" height="352" alt="image" src="https://github.com/user-attachments/assets/9254a79e-ba87-4015-9421-15f768296efe" />

**Question 10**
<img width="1237" height="821" alt="image" src="https://github.com/user-attachments/assets/1643f7b2-6004-492d-82ba-f948716e4f27" />

**Output:**


<img width="940" height="272" alt="image" src="https://github.com/user-attachments/assets/2264e09c-0bc9-4ba6-a761-f93ef6ae40c7" />


## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
