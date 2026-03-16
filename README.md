# 🏦 Virtual Banking System (VBS)

![Java](https://img.shields.io/badge/Java-17-orange)
![Spring Boot](https://img.shields.io/badge/SpringBoot-3.5-green)
![MySQL](https://img.shields.io/badge/MySQL-8-blue)
![Build](https://img.shields.io/badge/Build-Maven-red)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

A **full-stack banking application** built using **Spring Boot** that enables secure digital banking operations including account creation, deposits, withdrawals, peer-to-peer transfers, and administrative monitoring.

The system implements **role-based access control, secure transaction validation, and audit logging** to ensure system reliability and data integrity.

---

# 🚀 Features

## 🔐 Secure Authentication
- User registration and login  
- Role-based access (**Customer / Admin**)  
- Unique username and email validation  

## 💰 Banking Operations
- Deposit funds into accounts  
- Withdraw funds with balance validation  
- Peer-to-peer money transfers  
- Automatic balance updates after each transaction  

## 📊 Transaction Tracking
- Personal **Passbook** for each user  
- Transaction history with timestamps  
- Complete **system audit logs**

## 👥 Admin Control
- Manage customer accounts  
- Search and sort users  
- Add or delete customers  
- View full system activity history  

## 🛡 Security & Validation
- Overdraft prevention  
- Self-transfer blocking  
- Input validation for transactions  
- Database uniqueness constraints  

---

# 🏗 System Architecture

The system follows a **3-tier architecture**.

### Frontend Layer
- HTML  
- CSS  
- JavaScript  

### Application Layer
- Spring Boot REST Controllers  
- Business Logic Services  
- Authentication & Validation  

### Data Layer
- MySQL Database  
- JPA / Hibernate ORM  

---

# 🧰 Tech Stack

| Layer | Technology |
|------|------------|
| Backend | Spring Boot 3.5.9 |
| Language | Java 17 |
| Database | MySQL 8 |
| ORM | JPA / Hibernate |
| Frontend | HTML5, CSS3, JavaScript |
| Build Tool | Maven |
| Server Port | 8081 |

---

# 📂 Project Structure

```
demo
│
├── src/main/java/com/vbs/demo
│   │
│   ├── controller
│   │   ├── UserController
│   │   ├── TransactionController
│   │   └── HistoryController
│   │
│   ├── models
│   │   ├── User
│   │   ├── Transaction
│   │   └── History
│   │
│   ├── dto
│   │   ├── LoginDto
│   │   ├── TransactionDto
│   │   ├── TransferDto
│   │   ├── UpdateDto
│   │   └── DisplayDto
│   │
│   └── repositories
│       ├── UserRepo
│       ├── TransactionRepo
│       └── HistoryRepo
│
├── src/main/resources
│   ├── application.properties
│   └── static
│       ├── login.html
│       ├── signup.html
│       ├── dashboard.html
│       ├── admin.html
│       └── history.html
│
├── pom.xml
└── README.md
```

---

# ⚙️ Installation & Setup

## 1️⃣ Clone Repository

```bash
git clone https://github.com/yourusername/vbs-banking-system.git
cd demo
```

## 2️⃣ Create Database

```sql
CREATE DATABASE springtest;
```

## 3️⃣ Configure Database

Edit the file:

```
src/main/resources/application.properties
```

Add:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/springtest
spring.datasource.username=root
spring.datasource.password=your_password
```

## 4️⃣ Run Application

```bash
mvn clean package
mvn spring-boot:run
```

## 5️⃣ Open Browser

```
http://localhost:8081
```

---

# 📡 REST API Endpoints

| Endpoint | Method | Description |
|--------|--------|-------------|
| `/register` | POST | Create new user |
| `/login` | POST | Authenticate user |
| `/get-details/{id}` | GET | Retrieve account details |
| `/update` | POST | Update user profile |
| `/deposit` | POST | Deposit funds |
| `/withdraw` | POST | Withdraw funds |
| `/transfer` | POST | Transfer money |
| `/passbook/{id}` | GET | View transaction history |

---

## Admin APIs

| Endpoint | Method | Description |
|--------|--------|-------------|
| `/users` | GET | List all users |
| `/users/{keyword}` | GET | Search users |
| `/add/{adminId}` | POST | Add customer |
| `/delete-user/{id}/admin/{adminId}` | DELETE | Delete user |
| `/histories` | GET | View system audit logs |

---

# 📊 Database Entities

## User

```
id
username
password
email
name
role
balance
```

## Transaction

```
id
userId
amount
currBalance
description
date
```

## History

```
id
description
date
```

---

# 🔒 Security Features

- Role-based access control  
- Overdraft protection  
- Self-transfer restriction  
- Audit logging  
- Input validation  
- Unique username and email constraints  

---

# 🎯 System Workflow

### Customer Flow

```
Register → Login → Dashboard → Deposit / Withdraw / Transfer → Passbook
```

### Admin Flow

```
Admin Login → Admin Panel → Manage Users → Monitor System Logs
```

---

# 📌 Future Improvements

- JWT authentication  
- Password encryption using BCrypt  
- Spring Security integration  
- React frontend  
- Docker container deployment  
- Payment gateway integration  

---

# 👨‍💻 Author

**Parth Ganatra**

Java Developer | Spring Boot Enthusiast