# Enterprise Java Student Record Management

A Spring Boot REST API for managing student records and their enrolled courses using MySQL and Spring Data JPA.

## Overview

This application provides backend endpoints to store, search, update, and organize student and course data. It includes:

- **Student Management:** Create, view, update, and delete student records (`name` and `email`).
- **Course Enrollment:** Assign courses (`courseName`, `credits`) to specific students using a one-to-many relationship (`Student` -> `Course`) and list all courses.
- **Search, Sorting & Pagination:** Find students by exact name, name keyword, or email; sort students alphabetically; and retrieve paginated lists.
- **Validation & Error Handling:** Validates student fields (`name`, `email`) on incoming requests and returns structured `400 Bad Request` JSON messages for invalid data.
- **Basic Security:** Protects API endpoints with HTTP Basic authentication via Spring Security while keeping `/hello` publicly accessible.

## Tech Stack

- **Java 21** & **Spring Boot 4.1.1**
- **Spring Web MVC** (REST controllers)
- **Spring Data JPA / Hibernate** (database mapping & queries)
- **MySQL** (`studentdb`)
- **Spring Validation** & **Spring Security**
- **Maven**

## Main Endpoints

Base URL: `http://localhost:8081`

- `GET /hello` — Public test/health endpoint
- `GET /students` — Get all students
- `GET /students/{id}` — Get a student by ID
- `POST /students` — Add a new student
- `PUT /students/{id}` — Update a student
- `DELETE /students/{id}` — Delete a student
- `GET /students/search/name/{name}` — Search by exact name
- `GET /students/search/name/contains/{keyword}` — Search by name keyword
- `GET /students/search/email/{email}` — Search by email
- `GET /students/page` — Get paginated students (`?page=0&size=5`)
- `GET /students/sort/name` — Get students sorted by name
- `GET /courses` — Get all courses
- `POST /students/{studentId}/courses` — Add a course to a student

## How to Run

1. Make sure MySQL is running on `localhost:3306` and create the database:
   ```sql
   CREATE DATABASE studentdb;
   ```
2. Create `src/main/resources/application-local.properties` with your local credentials:
   ```properties
   spring.datasource.password=your_mysql_password
   spring.security.user.password=your_admin_password
   ```
3. Run the application:
   ```bash
   ./mvnw spring-boot:run
   ```
   *(On Windows PowerShell, use `.\mvnw spring-boot:run`.)*
