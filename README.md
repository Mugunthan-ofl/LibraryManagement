Library Management System (Console-Based):

    This project is a console-based Java application that demonstrates the core principles of Object-Oriented Programming (OOP), including classes, objects, encapsulation, inheritance (future scope), and polymorphism.

    It represents Phase 1 of a Library Management System, where all operations are handled in memory using ArrayList. The application provides essential library functionalities through a menu-driven console interface.

Features:

    Add new books with details such as title, author, and ISBN

    Display all books currently available in the library

    Search for books by title or ISBN

    Issue and return books, updating their availability status

    Interactive menu-driven console interface

Technologies Used:

    Java (Core Java)

    Collections Framework (ArrayList)

    Object-Oriented Programming Concepts

    Encapsulation

    Composition

    Polymorphism (via toString())

Project Structure:
    LibraryApp.java      # Main file containing all classes
    ├── Book            # Represents a book (Encapsulation)
    ├── Library         # Manages the collection of books
    └── LibraryApp      # Main class for user interaction (console menu)

How to Run:

    Save the File
    Save the source code as LibraryApp.java (the filename must match the public class LibraryApp).

    Compile the Program
    Open the terminal or command prompt in the project folder and run:

    javac LibraryApp.java


    Execute the Program

    java LibraryApp

Example Console Menu:
    === Library Management System ===
    1. Add Book
    2. Display Books
    3. Search Book by Title
    4. Search Book by ISBN
    5. Issue Book
    6. Return Book
    7. Exit
    Enter your choice:

Sample Usage:

    Add Book

    Enter title: Java Basics
    Enter author: John Doe
    Enter ISBN: 12345
    Book added successfully!


    Display Books

    Title: Java Basics, Author: John Doe, ISBN: 12345, Available: Yes


    Issue Book

    Enter ISBN of book to issue: 12345
    Book issued successfully.

Concepts Demonstrated:

    Encapsulation → Private fields in Book with getters and setters

    Constructor → Used to initialize book details

    Composition (HAS-A Relationship) → Library contains an ArrayList<Book>

    Polymorphism → Overridden toString() method in Book

    Abstraction → User interaction handled through a simple menu-driven interface

Future Enhancements (Phase 2 & 3):

    Implementation of file handling or database storage for data persistence

    Addition of member management functionality

    Maintenance of transaction records for issue and return operations

    Development of a Graphical User Interface (GUI) using Swing/JavaFX for enhanced usability