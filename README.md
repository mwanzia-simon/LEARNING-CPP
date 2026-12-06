# C++ Learning Journey 

Welcome to my C++ learning repository

![banner_image](./docs/learning-cpp.jpg)

I'm using this repository to document my journey as I learn **C++**, mainly focusing on programming fundamentals and **Object-Oriented Programming (OOP)**.

The goal is to learn by writing code, experimenting with concepts, building small programs, and documenting my progress along the way.

## Table of Contents

- [C++ Learning Journey](#c-learning-journey)
- [Getting Started](#getting-started)
- [What I'm Learning](#what-im-learning)
- [Repository Contents](#repository-contents)
  - [Basics](#basics)
  - [File Handling](#file-handling)
  - [Group Work](#group-work)
  - [Notes](#notes)
  - [Object-Oriented Programming](#object-oriented-programming)
  - [Projects](#projects)
  - [Documentation and Images](#documentation-and-images)
- [Project Highlights](#project-highlights)
- [Repository Notes](#repository-notes)
- [Tools](#tools)
- [Progress](#progress)
- [Goal](#goal)

## Getting Started

### Requirements

- A C++ compiler. The examples use `g++`, as listed in the tools below.
- This repository does not currently specify a required compiler version or C++ language standard.

### Compile and Run

The examples are standalone programs. From the repository root, compile one source file at a time:

```powershell
g++ "Basics/HelloWorld/helloworld.cpp" -o "$env:TEMP\cpp-learning-helloworld.exe"
& "$env:TEMP\cpp-learning-helloworld.exe"
```

Replace the source path and executable name to build another example. The command above places the executable in your Windows temporary folder rather than adding a new build file to the repository.

##  What I'm Learning

### C++ Fundamentals

* Variables and data types
* Input and output
* Operators
* Conditional statements
* Loops
* Functions
* Arrays
* Strings
* Pointers
* References
* Structures

### Object-Oriented Programming

* Classes and objects
* Constructors and destructors
* Encapsulation
* Inheritance
* Polymorphism
* Abstraction
* Access modifiers
* Composition

### Later Topics

* Standard Template Library (STL)
* Vectors
* Maps
* Sets
* Algorithms
* Exception handling
* File handling
* Templates
* Memory management
* Data structures and algorithms

## Repository Contents

```text
Basics/
├── Conditionals/
│   ├── student_grades.cpp
│   └── voting_age.cpp
├── Functions/
│   └── calculate_average.cpp
├── HelloWorld/
│   └── helloworld.cpp
├── Loops/
│   ├── do_while.cpp
│   ├── for_loop.cpp
│   └── while_loop.cpp
└── Variables/
    └── variables.cpp

File Handling/
├── 01-writing-to-file.cpp
├── 02-reading -from-file.cpp
├── 03-appending-ro-file.cpp
├── 04-file-modes.cpp
├── 05-file-existence.cpp
├── 06-student-records.cpp
└── README.md

Group Work/
├── group_work.cpp
└── group_work.md

Notes/
├── Lesson 1_17th sept.docx
├── SIC_2201_Lesson_2_Classes_Objects_Encapsulation.docx
├── SIC_2201_Lesson_3_Constructors_Destructors_Friend_Functions.docx
├── SIC_2201_Lesson_4_Inheritance_Composition.docx
├── SIC_2201_Lesson_5_Polymorphism_Virtual_Functions_Binding.docx
├── SIC_2201_Lesson_6_Function_and_Operator_Overloading.docx
└── SIC_2201_Lesson_7_File_Handling_in_CPP.docx

OOP/
├── Assignment/
│   ├── Question_01.cpp
│   ├── Question_02.cpp
│   ├── Question_03.cpp
│   ├── assignment.txt
│   ├── Lesson_03/Employee_Class.cpp
│   └── Screenshots/ (Questions 01-03)
├── Classes/ (bank, book, library, and student examples)
├── Constructors/ (lesson, normal, and parameterized examples)
├── Destructors/Student_Destructor.cpp
├── Encapsulation/ (bank_account.cpp, student.cpp)
├── Exercises/Lesson_03.cpp
├── Friend Functions/Student_Friend_Function.cpp
├── Inheritance/ (example_01.cpp, example_02.cpp, person_student.cpp)
├── OOP Examples/ (example1.cpp-example4.cpp)
└── Polymorphism/animal.cpp

PROJECTS/
├── ATM_Simulator/
│   ├── atm_simulator.cpp
│   └── atm_simulator_challenge.md
├── Even_Or_Odd/even_or_odd.cpp
└── Students_Management_System/
    ├── student_management_system.cpp
    └── student_management_challenge.md

docs/
├── file_handling_banner.jpg
└── learning-cpp.jpg

README.md
```

The `output/` subfolders contain compiled executables and are omitted from this source-focused overview.

### Basics

- [Conditionals](<Basics/Conditionals/>): [student_grades.cpp](<Basics/Conditionals/student_grades.cpp>), [voting_age.cpp](<Basics/Conditionals/voting_age.cpp>)
- [Functions](<Basics/Functions/>): [calculate_average.cpp](<Basics/Functions/calculate_average.cpp>)
- [HelloWorld](<Basics/HelloWorld/>): [helloworld.cpp](<Basics/HelloWorld/helloworld.cpp>)
- [Loops](<Basics/Loops/>): [do_while.cpp](<Basics/Loops/do_while.cpp>), [for_loop.cpp](<Basics/Loops/for_loop.cpp>), [while_loop.cpp](<Basics/Loops/while_loop.cpp>)
- [Variables](<Basics/Variables/>): [variables.cpp](<Basics/Variables/variables.cpp>)

### File Handling

- [File Handling folder](<File Handling/>): [01-writing-to-file.cpp](<File Handling/01-writing-to-file.cpp>), [02-reading -from-file.cpp](<File Handling/02-reading -from-file.cpp>), [03-appending-ro-file.cpp](<File Handling/03-appending-ro-file.cpp>), [04-file-modes.cpp](<File Handling/04-file-modes.cpp>), [05-file-existence.cpp](<File Handling/05-file-existence.cpp>), [06-student-records.cpp](<File Handling/06-student-records.cpp>), [README.md](<File Handling/README.md>)

### Group Work

- [Group Work folder](<Group Work/>): [group_work.cpp](<Group Work/group_work.cpp>), [group_work.md](<Group Work/group_work.md>)

### Notes

- [Notes folder](<Notes/>): [Lesson 1_17th sept.docx](<Notes/Lesson 1_17th sept.docx>), [lesson 2: Classes, Objects, and Encapsulation](<Notes/SIC_2201_Lesson_2_Classes_Objects_Encapsulation.docx>), [lesson 3: Constructors, Destructors, and Friend Functions](<Notes/SIC_2201_Lesson_3_Constructors_Destructors_Friend_Functions.docx>), [lesson 4: Inheritance and Composition](<Notes/SIC_2201_Lesson_4_Inheritance_Composition.docx>), [lesson 5: Polymorphism and Virtual Functions](<Notes/SIC_2201_Lesson_5_Polymorphism_Virtual_Functions_Binding.docx>), [lesson 6: Function and Operator Overloading](<Notes/SIC_2201_Lesson_6_Function_and_Operator_Overloading.docx>), [lesson 7: File Handling](<Notes/SIC_2201_Lesson_7_File_Handling_in_CPP.docx>)

### Object-Oriented Programming

- [Assignment](<OOP/Assignment/>): [Question_01.cpp](<OOP/Assignment/Question_01.cpp>), [Question_02.cpp](<OOP/Assignment/Question_02.cpp>), [Question_03.cpp](<OOP/Assignment/Question_03.cpp>), [assignment.txt](<OOP/Assignment/assignment.txt>), [Employee_Class.cpp](<OOP/Assignment/Lesson_03/Employee_Class.cpp>), and [screenshots](<OOP/Assignment/Screenshots/>)
- [Classes](<OOP/Classes/>): [banks_class.cpp](<OOP/Classes/banks_class.cpp>), [book_class.cpp](<OOP/Classes/book_class.cpp>), [book_static_member.cpp](<OOP/Classes/book_static_member.cpp>), [library_book_class.cpp](<OOP/Classes/library_book_class.cpp>), [Simon_Makau.cpp](<OOP/Classes/Simon_Makau.cpp>), [students_class.cpp](<OOP/Classes/students_class.cpp>)
- [Constructors](<OOP/Constructors/>): [Lesson_Example.cpp](<OOP/Constructors/Lesson_Example.cpp>), [Normal_Constructor.cpp](<OOP/Constructors/Normal_Constructor.cpp>), [Parameterized_Constructor.cpp](<OOP/Constructors/Parameterized_Constructor.cpp>)
- [Destructors](<OOP/Destructors/>): [Student_Destructor.cpp](<OOP/Destructors/Student_Destructor.cpp>)
- [Encapsulation](<OOP/Encapsulation/>): [bank_account.cpp](<OOP/Encapsulation/bank_account.cpp>), [student.cpp](<OOP/Encapsulation/student.cpp>)
- [Exercises](<OOP/Exercises/>): [Lesson_03.cpp](<OOP/Exercises/Lesson_03.cpp>)
- [Friend Functions](<OOP/Friend Functions/>): [Student_Friend_Function.cpp](<OOP/Friend Functions/Student_Friend_Function.cpp>)
- [Inheritance](<OOP/Inheritance/>): [example_01.cpp](<OOP/Inheritance/example_01.cpp>), [example_02.cpp](<OOP/Inheritance/example_02.cpp>), [person_student.cpp](<OOP/Inheritance/person_student.cpp>)
- [OOP Examples](<OOP/OOP Examples/>): [example1.cpp](<OOP/OOP Examples/example1.cpp>), [example2.cpp](<OOP/OOP Examples/example2.cpp>), [example3.cpp](<OOP/OOP Examples/example3.cpp>), [example4.cpp](<OOP/OOP Examples/example4.cpp>)
- [Polymorphism](<OOP/Polymorphism/>): [animal.cpp](<OOP/Polymorphism/animal.cpp>)

### Projects

- [ATM Simulator](<PROJECTS/ATM_Simulator/>): [atm_simulator.cpp](<PROJECTS/ATM_Simulator/atm_simulator.cpp>), [challenge](<PROJECTS/ATM_Simulator/atm_simulator_challenge.md>)
- [Even or Odd](<PROJECTS/Even_Or_Odd/>): [even_or_odd.cpp](<PROJECTS/Even_Or_Odd/even_or_odd.cpp>)
- [Students Management System](<PROJECTS/Students_Management_System/>): [student_management_system.cpp](<PROJECTS/Students_Management_System/student_management_system.cpp>), [challenge](<PROJECTS/Students_Management_System/student_management_challenge.md>)

### Documentation and Images

- [docs folder](<docs/>): [learning-cpp.jpg](<docs/learning-cpp.jpg>), [file_handling_banner.jpg](<docs/file_handling_banner.jpg>)

## Project Highlights

- **ATM Simulator:** A menu-driven program to check a balance, deposit money, and withdraw money. See the [source](<PROJECTS/ATM_Simulator/atm_simulator.cpp>) and [challenge](<PROJECTS/ATM_Simulator/atm_simulator_challenge.md>).
- **Students Management System:** Register one student, view their details, and calculate a grade. See the [source](<PROJECTS/Students_Management_System/student_management_system.cpp>) and [challenge](<PROJECTS/Students_Management_System/student_management_challenge.md>).
- **Even or Odd:** A small program for practicing conditionals; see [even_or_odd.cpp](<PROJECTS/Even_Or_Odd/even_or_odd.cpp>).
- **File handling:** A sequence of examples for writing, reading, appending, file modes, checking file existence, and working with student records. See the [File Handling README](<File Handling/README.md>).

## Repository Notes

- Each example is a standalone `.cpp` file; compile one at a time rather than trying to build the entire repository as one program.
- The `output/` folders contain compiled executables. The source of each example is its `.cpp` file; rebuild it after making source changes.
- The `Notes/` folder contains lesson notes in DOCX format, while the project challenge files describe requirements and optional extensions.

##  Tools

* **Language:** C++
* **Compiler:** g++
* **Editor:** Visual Studio Code
* **Version Control:** Git & GitHub

##  Progress

This repository is a work in progress.

I'm documenting the journey from the basics of C++ to more advanced concepts and eventually building projects with what I learn.

Use this checklist to track your understanding, not just whether an example file exists in the repository.

* [ ] C++ fundamentals
* [ ] Functions
* [ ] Arrays and strings
* [ ] Pointers and references
* [ ] Classes and objects
* [ ] Constructors and destructors
* [ ] Encapsulation
* [ ] Friend functions
* [ ] Inheritance
* [ ] Polymorphism
* [ ] Abstraction
* [ ] File handling
* [ ] STL
* [ ] Data structures
* [ ] C++ projects

##  Goal

The main goal isn't just to learn the syntax of C++.

I want to understand how C++ works, strengthen my understanding of **Object-Oriented Programming**, improve my problem-solving skills, and eventually use C++ to build meaningful projects.

> **Learning in public, one commit at a time.**
