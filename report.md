# Task 15 – Darn SQL Injection (DVWA)

## 1. Introduction

SQL Injection is a common web application vulnerability that allows attackers to manipulate database queries by injecting malicious input. It occurs when user input is not properly validated or sanitized before being used in SQL statements.

This experiment was performed using Damn Vulnerable Web Application (DVWA) to understand how SQL Injection works under different security levels.

---

## 2. Objective

* To understand SQL Injection vulnerability
* To perform SQL Injection attacks using DVWA
* To analyze behavior under Low, Medium, and High security levels
* To understand how security mechanisms prevent attacks

---

## 3. Tools Used

* Kali Linux
* DVWA (Damn Vulnerable Web Application)
* Apache Web Server
* MariaDB Database
* Web Browser
* Burp Suite

---

## 4. Procedure

### 4.1 Setup DVWA

1. Start Apache and MariaDB services:

   ```
   sudo systemctl start apache2
   sudo systemctl start mariadb
   ```

2. Open browser and access:

   ```
   http://localhost/DVWA
   ```

3. Open setup page:

   ```
   http://localhost/DVWA/setup.php
   ```

4. Click **Create / Reset Database**

5. Login using:

   * Username: admin
   * Password: password

---

### 4.2 Access SQL Injection Module

1. After login, click **SQL Injection** from the left sidebar
2. The page displays a field to enter User ID

---

### 4.3 SQL Injection – Low Level

1. Go to **DVWA Security**

2. Set security level to **Low** and click Submit

3. Navigate to **SQL Injection**

4. Enter the payload:

   ```
   1' OR '1'='1
   ```

5. Click **Submit**

**Result:**
All user records were displayed.

**Explanation:**
At low security level, no input validation is applied. The user input is directly inserted into the SQL query, making the application vulnerable.

---

### 4.4 SQL Injection – Medium Level

1. Go to **DVWA Security**

2. Set security level to **Medium**

3. Open **SQL Injection** page

4. Launch Burp Suite and enable proxy interception

5. Configure the browser to route traffic through Burp Suite

6. Intercept the request when submitting a User ID

7. Modify the intercepted request:

   ```
   id=1 OR 1=1&Submit=Submit
   ```

8. Forward the request

**Result:**
All user records were displayed.

**Explanation:**
Although input restrictions were applied, they were bypassed by intercepting and modifying the request using Burp Suite. This demonstrates that basic filtering is not sufficient to prevent SQL Injection.

---

### 4.5 SQL Injection – High Level

1. Go to **DVWA Security**

2. Set security level to **High**

3. Open **SQL Injection** page

4. Click **“Click here to change your ID”**

5. Enter payload:

   ```
   1' OR '1'='1
   ```

6. Submit

**Result:**
The attack was restricted and did not return all records.

**Explanation:**
At high security level, stronger validation and secure query handling prevent SQL Injection attacks.

---

## 5. SQL Injection Overview

SQL Injection occurs when user input is directly included in SQL queries without validation.

Example vulnerable query:

SELECT first_name, last_name FROM users WHERE user_id = '$id';

Injected input:

1' OR '1'='1

This makes the condition always true and returns all records.

---

## 6. Results

* Low level: Vulnerable, all users retrieved
* Medium level: Vulnerable, bypass achieved using Burp Suite
* High level: Secure, attack restricted

---

## 7. Impact

* Unauthorized access to sensitive data
* Exposure of user credentials
* Data manipulation or deletion
* Complete database compromise

---

## 8. Prevention Techniques

* Use prepared statements (parameterized queries)
* Validate and sanitize user input
* Apply least privilege principle
* Use Web Application Firewalls (WAF)
* Conduct regular security testing

---

## 9. Conclusion

This experiment demonstrated how SQL Injection vulnerabilities can be exploited in web applications. Low and Medium levels were vulnerable, while High level provided better protection. The use of Burp Suite showed how attackers can bypass basic security mechanisms.

---

## 10. Screenshots

* SQL Injection page
* Low level result
* Medium level result
* High level result

---
