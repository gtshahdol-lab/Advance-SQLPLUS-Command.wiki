# 1. how to display First four character with First_name on Table of Employees

UBSTR Function क्या है 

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


