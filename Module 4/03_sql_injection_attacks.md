# **Module 4 – Software Vulnerabilities**

## **SQL Injection Attack (SQLi)**

### **1. Definition**

**SQL Injection (SQLi)** is a type of cyberattack in which an attacker inserts malicious SQL statements into an application's input fields to manipulate the database.

It occurs when an application uses user input directly in SQL queries without proper validation or parameterization.

Through SQL injection, an attacker may access confidential information, modify records, delete data or bypass login authentication.

**Example:** A website has a login form connected to a database. If the application does not handle user input securely, an attacker may manipulate the SQL query to bypass the login process.

### **2. Working of SQL Injection Attack**

SQL injection generally works through the following steps:

1. **Identify Vulnerable Input:** The attacker identifies an input field, such as a login form or search box, that communicates with a database.
2. **Inject Malicious Input:** The attacker enters specially crafted SQL input.
3. **Query Manipulation:** The application combines the input with its SQL query without proper protection.
4. **Database Execution:** The database executes the manipulated query.
5. **Unauthorized Access:** The attacker may retrieve, modify or delete database information depending on the application's database permissions.

### **Diagram**

![alt text](image-3.png)

### **3. Example of SQL Injection**

Consider a website login system that uses the following SQL query:

```
SELECT * FROM users
WHERE username = 'admin'
AND password = '12345';
```

If the application directly joins user input into the query, an attacker may manipulate its conditions.

For example, the attacker could try an input that changes the query's logical condition so that authentication succeeds without a valid password.

**Main reason:** The application treats user input as part of the SQL command instead of treating it only as data.

### **4. Types of SQL Injection Attacks**

**1. In-band SQL Injection**

- The attacker uses the same communication channel to send malicious input and receive results.
- It is one of the most common types.
- Example: Retrieving database information through a vulnerable webpage.

**2. Error-Based SQL Injection**

- The attacker uses database error messages to understand the database structure.
- Detailed error messages may reveal table names, column names or database information.

**3. Union-Based SQL Injection**

- The attacker misuses the SQL `UNION` operator to combine results from different database queries.
- It may allow unauthorized retrieval of information from other database tables.

**4. Blind SQL Injection**

- The application does not directly display database results or useful error messages.
- The attacker observes changes in application behaviour to infer information.

Blind SQL injection is commonly divided into:

- **Boolean-Based:** Observes differences in responses based on true or false conditions.
- **Time-Based:** Observes response delays to infer information.

**5. Out-of-Band SQL Injection**

- The attacker uses a separate communication channel to obtain database information.
- It is possible only when the database environment supports suitable external communication.

### **5. Effects of SQL Injection**

1. **Unauthorized Data Access:** Attackers may access confidential database records.
2. **Authentication Bypass:** Attackers may bypass login mechanisms.
3. **Data Modification:** Important database records may be changed.
4. **Data Deletion:** Database records or tables may be deleted.
5. **Data Theft:** Personal, financial and business information may be stolen.
6. **System Compromise:** In certain configurations, SQL injection may lead to further compromise of the database server.

### **6. Prevention of SQL Injection**

1. **Parameterized Queries:** Use prepared statements to separate SQL commands from user input. This is the most important prevention method.
2. **Input Validation:** Validate user input according to expected formats and data types.
3. **Stored Procedures:** Use safely implemented stored procedures where appropriate.
4. **Least Privilege:** Give database accounts only the permissions they actually require.
5. **Avoid Dynamic SQL:** Do not construct SQL queries by directly joining untrusted user input.
6. **Error Handling:** Do not expose detailed database error messages to users.
7. **Security Testing:** Perform regular vulnerability assessments and penetration testing.
8. **Web Application Firewall (WAF):** Use a WAF as an additional layer to detect and filter suspicious requests.

### **7. Conclusion**

SQL Injection is a serious web application vulnerability that occurs when an application handles user input insecurely while communicating with a database. It can result in unauthorized access, data theft, data modification and authentication bypass. Parameterized queries, input validation and proper access control are important methods of preventing SQL injection.

**Exam revision – Remember these points**

- **SQLi:** Injecting malicious SQL commands through application input.
- **Main cause:** Unsafe construction of SQL queries.
- **Main target:** Database.
- **Common types:** In-band, Error-Based, Union-Based, Blind and Out-of-Band.
- **Best prevention:** Parameterized queries / Prepared Statements.