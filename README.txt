# Student Management System (Console-based, Java + JDBC)

## 📘 Setup Instructions

1. Install **Java JDK (17 or 21)** and **VS Code**.
2. Install these VS Code extensions:
   - Extension Pack for Java
   - Project Manager for Java
   - Debugger for Java

3. Install **MySQL** and create the database:
```sql
CREATE DATABASE studentdb;
USE studentdb;
CREATE TABLE students (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  age INT NOT NULL,
  course VARCHAR(50) NOT NULL
);
```

4. Download **MySQL Connector/J** from:
   https://dev.mysql.com/downloads/connector/j/

5. Place the connector `.jar` file inside a folder named `lib/` in your project.

6. To compile and run the project:
```bash
javac -cp ".;lib/mysql-connector-j-8.3.0.jar" src/main/StudentManagementApp.java
java -cp ".;lib/mysql-connector-j-8.3.0.jar;src" main.StudentManagementApp
```

7. Your DB credentials are set as:
   - Username: root
   - Password: anurag

Now, you can start coding your StudentDAO and main menu logic!
