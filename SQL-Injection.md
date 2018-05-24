## What is SQL Injection ?
SQL injection (SQLi) is one of security weakness which occurs when the attackers trying to inject an unexpected SQL command causing the attacker to have control to the application's database such as drop table, accessing data, changing data and other undesirable things.

## Demonstration
### 1. Always true condition
//image<br>
In this condition, we want to see all data that have false condition by making always true condition.<br>
The SQL statement for this case is `SELECT first_name, last_name FROM users WHERE user_id = '$id';` where $id is string that user input. If the user only input '1' then the statement only return user that has id = 1. So to by pass this condition we only need to make 'always true condition' which will looks like `SELECT first_name, last_name FROM users WHERE [TRUE]`. [TRUE] is controlled by the user input and we can make a condition where 'P or TRUE' which will result always TRUE. <br>
For example:<br>
`SELECT first_name, last_name FROM users WHERE user_id = x or '1'='1';`<br>
`SELECT first_name, last_name FROM users WHERE user_id = x or '1';`<br>
//image

## What is Blind SQL Injection ?
Blind SQL injection is a type of SQL Injection attack that asks the database true or false questions and determines the answer based on the applications response. This attack is often used when the web application is configured to show generic error messages, but has not mitigated the code that is vulnerable to SQL injection. 