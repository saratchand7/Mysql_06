# 🚀 MySQL & Database Management

Welcome to my MySQL and Database Management repository.

This repository showcases my hands-on learning journey in
MySQL, Structured Query Language (SQL) and Relational
Database Management Systems (RDBMS) through 17 days of
structured learning and practical implementations.

The primary focus is on database design, data manipulation,
data retrieval, relational database concepts and advanced
SQL query development.

---

## 🏷️ Technologies

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-025E8C?style=for-the-badge&logo=database&logoColor=white)

---

## 📚 Day-Wise Learning Journey

| Day | Topic | Concepts Covered |
|-----|-------|------------------|
| [Day 1](./day%201.txt) | Database Fundamentals | Frontend, backend, APIs, DBMS and RDBMS |
| [Day 2](./day%202.txt) | Introduction to SQL | Client-server architecture and SQL command categories |
| [Day 3](./day%203.txt) | DDL Commands | Database creation, tables and schema modification |
| [Day 4](./day%204.txt) | DML Commands | INSERT, UPDATE, DELETE and TRUNCATE |
| [Day 5](./day%205.txt) | Constraints | Data integrity, NOT NULL and UNIQUE |
| [Day 6](./day%206.txt) | DCL Commands | User creation, GRANT and REVOKE |
| [Day 7](./day%207.txt) | SQL Operators | Arithmetic, comparison and logical operators |
| [Day 8](./day%208.txt) | Special Operators | BETWEEN, IN, CASE, LIKE and NULL handling |
| [Day 9](./day%209.txt) | SQL Functions | System information and aggregate queries |
| [Day 10](./day%2010.txt) | Numeric Functions | Mathematical functions, grouping and aggregation |
| [Day 11](./day%2011.txt) | Date and Time Functions | Date extraction, calculations and manipulation |
| [Day 12](./day%2012.txt) | Normalization | Database restructuring and reducing redundancy |
| [Day 13](./day%2013.txt) | Set Operators and Joins | UNION, UNION ALL and SQL joins |
| [Day 14](./day%2014.txt) | Practical Joins | Multi-table queries and assignments |
| [Day 15](./day%2015.txt) | Subqueries | Single-row, multi-row, nested and correlated queries |
| [Day 16](./day%2016.txt) | Views | Virtual tables and reusable queries |
| [Day 17](./day%2017.txt) | Transactions and Procedures | ACID properties, COMMIT, ROLLBACK and stored procedures |

---

## 🗄️ Database Fundamentals

- Data, fields, records and databases
- Database Management Systems (DBMS)
- Relational Database Management Systems (RDBMS)
- Client-server architecture
- Database schemas
- Tables, rows and columns
- Frontend and backend communication
- Application Programming Interfaces (APIs)
- Relational data management

---

## 💻 SQL Command Categories

| Category | Full Form | Commands |
|----------|-----------|----------|
| DDL | Data Definition Language | CREATE, ALTER, DROP, TRUNCATE |
| DML | Data Manipulation Language | INSERT, UPDATE, DELETE |
| DQL | Data Query Language | SELECT |
| DCL | Data Control Language | GRANT, REVOKE |
| TCL | Transaction Control Language | COMMIT, ROLLBACK |

### 🔹 Data Definition Language (DDL)

- Creating databases and schemas
- Creating tables
- Modifying table structures
- Adding and modifying columns
- Dropping database objects
- Removing table records using TRUNCATE

### 🔹 Data Manipulation Language (DML)

- Inserting single and multiple records
- Updating existing records
- Deleting records based on conditions
- Performing conditional data manipulation

### 🔹 Data Query Language (DQL)

- Retrieving records using SELECT
- Filtering records using WHERE
- Sorting results using ORDER BY
- Grouping records using GROUP BY
- Filtering grouped results using HAVING
- Retrieving calculated values

### 🔹 Data Control Language (DCL)

- Creating database users
- Managing database privileges
- Granting user permissions
- Revoking user permissions
- Controlling database access

### 🔹 Transaction Control Language (TCL)

- Transaction management
- COMMIT
- ROLLBACK
- Maintaining database consistency
- Understanding ACID properties

---

## 🔐 Database Constraints

Database constraints help maintain data integrity,
consistency and reliability.

Concepts covered:

- NOT NULL
- UNIQUE
- Primary keys
- Foreign keys and table relationships
- Data integrity
- Duplicate record prevention

---

## 🧮 SQL Operators

| Operator Type | Operators |
|---------------|-----------|
| Arithmetic | +, -, *, /, % |
| Comparison | =, !=, >, <, >=, <= |
| Logical | AND, OR, NOT |
| Range | BETWEEN |
| Membership | IN, NOT IN |
| Pattern Matching | LIKE |
| NULL Handling | IS NULL, IS NOT NULL |
| Conditional Expressions | CASE |
| Subquery Operators | ANY, ALL, EXISTS |

---

## ⚙️ MySQL Functions

### 🔹 Aggregate Functions

- COUNT()
- SUM()
- AVG()
- MIN()
- MAX()

### 🔹 Numeric Functions

- ABS()
- CEIL()
- FLOOR()
- ROUND()
- MOD()
- POW()
- POWER()
- SQRT()
- EXP()
- RAND()
- SIGN()
- GREATEST()
- LEAST()
- PI()
- RADIANS()
- DEGREES()
- HEX()
- OCT()
- BIN()

### 🔹 Date and Time Functions

- CURDATE()
- CURTIME()
- NOW()
- DATE()
- TIME()
- YEAR()
- MONTH()
- DAY()
- WEEK()
- DAYOFMONTH()
- DAYOFWEEK()
- DATE_ADD()
- DATE_SUB()
- DATEDIFF()
- TIMESTAMPDIFF()

### 🔹 System Information Functions

- DATABASE()
- VERSION()
- Current date and time information

---

## 🔗 SQL Joins

SQL joins are used to retrieve related data from
multiple database tables.

| Join Type | Description |
|-----------|-------------|
| INNER JOIN | Returns matching records from both tables |
| LEFT JOIN | Returns all left-table records and matching right-table records |
| RIGHT JOIN | Returns all right-table records and matching left-table records |
| CROSS JOIN | Returns all possible combinations of records |
| SELF JOIN | Joins a table with itself |

Practical implementations include:

- Retrieving employee and department information
- Managing employee and project relationships
- Combining multiple database tables
- Identifying matched and unmatched records
- Performing aggregation with joins

---

## 🔄 SQL Set Operators

| Operator | Purpose |
|----------|---------|
| UNION | Combines query results and removes duplicates |
| UNION ALL | Combines query results including duplicates |
| INTERSECT | Returns common records between queries |
| EXCEPT | Returns records from the first query that are absent from the second |

The repository includes notes on set operations and
practical implementations using UNION and UNION ALL.

---

## 🧩 SQL Subqueries

Subqueries are used to perform complex database operations
by nesting one SQL query inside another query.

Concepts covered:

- Single-row subqueries
- Multi-row subqueries
- Nested subqueries
- Correlated subqueries
- IN and NOT IN
- ANY and ALL
- EXISTS and NOT EXISTS
- Comparison-based subqueries

---

## 📐 Database Normalization

Database normalization is used to organize relational
database tables and reduce unnecessary data redundancy.

Practical learning includes:

- Identifying redundant data
- Organizing data into separate tables
- Establishing table relationships
- Separating student, course and trainer information
- Improving database consistency
- Maintaining structured relational data

---

## 👁️ SQL Views

Views provide a virtual representation of data retrieved
from one or more database tables.

Concepts covered:

- Creating views
- Retrieving data through views
- Simplifying complex queries
- Reusing SQL queries
- Presenting selected database information
- Understanding the advantages of views

---

## 🔄 Transaction Management

Transaction management ensures that related database
operations are executed as a single logical unit.

### ACID Properties

| Property | Description |
|----------|-------------|
| Atomicity | All operations succeed or none are applied |
| Consistency | Maintains a valid database state |
| Isolation | Controls interference between concurrent transactions |
| Durability | Committed changes remain permanent |

### Transaction Concepts

- Transaction execution
- COMMIT operations
- ROLLBACK operations
- Database consistency
- Fund transfer scenarios
- Maintaining data integrity

---

## 📦 Stored Procedures

Stored procedures are reusable SQL programs stored
within the database.

Concepts covered:

- Introduction to stored procedures
- Creating stored procedures
- Executing stored procedures
- Reusable SQL statements
- Advantages and limitations of stored procedures
- Database-level programming

---

## 🛠️ Technology Stack

| Technology | Purpose |
|------------|---------|
| MySQL 8.0 | Relational database management |
| SQL | Database operations and query development |
| MySQL Command Line Client | Executing and testing SQL queries |
| Git | Version control |
| GitHub | Source code and learning documentation |
| Text Files | SQL notes, exercises and execution records |

---

## 🏗️ Learning Approach

```mermaid
graph TD
    A[Database Fundamentals] --> B[SQL Commands]
    B --> C[Constraints and Operators]
    C --> D[SQL Functions]
    D --> E[Database Normalization]
    E --> F[Joins and Set Operators]
    F --> G[Subqueries]
    G --> H[Views]
    H --> I[Transaction Management]
    I --> J[Stored Procedures]
```

The learning approach focuses on developing a strong
foundation in relational databases before progressing
towards advanced SQL concepts.

---

## 📂 Repository Structure

```text
Mysql_06/
│
├── SQL.txt
├── day 1.txt
├── day 2.txt
├── day 3.txt
├── day 4.txt
├── day 5.txt
├── day 6.txt
├── day 7.txt
├── day 8.txt
├── day 9.txt
├── day 10.txt
├── day 11.txt
├── day 12.txt
├── day 13.txt
├── day 14.txt
├── day 15.txt
├── day 16.txt
└── day 17.txt
```

Each day-wise file contains theoretical concepts,
SQL syntax, practical exercises, query examples
or MySQL command-line execution records.

---

## 🚀 Getting Started

### Prerequisites

- MySQL Server 8.0
- MySQL Command Line Client or MySQL Workbench
- Git
- Visual Studio Code or any text editor

### Clone the Repository

```bash
git clone https://github.com/saratchand7/Mysql_06.git
```

### Navigate to the Repository

```bash
cd Mysql_06
```

### Connect to MySQL

```bash
mysql -u root -p
```

Enter your MySQL password when prompted.

### Create a Practice Database

```sql
CREATE DATABASE mysql_practice;

USE mysql_practice;
```

### Execute SQL Queries

- Open the day-wise text files.
- Review the SQL concepts and examples.
- Copy individual SQL statements into MySQL.
- Execute queries and analyze the results.
- Practice database operations using sample data.

Note: The repository contains learning notes and
command-line transcripts rather than directly
executable SQL script files. Some exercises require
tables created in earlier examples.

Use a separate practice database when executing
UPDATE, DELETE, DROP or TRUNCATE commands.

---

## 💡 Technical Highlights

- Relational database management
- Database schema creation
- SQL command implementation
- Data manipulation and retrieval
- Conditional query development
- Database constraints
- User privilege management
- Numeric and aggregate functions
- Date and time manipulation
- Multi-table joins
- Database normalization
- Advanced subqueries
- SQL views
- Transaction management
- ACID properties
- Stored procedures
- SQL error analysis and troubleshooting

---

## 🎯 Learning Objectives

- Strengthen SQL and MySQL fundamentals.
- Understand relational database architecture.
- Develop structured database schemas.
- Perform efficient data retrieval and manipulation.
- Maintain data integrity using constraints.
- Understand database access control.
- Write complex queries using joins and subqueries.
- Reduce data redundancy through normalization.
- Understand transaction management.
- Develop reusable SQL stored procedures.
- Build a strong foundation for backend development.

---

## 📖 Learning Resources

- [MySQL Official Documentation](https://dev.mysql.com/doc/)
- [MySQL 8.0 Reference Manual](https://dev.mysql.com/doc/refman/8.0/en/)
- [MySQL Workbench](https://www.mysql.com/products/workbench/)
- [SQL Tutorial](https://www.w3schools.com/sql/)
- [Git Documentation](https://git-scm.com/doc)
- [GitHub Documentation](https://docs.github.com/)

---

## 👨‍💻 Developer

**Chintala Sarat Chand**

MCA Graduate | Python Full Stack Developer

Passionate about software development, relational databases,
backend technologies, problem-solving and continuous learning.

This repository represents my practical learning experience
in MySQL and database management as part of my full stack
development journey.

🔗 GitHub: [saratchand7](https://github.com/saratchand7)

---

## ⭐ Support

If you find this repository useful, consider giving it a star.

Feedback and suggestions are always welcome.

---

<div align="center">

**💻 Learn • Query • Analyze • Develop • Improve**

**Strong Databases. Stronger Applications.**

**Consistency Today. Excellence Tomorrow.**

</div>
