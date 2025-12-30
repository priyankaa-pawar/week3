

## 📌 Project Overview

The **Library Management System** is a console-based Java application developed using **Object-Oriented Programming (OOP)** principles.
It helps manage books and library members, allowing users to **add books, register members, borrow/return books, search books, and display available records**.

This project focuses on **encapsulation, classes, objects, ArrayList usage, and menu-driven programming**.

---

## 🎯 Objectives

* Understand and apply **OOP concepts in Java**
* Implement **encapsulation using private fields and public getters/setters**
* Manage real-world entities like **Book, Member, and Library**
* Build a **menu-driven console application**
* Practice **searching, validation, and data handling**

---

## 🛠️ Technologies Used

* **Programming Language:** Java
* **Concepts:** OOP (Classes, Objects, Encapsulation)
* **Data Structure:** ArrayList
* **IDE:** VS Code / IntelliJ / Eclipse
* **Input Method:** Scanner

---

## 📂 Project Structure

```
LibraryManagementSystem/
│
├── README.md
│
├── src/
│   ├── LibrarySystem.java
│
├── docs/
│   ├── Project_Report.pdf
│   └── Class_Diagram.png
│
├── sample_data/
│   ├── sample_books.xlsx
│   └── sample_members.xlsx
```

---

## ⚙️ Setup Instructions (How to Run)

1. Install **Java JDK (8 or above)**
2. Open terminal or command prompt
3. Navigate to the `src` folder
4. Compile the program:

   ```bash
   javac LibrarySystem.java
   ```
5. Run the program:

   ```bash
   java LibrarySystem
   ```
6. Follow the on-screen menu options

---

## 🧩 Features

* Add new books to library
* Register new members
* Display all books
* Display available books
* Search books by **title / author / genre**
* Borrow and return books
* Validate book availability
* Menu-driven interface

---

## 🧱 Class Description

### 📘 Book Class

* ISBN
* Title
* Author
* Genre
* Availability status

### 👤 Member Class

* Member ID
* Name
* Contact
* Borrowed books list

### 🏛️ Library Class

* Manages books and members
* Handles search, borrow, and return operations

### ▶️ LibrarySystem Class

* Main class
* Handles user interaction and menu system

---

## 🔍 OOP Concepts Used

* **Encapsulation** – Private variables with getters/setters
* **Classes & Objects** – Book, Member, Library
* **Abstraction** – Library operations hidden from user
* **Data Hiding** – Controlled access to data

---

## 🧪 Testing & Validation

* Borrowing unavailable books is restricted
* Returning only borrowed books is allowed
* Search handles partial keyword matching
* Invalid menu inputs handled safely

---

## 📊 Sample Output

```
=== LIBRARY MANAGEMENT SYSTEM ===
1. Add New Book
2. Register New Member
3. Display All Books
4. Display Available Books
5. Search Books
6. Borrow Book
7. Return Book
8. Exit
```

---

## 📚 Data Source

* User input through console
* Sample data provided in `sample_data` folder

---

## 📦 Project Type

**Academic Mini Project**

---

## 🏷️ Project Information

* **Project Name:** Library Management System
* **Company Name:** Academic Mini Project
* **Course:** Object-Oriented Programming (Java)
* **Semester:** SYBSc IT

---

## ✅ Conclusion

This project successfully demonstrates how **Java OOP concepts** can be applied to solve real-world problems using a **clean, structured, and maintainable approach**.

