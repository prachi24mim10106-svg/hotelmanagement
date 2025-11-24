Hotel Management System (HMS) - OOP Project

Project Overview

The Hotel Management System (HMS) is a console-based application developed in Java, demonstrating strong Object-Oriented Programming (OOP) principles. It is designed to manage essential hotel operations, including room booking, customer check-in/check-out, and service billing. The primary focus of this project is to model real-world entities (like Room, Guest, Booking, and Service) using Java classes and manage their interactions effectively.

Features

This system implements the following core functional modules:

Room Management:

Maintain a catalog of rooms with different types (e.g., Single, Double, Suite).

Display room status (Available, Occupied, Under Maintenance).

Search and filter rooms by type or availability.

Guest/Booking Management (CRUD):

Register new guests and store their details.

Book a room for a registered guest.

Check-In a guest to an assigned room.

Check-Out a guest, calculating the final bill.

Billing and Services:

Add miscellaneous services to a guest's account (e.g., Laundry, Food, Spa).

Generate a detailed final invoice upon check-out, summarizing room charges, service charges, and applicable taxes.

Technologies & Tools Used

Programming Language: Java (JDK 17+)

OOP Concepts: Encapsulation, Inheritance (e.g., specialized room types), Polymorphism, and Abstraction.

Data Storage: File I/O (using serialization or basic text files) for persistent data storage (e.g., storing room and guest data between sessions).

IDE: IntelliJ IDEA or Eclipse

Build Tool: Standard Java Classpath

Object-Oriented Design Highlight

The project structure heavily relies on clear class modeling:

Room (Base Class)

SingleRoom, DoubleRoom (Inherits from Room)

Guest

Booking

HotelManager (Handles all application logic and interactions between objects)

Steps to Install & Run the Project

Prerequisites

Ensure Java Development Kit (JDK 17 or higher) is installed on your system.

Installation

Clone the Repository:

git clone [https://github.com/your-username/Hotel-Management-OOP-Project.git](https://github.com/your-username/Hotel-Management-OOP-Project.git)
cd Hotel-Management-OOP-Project


Open in IDE:

Import the project into your preferred Java IDE (IntelliJ, Eclipse, VS Code).

Configure Classpath:

Ensure all source files are correctly included in the project's build path. No external dependencies are required.

Run the Application:

Locate the main class, typically named Main.java or HotelApp.java.

Run the file directly from your IDE to start the console application.

Instructions for Testing

Follow these steps to ensure the core functionalities are working correctly:

Test Room Availability:

Run the app and select the option to "View All Rooms".

Verify that all initial rooms are marked as Available.

Test Booking and Check-In:

Select the option to "Book a Room".

Enter new guest details and select an available room type (e.g., Double).

Verify the room status immediately changes to Occupied.

Test Service Addition:

Select the option to "Add Service to Guest" or "Update Booking".

Add a service (e.g., Laundry - $10).

Confirm the service charge is successfully recorded against the guest's booking object.

Test Check-Out and Billing:

Select the option to "Check-Out Guest".

The system should print a comprehensive invoice showing:

Total Room Charges (calculated based on number of nights).

Total Service Charges (e.g., $10 for Laundry).

Final Total Amount.

Verify the room status changes back to Available.

