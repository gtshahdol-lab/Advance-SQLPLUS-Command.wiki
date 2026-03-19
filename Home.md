# 1. how to display First four character with First_name on Table of Employees

SUBSTR Function क्या है 

SUBSTR किसी भी string (text) का एक हिस्सा निकालने के लिए इस्तेमाल होता है।

SUBSTR(column_name, start_position, length)
जहाँ:
column_name → जिस column से text लेना है (जैसे FIRST_NAME)

start_position → किस position से शुरू करना है

length → कितने characters निकालने हैं

# SELECT SUBSTR(first_name, 1, 4) FROM employees;

Explanation (Hindi में):
first_name → जिस column में नाम है
1 → पहला character से शुरू
4 → कुल 4 characters निकालो

<img width="1155" height="688" alt="image" src="https://github.com/user-attachments/assets/6fd7a298-89c4-4a05-856d-9ee4672df97b" />

# 2. how to display Last four character with First_name on Table of Employees

SQL Query

SELECT SUBSTR(first_name, -4) FROM employees;

अगर आप employee के first_name के आख़िरी 4 character देखना चाहते हैं, तो SUBSTR function का उपयोग किया जाता है और इसमें negative position दी जाती है।

SUBSTR string का हिस्सा निकालने के लिए use होता है।

जब हम negative number (-4) देते हैं, तो Oracle string के अंत (last) से count करना शुरू करता है।

first_name → जिस column से data लेना है

-4 → नाम के आखिरी 4 character

SUBSTR(first_name, -4) → first_name के last 4 characters दिखाता है।

<img width="1075" height="592" alt="image" src="https://github.com/user-attachments/assets/3a23948d-145c-4c8c-9c11-8a7851eb2acc" />

# 3. how to display Last 2 character with First_name on Table of Employees

SQL Query

SELECT SUBSTR(first_name, -2) FROM employees;

<img width="1075" height="592" alt="image" src="https://github.com/user-attachments/assets/c1f1eeb4-2e59-4aa1-b18e-23c1289aeef1" />

# 4.display employee_id and hire_date 

# SQL Query

SELECT employee_id, hire_date FROM employees;

SELECT → जिस data को देखना है उसे चुनने के लिए

employee_id, hire_date → ये दोनों columns दिखेंगे

FROM employees → employees table से data लिया जाएगा

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2602ed07-5d2c-4f08-a002-e553237f63cc" />












