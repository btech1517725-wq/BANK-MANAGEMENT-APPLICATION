# 🏦 Bank Management System Using C++

## 📌 Project Overview

The **Bank Management System** is a console-based application developed using C++. It is designed to simulate basic banking operations and provide a simple way to manage customer account information.

The application allows users to create new bank accounts, deposit money, withdraw money, check account balances, and display all existing accounts through an interactive menu-driven interface.

This project demonstrates the practical implementation of Object-Oriented Programming (OOP), file handling, classes, objects, constructors, functions, and conditional statements in C++.

It also uses file-based storage to maintain account information even after the program is closed.

---

## 🎯 Project Objectives

The main objectives of this project are:

- To develop a basic banking application using C++.
- To understand the practical implementation of Object-Oriented Programming.
- To perform basic banking operations through a menu-driven interface.
- To implement file handling for persistent data storage.
- To manage customer account information efficiently.
- To understand how real-world applications use programming concepts to solve practical problems.

---

## ✨ Key Features

### 1. Create New Account
- Create a new bank account.
- Enter customer account number.
- Store customer name and phone number.
- Enter the initial deposit amount.
- Prevent duplicate account numbers.

### 2. Deposit Money
- Deposit money into an existing account.
- Check the current account balance.
- Validate the deposit amount.
- Automatically update account records.

### 3. Withdraw Money
- Withdraw money from an existing account.
- Check the available account balance.
- Prevent withdrawals exceeding the available balance.
- Update the stored account information after successful withdrawal.

### 4. Check Account Balance
- Search for an account using its account number.
- Display customer information.
- Show the current account balance.

### 5. Display All Accounts
- Display all existing bank accounts.
- View account numbers, customer names, phone numbers, and balances.
- Show a message if no accounts are available.

### 6. Persistent Data Storage
- Store account information in `bank_accounts.dat`.
- Load previously saved account records.
- Update records after successful transactions.
- Maintain account information between program executions.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| C++ | Main programming language |
| Object-Oriented Programming | Organizing account and banking operations |
| Classes and Objects | Managing bank account information |
| File Handling | Saving and loading account records |
| ifstream | Reading account information |
| ofstream | Writing account information |
| Functions | Implementing individual banking operations |
| Standard Library | Input/output and string handling |

---

## 🧠 Concepts Implemented

This project provides practical experience with the following C++ concepts:

### Object-Oriented Programming
The application uses two main classes:

- `BankAccount`: Stores account information and implements deposit, withdrawal, display, and file operations.
- `Bank`: Handles account creation, searching, transactions, and displaying account records.

### Constructors
Both default and parameterized constructors are used to initialize account information.

### Encapsulation
Account details such as account number, customer name, phone number, and balance are maintained as private data members.

### File Handling
The application uses file streams to store and retrieve account information.

### Conditional Statements
Conditional statements validate deposit amounts, withdrawal amounts, and account availability.

### Loops and Switch Statements
A menu-driven loop allows users to perform multiple banking operations until they choose to exit.

---

## ⚙️ How the Application Works

The application follows a simple workflow:

1. The program starts and displays the main menu.
2. The user selects a banking operation.
3. The system requests the required account information.
4. The application searches for the requested account.
5. The selected operation is performed after validation.
6. Updated account information is saved to the data file.
7. The user can continue performing operations or exit the application.

---

## 📂 Project Structure

```text
BANK-MANAGEMENT-APPLICATION/
│
├── BankManagement.cpp
├── BankManagement.cpp,
├── README.md
├── RUN
└── .gitignore
```

### Important Files

| File | Description |
|---|---|
| `BankManagement.cpp` | Main C++ source code |
| `README.md` | Project documentation |
| `RUN` | Additional repository file |
| `bank_accounts.dat` | Account data file generated during execution |
| `temp.dat` | Temporary file used while updating account records |

**Note:** The account data and temporary files are generated during program execution.

---

## 💻 Installation and Execution

### Prerequisites

Before running the project, make sure you have:

- A C++ compiler such as GCC or MinGW.
- Visual Studio Code, Code::Blocks, or another C++ IDE.
- A terminal or command prompt.

### Step 1: Clone the Repository

```bash
git clone https://github.com/btech1517725-wq/BANK-MANAGEMENT-APPLICATION.git
```

### Step 2: Open the Project Directory

```bash
cd BANK-MANAGEMENT-APPLICATION
```

### Step 3: Compile the Program

Using GCC:

```bash
g++ BankManagement.cpp -o BankManagement
```

### Step 4: Run the Application

On Windows:

```bash
BankManagement.exe
```

On Linux:

```bash
./BankManagement
```

---

## 📋 Main Menu

When the program runs, it displays the following menu:

```text
====================================
       BANK MANAGEMENT SYSTEM
====================================
1. Create New Account
2. Deposit Money
3. Withdraw Money
4. Check Balance
5. Display All Accounts
6. Exit
====================================
Enter your choice:
```

Select an option to perform the corresponding banking operation.

---

## 📚 Learning Outcomes

By developing this project, I gained practical experience in:

- C++ programming fundamentals.
- Object-Oriented Programming.
- Classes, objects, and constructors.
- Data encapsulation.
- File handling using C++ streams.
- Reading and writing structured records.
- Input validation and conditional logic.
- Designing menu-driven applications.
- Implementing basic transaction operations.
- Managing persistent application data.

---

## 🚀 Future Improvements

The application can be enhanced with additional functionalities:

- Account modification and deletion.
- Customer login and authentication.
- Transaction history and receipt generation.
- Improved input validation.
- Account search using customer details.
- Separate savings and current account types.
- Graphical User Interface (GUI).
- Database integration using MySQL or SQLite.
- Improved security and data protection.

---

## ⚠️ Disclaimer

This is an educational C++ project developed to demonstrate basic banking operations and programming concepts.

It is not a production-ready banking application and should not be used to store real financial or sensitive customer information.

---

## 👨‍💻 Author

**Raunak**

GitHub: https://github.com/btech1517725-wq

---

## ⭐ Acknowledgement

This project helped me understand how fundamental C++ programming concepts can be applied to develop a practical application.

It provided hands-on experience with Object-Oriented Programming, file handling, data management, and basic transaction processing.
