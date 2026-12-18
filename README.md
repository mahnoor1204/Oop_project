# Oop_project
Student Management System

A Java console-based Student Management System developed as a Lab Project for Object Oriented Programming (OOP).

This project helps manage student records easily, fast, and without mistakes - no paper work needed.

---

Group Members

**Class / Section:** INFT - 3A  
**Instructor:** Huzaifa Maqbool  
**University:** Khwaja Fareed UEIT, Rahim Yar Khan

| Sr. No. | Student Name | Registration Number |
| :---: | :--- | :--- |
| 1 | Misbah Zafar | INFT251101051 |
| 2 | Azka Sarwar | INFT251101049 |
| 3 | Umme Habiba | INFT251101008 |
| 4 | Mahnoor Sohail | INFT251101053 |

---

About The Project

This is a Java console-based application. It stores student name, registration number, department, and marks of 3 subjects:
- Computer Network
- COAL
- Expository Language

It automatically calculates Total Marks (out of 300), Percentage, and Grade.

Features

- Add Student
- View All Students
- Search Student by Registration Number
- Update Student (Name + Marks)
- Delete Student
- Auto Calculate Total, Percentage and Grade
- Handles "Student Not Found!" case
- User-friendly Menu-based Interface
- 7 Default Students already added

Tools and Technologies Used

- **Language:** Java
- **IDE:** VS Code / IntelliJ IDEA
- **JDK:** Java Development Kit
- **Storage:** ArrayList (No Database Used)

OOP Concepts Used

- **Class and Object** - Person, Student, StudentManagementSystem
- **Encapsulation** - Private data fields with Getters / Setters
- **Inheritance** - Student extends Person
- **Abstraction** - Abstract class Person with abstract method displayDetails()
- **Polymorphism** - Method Overriding of displayDetails()

Project Structure

http://StudentManagementSystem.java
  ├── Person (Abstract Class)
  │     ├── name
  │     └── displayDetails() - abstract
  ├── Student extends Person
  │     ├── registrationNumber, department
  │     ├── computerNetwork, coal, expositoryLanguage
  │     ├── calculateTotal()
  │     ├── calculatePercentage()
  │     ├── calculateGrade()
  │     └── displayDetails()
  └── StudentManagementSystem (Main Class)
        ├── addStudent()
        ├── viewStudents()
        ├── searchStudent()
        ├── updateStudent()
        └── deleteStudent()

How To Run

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/Student-Management-System.git
2. Open the project in VS Code or IntelliJ IDEA.

3. Make sure JDK is installed.

4. Compile and Run:
   javac StudentManagementSystem.java
   java StudentManagementSystem
5. Use the Menu:

    STUDENT MANAGEMENT SYSTEM
    DEPARTMENT: IT

   1. Add Student
   2. View All Students
   3. Search Student
   4. Update Student
   5. Delete Student
   6. Exit

   Enter Your Choice:
Testing

All options were tested:
- Add, Search, Update, Delete - Working Correctly
- View All Students - Shows all records with Total / Percentage / Grade
- Search with wrong Reg No. (e.g. INFT-99) - Shows "Student Not Found!"
- Update - Shows "Student Updated Successfully!"
- Delete - Shows "Student Deleted Successfully!"

Future Work

- Add Database (MySQL)
- Add File Handling to save data permanently
- Add Login System
- Add GUI (Graphical User Interface)

Conclusion

This project makes student record management easy, fast, and error-free. It helped us understand Java concepts like classes, objects, methods, ArrayList, loops, conditions, and OOP.

---
