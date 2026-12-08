# Library Management System

A desktop application for managing a library's books and staff, built with Java Swing and MySQL.

## Features

- Admin login
- View, add and remove books
- View, add and remove staff
- Edit admin credentials

## Tech Stack

- **Java** (JDK 26)
- **Java Swing** with the Nimbus look and feel, designed with the GUI form builder
- **JDBC** for database operations
- **MySQL** with MySQL Connector/J 5.1.49
- **Maven** for build and dependency management

## Database Setup

```sql
CREATE DATABASE library;
USE library;

CREATE TABLE admin (
    user_Id  VARCHAR(50) PRIMARY KEY,
    name     VARCHAR(100),
    password VARCHAR(100) NOT NULL,
    contact  VARCHAR(50)
);

CREATE TABLE books (
    book_Id  VARCHAR(20) PRIMARY KEY,
    category VARCHAR(100),
    name     VARCHAR(150),
    author   VARCHAR(100),
    copies   INT
);

CREATE TABLE staff (
    staff_Id VARCHAR(20) PRIMARY KEY,
    name     VARCHAR(100),
    contact  VARCHAR(50)
);

INSERT INTO admin VALUES ('admin', 'Admin', 'admin123', '0000000000');
```

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/mohammedashraf16/Library-Management-System.git
   ```
2. Run the SQL script above.
3. Set your MySQL username and password in the Java files under `src/main/java`.
4. Open the project as a Maven project and run `LoginFrame.java`.

## Screenshots

| Login | Dashboard |
|---|---|
| ![Login](screenshots/login.png) | ![Dashboard](screenshots/dashboard.png) |

| Books | Staff |
|---|---|
| ![Books](screenshots/books.png) | ![Staff](screenshots/staff.png) |

| Add Book | Add Staff |
|---|---|
| ![Add Book](screenshots/add-book.png) | ![Add Staff](screenshots/add-staff.png) |

| Remove Book | Remove Staff |
|---|---|
| ![Remove Book](screenshots/delete-book.png) | ![Remove Staff](screenshots/delete-staff.png) |

## Author

**Mohammed Ashraf** - [GitHub](https://github.com/mohammedashraf16)
