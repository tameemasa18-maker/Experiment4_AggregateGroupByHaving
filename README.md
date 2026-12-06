# Experiment 4: Aggregate Functions, GROUP BY and HAVING Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## TABLE USED

The following `STUDENT` table is used for all 10 questions.

```sql
CREATE TABLE STUDENT (
    STUDENT_ID NUMBER PRIMARY KEY,
    NAME VARCHAR2(30),
    DEPARTMENT VARCHAR2(10),
    AGE NUMBER,
    MARKS NUMBER
);

INSERT ALL
    INTO STUDENT VALUES (101, 'Tameema', 'BME', 19, 92)
    INTO STUDENT VALUES (102, 'Ayesha', 'ECE', 20, 90)
    INTO STUDENT VALUES (103, 'Rahul', 'CSE', 21, 88)
    INTO STUDENT VALUES (104, 'Priya', 'BME', 19, 95)
    INTO STUDENT VALUES (105, 'Arun', 'EEE', 20, 78)
SELECT * FROM DUAL;

COMMIT;
```

---

## Question 1
**Write a SQL query to find the minimum and maximum marks scored by students.**

```sql
SELECT
    MIN(MARKS) AS MINIMUM_MARKS,
    MAX(MARKS) AS MAXIMUM_MARKS
FROM STUDENT;
```

**Output:**

| MINIMUM_MARKS | MAXIMUM_MARKS |
|---:|---:|
| 78 | 95 |

![Output1](output1.png)

---

## Question 2
**Write a SQL query to count the total number of students.**

```sql
SELECT COUNT(*) AS TOTAL_STUDENTS
FROM STUDENT;
```

**Output:**

| TOTAL_STUDENTS |
|---:|
| 5 |

![Output2](output2.png)

---

## Question 3
**Write a SQL query to calculate the total and average marks of all students.**

```sql
SELECT
    SUM(MARKS) AS TOTAL_MARKS,
    AVG(MARKS) AS AVERAGE_MARKS
FROM STUDENT;
```

**Output:**

| TOTAL_MARKS | AVERAGE_MARKS |
|---:|---:|
| 443 | 88.6 |

![Output3](output3.png)

---

## Question 4
**Write a SQL query to display the number of students in each department using GROUP BY.**

```sql
SELECT
    DEPARTMENT,
    COUNT(*) AS TOTAL_STUDENTS
FROM STUDENT
GROUP BY DEPARTMENT
ORDER BY DEPARTMENT;
```

**Output:**

| DEPARTMENT | TOTAL_STUDENTS |
|---|---:|
| BME | 2 |
| CSE | 1 |
| ECE | 1 |
| EEE | 1 |

![Output4](output4.png)

---

## Question 5
**Write a SQL query to find the average marks scored by students in each department.**

```sql
SELECT
    DEPARTMENT,
    AVG(MARKS) AS AVERAGE_MARKS
FROM STUDENT
GROUP BY DEPARTMENT
ORDER BY DEPARTMENT;
```

**Output:**

| DEPARTMENT | AVERAGE_MARKS |
|---|---:|
| BME | 93.5 |
| CSE | 88 |
| ECE | 90 |
| EEE | 78 |

![Output5](output5.png)

---

## Question 6
**Write a SQL query to find the total marks scored by students in each department.**

```sql
SELECT
    DEPARTMENT,
    SUM(MARKS) AS TOTAL_MARKS
FROM STUDENT
GROUP BY DEPARTMENT
ORDER BY DEPARTMENT;
```

**Output:**

| DEPARTMENT | TOTAL_MARKS |
|---|---:|
| BME | 187 |
| CSE | 88 |
| ECE | 90 |
| EEE | 78 |

![Output6](output6.png)

---

## Question 7
**Write a SQL query to display departments having more than one student using HAVING.**

```sql
SELECT
    DEPARTMENT,
    COUNT(*) AS TOTAL_STUDENTS
FROM STUDENT
GROUP BY DEPARTMENT
HAVING COUNT(*) > 1;
```

**Output:**

| DEPARTMENT | TOTAL_STUDENTS |
|---|---:|
| BME | 2 |

![Output7](output7.png)

---

## Question 8
**Write a SQL query to display departments whose average marks are greater than 85 using HAVING.**

```sql
SELECT
    DEPARTMENT,
    AVG(MARKS) AS AVERAGE_MARKS
FROM STUDENT
GROUP BY DEPARTMENT
HAVING AVG(MARKS) > 85
ORDER BY DEPARTMENT;
```

**Output:**

| DEPARTMENT | AVERAGE_MARKS |
|---|---:|
| BME | 93.5 |
| CSE | 88 |
| ECE | 90 |

![Output8](output8.png)

---

## Question 9
**Write a SQL query to find the highest marks in each department and display only departments having maximum marks greater than 90.**

```sql
SELECT
    DEPARTMENT,
    MAX(MARKS) AS HIGHEST_MARKS
FROM STUDENT
GROUP BY DEPARTMENT
HAVING MAX(MARKS) > 90
ORDER BY DEPARTMENT;
```

**Output:**

| DEPARTMENT | HIGHEST_MARKS |
|---|---:|
| BME | 95 |
 
![Output9](output9.png)

---

## Question 10
**Write a SQL query to display departments having a total marks greater than 150 and a minimum mark greater than 80.**

```sql
SELECT
    DEPARTMENT,
    SUM(MARKS) AS TOTAL_MARKS,
    MIN(MARKS) AS MINIMUM_MARKS
FROM STUDENT
GROUP BY DEPARTMENT
HAVING SUM(MARKS) > 150
   AND MIN(MARKS) > 80;
```

**Output:**

| DEPARTMENT | TOTAL_MARKS | MINIMUM_MARKS |
|---|---:|---:|
| BME | 187 | 92 |

![Output10](output10.png)

---

## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause were studied and the expected outputs were obtained successfully.
