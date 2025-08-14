
# 📌 Employee Database App – README

## 1. Project Overview
Ye ek Java console application hai jo MySQL database ke saath CRUD operations (Create, Read, Update, Delete) perform karta hai.  
Isme JDBC ka use karke database connectivity banayi gayi hai.

---

## 2. Requirements
- **Java JDK** (8 ya uske baad ka version)
- **MySQL Server**
- **MySQL JDBC Driver** (`mysql-connector-j-x.x.x.jar`)
- VS Code / IntelliJ IDEA / Eclipse

---

## 3. Project Structure
```
EmployeeDatabaseApp/
│── lib/
│   └── mysql-connector-j-9.4.0.jar
│── src/
│   ├── DBConnection.java
│   ├── Employee.java
│   ├── EmployeeDAO.java
│   └── Main.java
└── readme.md
```

---

## 4. Setup Steps

### Step 1 – Add JDBC Driver
1. [Download MySQL Connector/J](https://dev.mysql.com/downloads/connector/j/).
2. JAR file ko project ke `lib/` folder me rakho.
3. Compile/run karte waqt classpath me include karo.

---

### Step 2 – Create Database & Table
MySQL me login karo:
```bash
mysql -u root -p
```

Database & table banao:
```sql
CREATE DATABASE IF NOT EXISTS company;
USE company;

CREATE TABLE employees (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    department VARCHAR(100) NOT NULL,
    salary DOUBLE NOT NULL
);
```

---

### Step 3 – Configure Database Connection
`DBConnection.java` me apna username/password update karo:
```java
String url = "jdbc:mysql://localhost:3306/company";
String username = "root"; // apna MySQL username
String password = "your_password"; // apna MySQL password
```

---

### Step 4 – Compile Project
Terminal me jao project root me:
```bash
javac -cp "lib/mysql-connector-j-9.4.0.jar;src" src/*.java
```

---

### Step 5 – Run Project
```bash
java -cp "lib/mysql-connector-j-9.4.0.jar;src" Main
```

---

## 5. How to Use
Program run karne ke baad menu aayega:
```
===== Employee Database Menu =====
1. Add Employee
2. View All Employees
3. Update Employee
4. Delete Employee
5. Exit
```
Number type karke option choose karo.

---

## 6. Key Concepts
- **JDBC** (Java Database Connectivity)
- **CRUD Operations**
- **PreparedStatement**
- **MySQL Connectivity**
- **Error Handling**
