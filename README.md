Car Parking Management System

A simple desktop parking-management application built with Java Swing and MySQL. It provides a small graphical interface for recording parked cars and managing their details.

Features

Login screen for authorised users

Check in a car with owner name, registration number, and password

Check out a car after validating its registration number and password

View all currently parked cars in a table

Search for a car by registration number

Update a car's registration number and password

MySQL-backed storage through JDBC

Tech Stack

Java (JDK 8 or later)

Java Swing

MySQL

MySQL Connector/J (JDBC driver)

Project Files

File

Purpose

parkingsystem.java

Application entry point

LoginScreen.java

Login window

MainMenu.java

Main action menu

CarManagement.java

Parking, checkout, search, list, and update logic

DatabaseManager.java

JDBC connection configuration

carparking_system.sql

Database and table setup script

Prerequisites

Before running the application, install:

JDK 8 or newer

MySQL Server

MySQL Connector/J and add its JAR file to the project's classpath

Database Setup

Start MySQL.

Run the included SQL script:

mysql -u root -p < carparking_system.sql

Alternatively, open carparking_system.sql in MySQL Workbench and run it.

Update the connection values in DatabaseManager.java if your MySQL setup differs:

private static final String DB_URL = "jdbc:mysql://localhost:3306/carparking_system";
private static final String USER = "root";
private static final String PASS = "root";

Run the Application

The Java files declare the project package. Place them in a matching project directory (for example, src/project/) before compiling.

src/
└── project/
    ├── parkingsystem.java
    ├── LoginScreen.java
    ├── MainMenu.java
    ├── CarManagement.java
    └── DatabaseManager.java

Compile and run from the directory containing src (replace mysql-connector-j.jar with the path to your JDBC driver):

javac -cp "mysql-connector-j.jar" -d out src/project/*.java
java -cp "out:mysql-connector-j.jar" project.parkingsystem

On Windows, use a semicolon (;) instead of a colon (:) between classpath entries.

Demo Login Credentials

Username

Password

manager

manager123

Tariq

Tariq123

These credentials are currently hard-coded for demonstration purposes.

Notes

This project stores car passwords as plain text and includes database credentials in source code. For production use, move secrets to environment-based configuration and store passwords securely using a strong hash.

The cars table enforces unique car registration numbers.

License

No license has been specified. Add a license file before distributing or reusing this project.
