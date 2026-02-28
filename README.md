# Student CRUD REST API

## Description
This is a Spring Boot REST API project that performs CRUD operations on a Student database using MySQL.

## Technologies Used
- Java 17
- Spring Boot
- Spring Data JPA
- MySQL
- Gradle
- Postman

## Database Setup
1. Install MySQL
2. Create database:

CREATE DATABASE student_management;

3. Configure application.properties:

spring.datasource.url=jdbc:mysql://localhost:3306/student_management
spring.datasource.username=root
spring.datasource.password=your_password

## How to Run
1. Open project in IntelliJ
2. Make sure MySQL is running
3. Run DemoApplication
4. Server runs at:
   http://localhost:8080

## API Endpoints

### Create Student
POST /students

### Get All Students
GET /students

### Get Student By ID
GET /students/{id}

### Update Student
PUT /students/{id}

### Delete Student
DELETE /students/{id}

## Sample Request (POST)

{
"name": "John Doe",
"email": "john@example.com",
"course": "Computer Science"
}

## Sample Response

{
"id": 1,
"name": "John Doe",
"email": "john@example.com",
"course": "Computer Science",
"createdAt": "2026-03-01T01:27:43"
}