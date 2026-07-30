# 🏨 Hotel Room Booking & Guest Management System

A **console-based Hotel Room Booking and Guest Management System** developed using **Python**. The project allows hotel staff to manage guest records through a simple menu-driven interface.

## 📌 Project Overview

This project demonstrates the implementation of a basic hotel management workflow using core Python programming concepts.

The system provides options to:

* Add a new guest/member
* Select a room type
* Store guest details
* Search for an existing guest
* Delete guest records
* Display all registered guests
* Authenticate users through a password
* Clear the console screen for better interaction

## 🚀 Features

### 🔐 Login Authentication

The system starts with a basic login mechanism and validates the entered password before providing access to the management menu.

### 🛏️ Room Selection

Users can select between two room categories:

* **Normal Room** — ₹500 per day
* **AC Room** — ₹1000 per day

### 👤 Guest Registration

The system collects:

* Guest name
* Room number
* Date
* Room type
* Automatically generated serial number

### 🔎 Guest Search

Users can search for a guest using their name and view the stored details.

### 🗑️ Guest Deletion

Existing guest records can be searched and removed from the system.

### 📋 Display All Records

All currently registered guest records can be displayed through the menu.

## 🛠️ Technologies Used

* **Programming Language:** Python
* **Concepts:** Functions, Lists, Loops, Conditional Statements, User Input
* **Modules:** `os`
* **Application Type:** Console-based application

## 🧠 Python Concepts Demonstrated

This project was developed to practice fundamental Python programming concepts, including:

* Functions
* Global variables
* Lists and nested lists
* `if-elif-else` conditions
* `for` loops
* User input handling
* Boolean flags
* List operations
* Basic authentication
* Menu-driven programming
* Operating-system dependent screen clearing

## 📂 Project Structure

```text
Hotel-Room-Booking-System/
│
├── hotel_management.py
└── README.md
```

## ▶️ How to Run

### 1. Clone the repository

```bash
git clone <your-github-repository-url>
```

### 2. Navigate to the project directory

```bash
cd Hotel-Room-Booking-System
```

### 3. Run the Python program

```bash
python hotel_management.py
```

## 🔑 Demo Login

For the current development version:

```text
Password: 1234
```

> ⚠️ This password is hard-coded for demonstration purposes and should be replaced with secure authentication in a real-world application.

## 📋 Sample Menu

```text
-----CALLBACK HOTEL------

Login
Enter the Name:
Enter the Password:

Menu:
1) Add Member
2) Exist Member
3) Delete Member
4) Display All
5) Exit
```

## 📚 Future Improvements

The current project is a basic console application. It can be extended by adding:

* Room availability checking
* Automatic bill calculation
* Check-in and check-out functionality
* Multiple-night booking
* File/database storage
* SQLite or MySQL integration
* Secure password handling
* Guest ID-based searching
* Graphical User Interface (GUI)
* Exception handling and input validation
* Separate admin and staff login systems

## 🎯 Learning Outcome

This project helped strengthen my understanding of **Python fundamentals, menu-driven application development, data handling using lists, functions, conditional logic, and basic CRUD operations**.

---

**Developed by Prakash B**
