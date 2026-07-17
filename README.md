# 💳 ATM Simulator System

<div align="center">

![Banner](https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=220&section=header&text=ATM%20Simulator%20System&fontSize=42&fontColor=ffffff&animation=fadeIn)

![Java](https://img.shields.io/badge/Java-17-orange?style=for-the-badge&logo=openjdk)
![Swing](https://img.shields.io/badge/Java-Swing-blue?style=for-the-badge)
![MySQL](https://img.shields.io/badge/MySQL-Database-blue?style=for-the-badge&logo=mysql)
![JDBC](https://img.shields.io/badge/JDBC-Enabled-success?style=for-the-badge)
![IDE](https://img.shields.io/badge/Eclipse-IDE-purple?style=for-the-badge&logo=eclipseide)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

</div>

---

# 📖 Overview

The **ATM Simulator System** is a Java Desktop Application developed using **Java Swing**, **JDBC**, and **MySQL**.

The application simulates the working of a real ATM by allowing users to securely perform banking operations such as:

- Account Registration
- Login Authentication
- Cash Deposit
- Cash Withdrawal
- Fast Cash
- Balance Enquiry
- PIN Change
- Mini Statement

This project demonstrates GUI development, database connectivity, and object-oriented programming concepts.

---

# ✨ Features

## 🔐 Authentication
- Secure Login
- PIN Verification
- User Registration

## 💰 Banking Services

- Deposit Money
- Withdraw Money
- Fast Cash
- Balance Enquiry
- Mini Statement
- PIN Change

## 🗄 Database

- MySQL Integration
- JDBC Connectivity
- Transaction Storage
- User Account Management

---

# 🛠 Tech Stack

| Technology | Usage |
|------------|-------|
| Java | Programming Language |
| Swing | GUI Development |
| JDBC | Database Connectivity |
| MySQL | Database |
| Eclipse IDE | Development |

---

# 📂 Project Structure

```
ATM-Simulator
│
├── src/
│   ├── Login.java
│   ├── Signup.java
│   ├── Deposit.java
│   ├── Withdraw.java
│   ├── BalanceEnquiry.java
│   ├── FastCash.java
│   ├── MiniStatement.java
│   ├── PinChange.java
│   └── Conn.java
│
├── icons/
│
├── database/
│   └── atm.sql
│
└── README.md
```

---

# 🖥 Application Screens

## Login Screen

<p align="center">
<img src="assets/login.png" width="700">
</p>

---

## Signup Screen

<p align="center">
<img src="assets/signup.png" width="700">
</p>

---

## ATM Menu

<p align="center">
<img src="assets/menu.png" width="700">
</p>

---

## Deposit Screen

<p align="center">
<img src="assets/deposit.png" width="700">
</p>

---

## Withdrawal Screen

<p align="center">
<img src="assets/withdraw.png" width="700">
</p>

---

## Balance Enquiry

<p align="center">
<img src="assets/balance.png" width="700">
</p>

---

# 🎬 Demo

Add your GIF here

```
assets/demo.gif
```

Example

```markdown
![Demo](assets/demo.gif)
```

---

# ⚙ Installation

## Clone Repository

```bash
git clone https://github.com/karivetisandeepvarma/ATM-Simulator.git
```

---

## Open in Eclipse

Import as

```
Existing Java Project
```

---

## Configure MySQL

Create Database

```sql
CREATE DATABASE bankmanagementsystem;
```

Import the SQL file.

Update database credentials inside

```
Conn.java
```

Example

```java
String url="jdbc:mysql://localhost:3306/bankmanagementsystem";
String username="root";
String password="your_password";
```

---

## Add MySQL Connector

Download MySQL Connector JAR

Add

```
Build Path
→ Configure Build Path
→ Libraries
→ Add External JARs
```

---

## Run

Execute

```
Login.java
```

---

# 🗃 Database Tables

Example

```
signup
signuptwo
signupthree
bank
login
```

---

# 🚀 Future Enhancements

- Internet Banking
- Mobile Banking
- OTP Verification
- Email Notifications
- QR Code Payments
- UPI Integration
- Admin Dashboard
- Transaction Analytics
- Dark Mode
- Multi-language Support

---

# 📸 Screenshots

| Login | ATM |
|-------|------|
| ![](assets/login.png) | ![](assets/menu.png) |

| Deposit | Withdraw |
|---------|-----------|
| ![](assets/deposit.png) | ![](assets/withdraw.png) |

---

# 🎯 Learning Outcomes

This project helped in understanding

- Object-Oriented Programming
- Java Swing GUI
- Event Handling
- JDBC Connectivity
- SQL Queries
- Database Design
- Exception Handling
- Software Development Concepts

---

# 👨‍💻 Author

**KARIVETI SANDEEP VARMA**

Electronics & Communication Engineering

Java Developer | SQL | JDBC | Swing | MySQL | Manual Testing

GitHub

https://github.com/karivetisandeepvarma

LinkedIn

(Add your LinkedIn Profile)

---

# 🤝 Contributing

Contributions are welcome.

1. Fork the repository

2. Create a new branch

```bash
git checkout -b feature-name
```

3. Commit

```bash
git commit -m "Added Feature"
```

4. Push

```bash
git push origin feature-name
```

5. Create Pull Request

---

# ⭐ Support

If you like this project,

🌟 Star the repository

🍴 Fork it

📢 Share it

---

# 📄 License

This project is licensed under the MIT License.

---

<div align="center">

### ⭐ Thanks for Visiting ⭐

Made with ❤️ using Java & MySQL

</div>
