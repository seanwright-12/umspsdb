# 🧩 User Management System in PHP (Stored Procedure)

![PHP](https://img.shields.io/badge/PHP-5.6%20%7C%207.x-blue?logo=php)
![MySQL](https://img.shields.io/badge/MySQL-5.x-orange?logo=mysql)
![XAMPP](https://img.shields.io/badge/Environment-XAMPP%2FWAMP%2FMAMP%2FLAMP-lightgrey?logo=apache)
![License](https://img.shields.io/badge/License-Educational-green)
![Last Updated](https://img.shields.io/badge/Updated-November%202022-yellow)

---

## 📘 Overview
This project is a **User Management System** developed in **PHP** using **MySQL Stored Procedures**.  
It demonstrates secure and efficient database operations for user and admin management, with a clean interface and modular design.

---

## ⚙️ Technical Specifications

| Category | Details |
|-----------|----------|
| **Project Name** | User Management System in PHP Stored Procedure |
| **Language Used** | PHP 5.6, PHP 7.x |
| **Database** | MySQL 5.x |
| **User Interface Design** | HTML, AJAX, jQuery, JavaScript |
| **Web Browser Compatibility** | Mozilla Firefox, Google Chrome, Internet Explorer 8, Opera |
| **Software Environment** | XAMPP / WAMP / MAMP / LAMP (anyone) |
| **Last Updated** | 10 November 2022 |

---

## 🧠 Concept: Stored Procedures in PHP
A **stored procedure** is a set of SQL commands compiled and stored on the database server.  
Once stored, client applications can execute it repeatedly without recompilation, improving performance and reducing network traffic.

### 🔍 Advantages over Dynamic SQL
- Removes overhead  
- Reduces network traffic  
- Encapsulates business logic  
- Delegates access rights  
- Provides protection against SQL injection attacks  

---

## 🧩 Project Modules

### 👤 User Module
- User signup  
- User login  
- Password recovery  
- Profile editing  
- Change password  

### 🛠️ Admin Module
- Admin login  
- Password recovery  
- Dashboard access  
- Manage users (update/delete profiles)  
- Change password  

---

## 🗄️ Stored Procedures Used

### 👥 User Module
- `sp_signup` – User signup  
- `sp_checkemailavailability` – Check email availability  
- `sp_userlogin` – User login  
- `sp_userpwdrecoveryvalidation` – Validate user for password recovery  
- `sp_userprofile` – View user profile  
- `sp_userupdateprofile` – Update user profile *(used in both modules)*  
- `sp_useremailupdation` – Update user email *(used in both modules)*  
- `sp_usercurrentpwdvalidate` – Validate current password  
- `sp_userchangepwd` – Change password  

### 🧑‍💼 Admin Module
- `sp_adminlogin` – Admin login  
- `sp_adminpwdrecoveryvalidation` – Validate admin for password recovery  
- `sp_adminpasswordrecovery` – Reset admin password  
- `sp_adminprofile` – View admin profile  
- `sp_admindashboard` – View admin dashboard  
- `sp_recent15users` – View 15 recent registered users  
- `sp_allregisteredusers` – View all registered users  
- `sp_userdeletion` – Delete user profile  
- `sp_userupdateprofile` – Update user profile *(used in both modules)*  
- `sp_useremailupdation` – Update user email *(used in both modules)*  
- `sp_admincurrentpwdvalidate` – Validate admin current password  
- `sp_adminchangepwd` – Change admin password  

---

## 🧰 How to Run the Project

1. **Download** the ZIP file  
2. **Extract** and copy the `ums-sp` folder  
3. **Paste** inside your root directory:  
   - XAMPP → `xampp/htdocs`  
   - WAMP → `wamp/www`  
   - LAMP → `var/www/html`  
4. **Open** PHPMyAdmin → [http://localhost/phpmyadmin](http://localhost/phpmyadmin)  
5. **Create** a database named `umspsdb`  
6. **Import** `regdb.sql` from the SQL folder inside the ZIP package  
7. **Run** the project → [http://localhost/ums-sp](http://localhost/ums-sp)

---

## 🔑 Login Credentials

### 👤 User
- **Username:** `anujk@gmail.com`  
- **Password:** `Test@123`  
*(or register a new user)*

### 🧑‍💼 Admin
- **Username:** `admin`  
- **Password:** `Test@123`

---

## 🧩 Features Summary
- Secure authentication using stored procedures  
- Password recovery and validation  
- Profile management for users and admins  
- Dashboard analytics for admin  
- SQL injection protection  
- Modular architecture for scalability  

---

## 🧠 Author & License
Developed for educational and demonstration purposes.  
You may modify and use it for learning or internal projects.

---

## 📎 Additional Resources
- **[Understanding Stored Procedures](ca://s?q=Explain_stored_procedures_in_PHP_and_MySQL)**  
- **[Setting up XAMPP for PHP projects](ca://s?q=Set_up_XAMPP_for_PHP_projects)**  
- **[Importing SQL files in PHPMyAdmin](ca://s?q=Import_SQL_file_in_PHPMyAdmin)**  
- **[Deploying PHP projects to GitHub](ca://s?q=Upload_PHP_project_to_GitHub)**  

---
