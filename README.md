# University Management System
##  Project Overview

The **University Management System** is a Python console-based application designed to manage basic university operations.

The system provides separate access for **Students** and **Professors** and supports course registration, grading, attendance tracking, GPA calculation, and persistent data storage.

## Features

### Student

* Student login
* View available courses
* Register for courses
* Unregister from courses
* View registered courses
* View grades
* Calculate and view GPA
* View attendance percentage

### Professor

* Professor login
* View assigned courses
* Enter student grades
* Record student attendance
* View course grades

### Registration

* Checks course prerequisites
* Checks course capacity
* Prevents duplicate registration
* Supports course unregistration

### Grading

* Validates grades: A, B, C, D, F
* Verifies that the professor teaches the course
* Calculates GPA based on credit hours

### Attendance

* Records attendance status
* Stores the attendance date
* Calculates attendance percentage for each course

### Data Storage

The system uses plain text files to store data permanently:

* `students.txt`
* `professors.txt`
* `courses.txt`

Data is loaded when the program starts and saved after changes.

##  Technologies Used

* Python
* Object-Oriented Programming (OOP)
* Inheritance
* Classes and Objects
* Dictionaries and Lists
* File Handling
* Exception-free input validation
* Standard Python Library

### Python Libraries

The project only uses Python's standard library:

* `math` — used for GPA calculation
* `datetime` — used to record attendance dates
* `os` — used to check whether data files exist

No external packages are required.

##  Project Structure

```text
University-Management-System/
│
├── main.py
├── models.py
├── sample_data.py
├── registration.py
├── grading.py
├── attendance.py
├── data_manager.py
│
├── students.txt
├── professors.txt
└── courses.txt
```
The system will display the main menu:

```text
===== University Management System =====
1. Student Login
2. Professor Login
3. Exit
```

## Example Workflow

A typical system workflow is:

```text
Student Login
      ↓
View Available Courses
      ↓
Register Course
      ↓
Professor Login
      ↓
Enter Grade
      ↓
Record Attendance
      ↓
Student Login
      ↓
View Grades & GPA
      ↓
View Attendance
```

##  Project Objective

The main objective of this project is to apply Python programming concepts in a practical system while demonstrating:

* Object-Oriented Programming
* Inheritance
* Modular programming
* File handling
* Data management
* Business rules and validation
* Interaction between multiple modules
