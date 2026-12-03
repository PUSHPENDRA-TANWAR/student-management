# Student Management System

**Author:** Pushpendra Singh Tanwar
**Email:** pushpendratanwar87@gmail.com
**GitHub:** [PUSHPENDRA-TANWAR](https://github.com/PUSHPENDRA-TANWAR)

A RESTful API built with Spring Boot for managing students and their enrolled courses. It supports full CRUD operations, pagination, sorting, search, input validation, and HTTP Basic authentication.

---

## Tech Stack

| Layer        | Technology                        |
|--------------|-----------------------------------|
| Framework    | Spring Boot 4.1.1                 |
| Language     | Java 21                           |
| Database     | MySQL                             |
| ORM          | Spring Data JPA / Hibernate       |
| Security     | Spring Security (HTTP Basic Auth) |
| Validation   | Jakarta Bean Validation           |
| Build Tool   | Maven                             |

---

## Project Structure

```
src/main/java/com/example/ucs067/student_management/
├── StudentManagementApplication.java   # Entry point
├── Student.java                        # Student entity
├── Course.java                         # Course entity
├── config/
│   └── SecurityConfig.java             # Security rules
├── controller/
│   └── HelloController.java            # REST endpoints
├── repository/
│   ├── StudentRepository.java          # Student data access
│   └── CourseRepository.java           # Course data access
└── exception/
    └── GlobalExceptionHandler.java     # Validation error handling
```

---

## Prerequisites

- Java 21+
- Maven 3.8+
- MySQL running on `localhost:3306`

---

## Setup

**1. Create the database**

```sql
CREATE DATABASE studentdb;
```

**2. Configure credentials**

Edit `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
spring.datasource.username=root
spring.datasource.password=your_password

spring.security.user.name=admin
spring.security.user.password=admin123
```

**3. Run the application**

```bash
./mvnw spring-boot:run
```

The server starts on **http://localhost:8081**.

---

## Authentication

All endpoints except `GET /hello` require HTTP Basic Auth.

```
Username: admin
Password: admin123
```

Pass credentials with every protected request, e.g.:

```bash
curl -u admin:admin123 http://localhost:8081/students
```

---

## API Endpoints

### Students

| Method | Endpoint                            | Auth | Description                        |
|--------|-------------------------------------|------|------------------------------------|
| GET    | `/students`                         | ✅   | List all students                  |
| GET    | `/students/{id}`                    | ✅   | Get a student by ID                |
| POST   | `/students`                         | ✅   | Create a new student               |
| PUT    | `/students/{id}`                    | ✅   | Update a student                   |
| DELETE | `/students/{id}`                    | ✅   | Delete a student                   |
| GET    | `/students/page`                    | ✅   | Paginated list of students         |
| GET    | `/students/sort/name`               | ✅   | Students sorted by name            |
| GET    | `/students/search/name/{name}`      | ✅   | Find students by exact name        |
| GET    | `/students/search/name/contains/{keyword}` | ✅ | Find students by name keyword |
| GET    | `/students/search/email/{email}`    | ✅   | Find students by email             |

### Courses

| Method | Endpoint                            | Auth | Description                        |
|--------|-------------------------------------|------|------------------------------------|
| GET    | `/courses`                          | ✅   | List all courses                   |
| POST   | `/students/{studentId}/courses`     | ✅   | Add a course to a student          |

### Other

| Method | Endpoint  | Auth | Description            |
|--------|-----------|------|------------------------|
| GET    | `/hello`  | ❌   | Health check / welcome |

---

## Request & Response Examples

**Create a student**

```bash
curl -u admin:admin123 -X POST http://localhost:8081/students \
  -H "Content-Type: application/json" \
  -d '{"name": "Rahul", "email": "rahul@example.com"}'
```

Response `200 OK`:
```json
{
  "id": 1,
  "name": "Rahul",
  "email": "rahul@example.com",
  "courses": []
}
```

**Add a course to a student**

```bash
curl -u admin:admin123 -X POST http://localhost:8081/students/1/courses \
  -H "Content-Type: application/json" \
  -d '{"courseName": "Data Structures", "credits": 4}'
```

**Paginated list**

```bash
curl -u admin:admin123 "http://localhost:8081/students/page?page=0&size=5&sort=name,asc"
```

---

## Validation

The `Student` entity enforces these rules on `POST` and `PUT`:

| Field   | Rule                        |
|---------|-----------------------------|
| `name`  | Must not be blank           |
| `email` | Must not be blank, valid email format |

A validation failure returns `400 Bad Request` with a field-level error map:

```json
{
  "name": "Student name is required",
  "email": "Please provide a valid email address"
}
```

---

## Data Model

```
Student (1) ──── (N) Course
```

- A `Student` has an `id`, `name`, `email`, and a list of `Course` objects.
- A `Course` has an `id`, `courseName`, `credits`, and a reference back to its `Student`.
- Deleting a student cascades to and removes all their courses.
