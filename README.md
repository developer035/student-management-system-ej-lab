# Student Management System (Enterprise Java Lab)

[![Java](https://img.shields.io/badge/Java-21%20LTS-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.1.1-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Spring Security](https://img.shields.io/badge/Spring_Security-Configured-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)](https://spring.io/projects/spring-security)
[![Hibernate / JPA](https://img.shields.io/badge/Hibernate_ORM-JPA%203.1-59666C?style=for-the-badge&logo=hibernate&logoColor=white)](https://hibernate.org/orm/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0+-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Apache Maven](https://img.shields.io/badge/Apache_Maven-3.9+-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)](https://maven.apache.org/)

---

## Table of Contents
1. [Project Overview & Problem Statement](#1-project-overview--problem-statement)
2. [Technology Stack & Dependencies](#2-technology-stack--dependencies)
3. [System Architecture & Java N-Tier Architecture](#3-system-architecture--java-n-tier-architecture)
   - [3.1 Enterprise Java N-Tier Architectural Layers](#31-enterprise-java-n-tier-architectural-layers)
   - [3.2 System Architecture Diagram](#32-system-architecture-diagram)
   - [3.3 Low-Level Design (LLD): Domain Entity Model & ER Diagram](#33-low-level-design-lld-domain-entity-model--er-diagram)
   - [3.4 Request-Response Lifecycle Flow](#34-request-response-lifecycle-flow)
4. [File-by-File Breakdown ("What Each File Does")](#4-file-by-file-breakdown-what-each-file-does)
5. [How the Codebase Works & What Connects to What](#5-how-the-codebase-works--what-connects-to-what)
   - [5.1 Inversion of Control & Constructor-Based Injection](#51-inversion-of-control--constructor-based-injection)
   - [5.2 Bidirectional ORM Association & Circular Serialization Handling](#52-bidirectional-orm-association--circular-serialization-handling)
   - [5.3 Cascading Lifecycle & Orphan Removal](#53-cascading-lifecycle--orphan-removal)
   - [5.4 Declarative Security & Filter Interception](#54-declarative-security--filter-interception)
   - [5.5 Jakarta Bean Validation & Centralized Exception Translation](#55-jakarta-bean-validation--centralized-exception-translation)
6. [How to Start & Initialize (Installation & Setup Guide)](#6-how-to-start--initialize-installation--setup-guide)
   - [6.1 Prerequisites](#61-prerequisites)
   - [6.2 Database Initialization](#62-database-initialization)
   - [6.3 Configuration Parameters](#63-configuration-parameters)
   - [6.4 Building & Running the Application](#64-building--running-the-application)
   - [6.5 Running in IDEs (IntelliJ IDEA, Eclipse, VS Code)](#65-running-in-ides)
7. [Complete API Reference & How to Get Output](#7-complete-api-reference--how-to-get-output)
   - [7.1 Authentication Mechanism](#71-authentication-mechanism)
   - [7.2 Master Endpoint Summary](#72-master-endpoint-summary)
   - [7.3 Step-by-Step API Execution & Concrete Outputs](#73-step-by-step-api-execution--concrete-outputs)
8. [Key Concepts & Learning Outcomes Achieved](#8-key-concepts--learning-outcomes-achieved)

---

## 1. Project Overview & Problem Statement

### 1.1 Academic Context
This repository contains the practical examination project developed for the **Enterprise Java (EJ)** laboratory course. The project demonstrates a modern, enterprise-grade RESTful application transitioning from legacy Java EE (Servlets, JSP, JDBC) paradigms to modern Spring Boot micro-architectures with Spring Data JPA, Hibernate ORM, Declarative Security, and Centralized Validation.

### 1.2 Problem Statement
Educational institutions require robust, reliable, and secure software systems to maintain academic records. Traditional spreadsheet-based or monolithic paper-trail approaches suffer from data inconsistency, absence of validation, lack of relational referential integrity, and vulnerability to unauthorized modifications.

The **Student Management System** provides a scalable backend service that enables:
- Seamless registration, retrieval, updating, and deletion of student profiles.
- Enforcing domain-level constraints (e.g., non-blank names, strictly validated institutional email addresses).
- Relational course enrollment tracking with bidirectional data synchronization.
- Advanced querying capabilities including exact-match search, wildcard/substring search, email lookups, pagination, and sorting.
- Role-based security boundary protection ensuring only authenticated administrative users execute state-altering operations.

---

## 2. Technology Stack & Dependencies

The system is built upon modern enterprise Java technologies selected to adhere to industry best practices:

| Technology / Component | Version / Specification | Purpose in the Project |
| :--- | :--- | :--- |
| **Java Platform** | JDK 21 (LTS) | Core programming language leveraging modern Java language features, records, and pattern matching support. |
| **Spring Boot** | 4.1.1 (Spring Framework 7 Baseline) | Production-ready framework providing opinionated auto-configuration, embedded Tomcat server, and rapid scaffolding. |
| **Spring Web MVC** | Starter (`spring-boot-starter-webmvc`) | Implements the Model-View-Controller pattern, REST controller mapping (`@RestController`), request deserialization, and HTTP response handling. |
| **Spring Data JPA** | Starter (`spring-boot-starter-data-jpa`) | Abstracts relational data persistence using the Repository Pattern; simplifies CRUD, pagination, and derived query execution. |
| **Hibernate ORM** | Jakarta Persistence (JPA 3.1 provider) | Object-Relational Mapping engine translating Java entity objects into MySQL relational schemas and executing optimized SQL queries. |
| **MySQL Server & Connector/J** | MySQL 8.0+ / `com.mysql:mysql-connector-j` | High-performance relational database storage engine and JDBC driver. |
| **Spring Security** | Starter (`spring-boot-starter-security`) | Enforces declarative endpoint protection, HTTP Basic authentication, and CSRF token management. |
| **Jakarta Bean Validation** | Starter (`spring-boot-starter-validation`) | Declarative constraint annotations (`@NotBlank`, `@Email`, `@Valid`) validating incoming DTOs/Entities before business execution. |
| **Jackson JSON** | Included via Spring Boot Web Starter | JSON object serialization/deserialization with reference management (`@JsonManagedReference`, `@JsonBackReference`). |
| **Spring Boot DevTools** | Starter (`spring-boot-devtools`) | Developer productivity module offering live class reloading and automatic server restarts during local iterations. |
| **Spring Boot Test / MockMvc** | Starter (`spring-boot-starter-webmvc-test`) | Unit and integration testing harness using JUnit 5, AssertJ, and MockMvc for mock HTTP dispatching. |
| **Apache Maven** | Maven Wrapper 3.9+ (`mvnw` / `mvnw.cmd`) | Deterministic build automation tool handling dependency management, compilation, and packaging. |

---

## 3. System Architecture & Java N-Tier Architecture

### 3.1 Enterprise Java N-Tier Architectural Layers

The application is structured according to the classic **Enterprise Java Multi-Tier (N-Tier)** design pattern, guaranteeing clean separation of concerns, high maintainability, and loose coupling:

```
+-----------------------------------------------------------------------------------+
|                            CLIENT TIER (Postman / cURL / Browser)                |
+-----------------------------------------------------------------------------------+
                                          |
                                    HTTP Requests
                                          v
+-----------------------------------------------------------------------------------+
|                        SECURITY & FILTER TIER (Spring Security)                   |
|  - SecurityFilterChain                                                            |
|  - HttpBasicAuthenticationFilter (admin:admin123)                                 |
|  - Endpoint Authorization Matchers (/hello -> permitAll, others -> authenticated) |
+-----------------------------------------------------------------------------------+
                                          |
                                  Authenticated
                                          v
+-----------------------------------------------------------------------------------+
|                        PRESENTATION TIER (Spring Web MVC)                         |
|  - DispatcherServlet                                                              |
|  - HelloController (@RestController)                                              |
|  - Request Mapping & JSON Serialization / Deserialization                         |
+-----------------------------------------------------------------------------------+
             |                                             |
   Validation Violations                             Valid Request
             v                                             v
+-----------------------------------+     +-----------------------------------------+
|     CROSS-CUTTING CONCERN TIER    |     |          DATA ACCESS / REPOSITORY TIER  |
|  - GlobalExceptionHandler         |     |  - StudentRepository (JpaRepository)    |
|    (@RestControllerAdvice)        |     |  - CourseRepository (JpaRepository)     |
|  - MethodArgumentNotValidException|     |  - Derived Finder Methods, Pageable     |
+-----------------------------------+     +-----------------------------------------+
                                                           |
                                                  ORM Mapping / Entities
                                                           v
                                          +-----------------------------------------+
                                          |         DOMAIN / ENTITY TIER            |
                                          |  - Student Entity (@Table: students)    |
|                                         |  - Course Entity (@Table: course)       |
                                          |  - 1:N Bidirectional Association        |
                                          +-----------------------------------------+
                                                           |
                                                      Hibernate SQL
                                                           v
+-----------------------------------------------------------------------------------+
|                         DATABASE TIER (MySQL 8.0+ RDBMS)                          |
|  - Database: studentdb (port 3306)                                                |
|  - Relational Tables: students, course (Foreign Key: student_id -> students.id)   |
+-----------------------------------------------------------------------------------+
```

---

### 3.2 System Architecture Diagram

```mermaid
flowchart TD
    Client["Client (Browser / Postman / cURL)"] -->|"HTTP Request"| SecFilter["SecurityFilterChain (HTTP Basic Auth)"]
    
    SecFilter -->|"401 Unauthorized"| Client
    SecFilter -->|"Authenticated / Whitelisted"| DispServlet["DispatcherServlet"]
    
    DispServlet -->|"Routing & Bean Validation"| Controller["HelloController (@RestController)"]
    
    Controller -.->|"Validation Failure"| ExHandler["GlobalExceptionHandler (@RestControllerAdvice)"]
    ExHandler -.->|"400 Bad Request (JSON Errors)"| Client
    
    Controller -->|"Data Operations"| StudentRepo["StudentRepository (Spring Data JPA)"]
    Controller -->|"Course Operations"| CourseRepo["CourseRepository (Spring Data JPA)"]
    
    StudentRepo -->|"ORM Entity Mapping"| StudentEntity["Student Entity"]
    CourseRepo -->|"ORM Entity Mapping"| CourseEntity["Course Entity"]
    StudentEntity <-->|"1:N Bidirectional Cascade"| CourseEntity
    
    StudentRepo -->|"Hibernate / JDBC"| MySQL[("MySQL Database (studentdb)")]
    CourseRepo -->|"Hibernate / JDBC"| MySQL
```

---

### 3.3 Low-Level Design (LLD): Domain Entity Model & ER Diagram

The domain layer establishes a **Bidirectional One-to-Many (`@OneToMany`) / Many-to-One (`@ManyToOne`)** relationship between a `Student` and multiple `Course` entities:

```mermaid
classDiagram
    direction LR
    class Student {
        -Integer id
        -String name
        -String email
        -List~Course~ courses
        +getId() Integer
        +setId(Integer id) void
        +getName() String
        +setName(String name) void
        +getEmail() String
        +setEmail(String email) void
        +getCourses() List~Course~
        +setCourses(List~Course~ courses) void
    }

    class Course {
        -int id
        -String courseName
        -int credits
        -Student student
        +getId() int
        +setId(int id) void
        +getCourseName() String
        +setCourseName(String courseName) void
        +getCredits() int
        +setCredits(int credits) void
        +getStudent() Student
        +setStudent(Student student) void
    }

    Student "1" *-- "0..*" Course : has enrolled
```

#### Relational Database Schema (MySQL)

```sql
-- Table: students
CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL
);

-- Table: course
CREATE TABLE course (
    id INT AUTO_INCREMENT PRIMARY KEY,
    course_name VARCHAR(255),
    credits INT NOT NULL,
    student_id INT,
    CONSTRAINT fk_course_student FOREIGN KEY (student_id) REFERENCES students(id) ON DELETE CASCADE
);
```

---

### 3.4 Request-Response Lifecycle Flow

The following sequence traces an authenticated HTTP request creating a new course for an existing student:

```mermaid
sequenceDiagram
    autonumber
    actor User as Client
    participant Sec as SecurityFilterChain
    participant Ctrl as HelloController
    participant SRepo as StudentRepository
    participant CRepo as CourseRepository
    participant DB as MySQL Database

    User->>Sec: POST /students/1/courses (Basic Auth: admin:admin123)
    Sec->>Sec: Validate Credentials
    Sec->>Ctrl: Dispatch to addCourseToStudent(1, Course)
    Ctrl->>SRepo: findById(1)
    SRepo->>DB: SELECT * FROM students WHERE id = 1;
    DB-->>SRepo: Student Record
    SRepo-->>Ctrl: Optional<Student> (Present)
    Ctrl->>Ctrl: course.setStudent(student)
    Ctrl->>CRepo: save(course)
    CRepo->>DB: INSERT INTO course (course_name, credits, student_id) VALUES (?, ?, 1);
    DB-->>CRepo: Inserted with generated ID
    CRepo-->>Ctrl: Saved Course Entity
    Ctrl-->>User: 200 OK (JSON Body)
```

---

## 4. File-by-File Breakdown ("What Each File Does")

Below is an exhaustive, file-by-file audit of every source file, configuration file, and build script in the project:

```
student-management-system/
├── pom.xml                                                            # Maven build descriptor & dependencies
├── mvnw / mvnw.cmd                                                    # Maven wrapper shell & batch scripts
├── .mvn/wrapper/maven-wrapper.properties                              # Maven wrapper runtime configuration
├── src/
│   ├── main/
│   │   ├── resources/
│   │   │   └── application.properties                                 # Central runtime application settings
│   │   └── java/com/example/uit067/studentmanagement/
│   │       ├── StudentManagementApplication.java                      # Spring Boot bootstrap application runner
│   │       ├── Student.java                                           # JPA Entity: Student data model
│   │       ├── Course.java                                            # JPA Entity: Course data model
│   │       ├── config/
│   │       │   └── SecurityConfig.java                                # Spring Security configuration bean
│   │       ├── controller/
│   │       │   └── HelloController.java                               # REST Controller exposing endpoints
│   │       ├── exception/
│   │       │   └── GlobalExceptionHandler.java                        # Controller advice for validation errors
│   │       └── repository/
│   │           ├── StudentRepository.java                             # Data repository for Student entities
│   │           └── CourseRepository.java                              # Data repository for Course entities
│   └── test/
│       └── java/com/example/uit067/studentmanagement/
│           └── StudentManagementApplicationTests.java                 # Integration test suite using MockMvc
```

### Detailed File Responsibilities

1. **`pom.xml` (Maven Project Object Model)**
   - Declares the project metadata (`groupId: com.example.uit067`, `artifactId: student-management`, `version: 0.0.1-SNAPSHOT`).
   - Inherits from parent starter: `spring-boot-starter-parent` version `4.1.1`.
   - Specifies target Java platform: `<java.version>21</java.version>`.
   - Manages core dependencies:
     - `spring-boot-starter-webmvc` (REST web layer)
     - `spring-boot-starter-data-jpa` (Hibernate & Spring Data JPA)
     - `mysql-connector-j` (MySQL JDBC driver)
     - `spring-boot-starter-validation` (Bean validation annotations)
     - `spring-boot-starter-security` (Security & HTTP basic authentication)
     - `spring-boot-devtools` (Hot-reload during development)
     - `spring-boot-starter-webmvc-test` (Testing suite)
   - Configures the `spring-boot-maven-plugin` for packaging executable fat JARs.

2. **`src/main/resources/application.properties` (Application Configuration)**
   - `spring.application.name=student-management`: Identifies the microservice application name.
   - `server.port=8081`: Overrides default port 8080 to avoid local port collisions.
   - `spring.datasource.url=jdbc:mysql://localhost:3306/studentdb`: Configures JDBC connection URL to local MySQL instance.
   - `spring.datasource.username=root` / `spring.datasource.password=4222134daksh`: Credentials for database access.
   - `spring.jpa.hibernate.ddl-auto=update`: Instructs Hibernate to automatically inspect entity definitions and alter/create tables in MySQL on startup without dropping existing data.
   - `spring.jpa.show-sql=true`: Enables Hibernate SQL statement printing to the terminal console for debugging.
   - `spring.security.user.name=admin` / `spring.security.user.password=admin123`: Configures default in-memory administrative credentials for HTTP Basic Authentication.

3. **`StudentManagementApplication.java` (Bootstrap Class)**
   - Annotated with `@SpringBootApplication` (combines `@Configuration`, `@EnableAutoConfiguration`, and `@ComponentScan`).
   - Contains standard Java entry point: `public static void main(String[] args)`.
   - Invokes `SpringApplication.run(StudentManagementApplication.class, args)` to initialize the Spring IoC container, start embedded Apache Tomcat on port 8081, scan for beans, and configure data sources.

4. **`config/SecurityConfig.java` (Security Configuration)**
   - Annotated with `@Configuration` to register security beans in the Spring ApplicationContext.
   - Defines `SecurityFilterChain securityFilterChain(HttpSecurity http)`:
     - `.csrf(csrf -> csrf.disable())`: Disables Cross-Site Request Forgery tokens to allow stateless REST API testing via Postman/cURL.
     - `.authorizeHttpRequests(...)`: Whitelists `GET /hello` via `.permitAll()` while enforcing `.anyRequest().authenticated()` for all other student/course endpoints.
     - `.httpBasic(withDefaults())`: Activates standard HTTP Basic Authentication prompts.

5. **`Student.java` (Student Domain Entity)**
   - Annotated with `@Entity` and `@Table(name = "students")`.
   - Primary Key: `private Integer id` with `@Id` and `@GeneratedValue(strategy = GenerationType.IDENTITY)` for database auto-increment.
   - Validation constraints:
     - `@NotBlank private String name`: Enforces non-null and non-whitespace string values.
     - `@NotBlank @Email private String email`: Ensures well-formed email addresses.
   - Relational mapping:
     - `@OneToMany(mappedBy = "student", cascade = CascadeType.ALL, orphanRemoval = true)`: Defines the one-to-many relationship to `Course`.
     - `@JsonManagedReference`: Jackson annotation on the forward side of the relationship to serialize courses without recursive loops.
   - Full constructors, getters, and setters.

6. **`Course.java` (Course Domain Entity)**
   - Annotated with `@Entity`.
   - Primary Key: `private int id` with `@Id` and `@GeneratedValue(strategy = GenerationType.IDENTITY)`.
   - Fields: `private String courseName`, `private int credits`.
   - Relational mapping:
     - `@ManyToOne private Student student`: Foreign key owner referencing the parent `Student`.
     - `@JsonBackReference`: Jackson annotation on the inverse side to omit parent re-serialization, preventing `StackOverflowError`.
   - Constructors, getters, and setters.

7. **`repository/StudentRepository.java` (Student Data Access Interface)**
   - Extends `JpaRepository<Student, Integer>`.
   - Automatically provides standard CRUD methods (`save`, `findById`, `findAll`, `deleteById`, `count`, etc.).
   - Declares Spring Data derived query methods parsed automatically from method signatures:
     - `List<Student> findByName(String name)`: Exact name match.
     - `List<Student> findByNameContaining(String keyword)`: Wildcard/substring search (`LIKE %keyword%`).
     - `List<Student> findByEmail(String email)`: Email lookup.

8. **`repository/CourseRepository.java` (Course Data Access Interface)**
   - Extends `JpaRepository<Course, Integer>`.
   - Provides CRUD and pagination support for `Course` entities.

9. **`controller/HelloController.java` (REST Web Controller)**
   - Annotated with `@RestController` (combines `@Controller` and `@ResponseBody`).
   - Implements constructor-based dependency injection for `StudentRepository` and `CourseRepository`.
   - Endpoints:
     - Smoke tests: `GET /hello` (public), `GET /student` (dummy student generator).
     - Student CRUD: `GET /students`, `POST /students` (validated with `@Valid`), `GET /students/{id}`, `PUT /students/{id}`, `DELETE /students/{id}`.
     - Course operations: `GET /courses`, `POST /students/{studentId}/courses`.
     - Advanced queries: `GET /students/search/name/{name}`, `GET /students/search/name/contains/{keyword}`, `GET /students/search/email/{email}`.
     - Data organization: `GET /students/page` (using `Pageable`), `GET /students/sort/name` (using `Sort.by("name")`).

10. **`exception/GlobalExceptionHandler.java` (Centralized Exception Advice)**
    - Annotated with `@RestControllerAdvice`.
    - Handles `MethodArgumentNotValidException` generated when incoming request bodies violate Bean Validation rules (`@NotBlank`, `@Email`).
    - Maps validation violations into a clean key-value dictionary (`Map<String, String>`) containing the invalid field name and validation message, returning HTTP `400 Bad Request`.

11. **`StudentManagementApplicationTests.java` (Integration Testing Suite)**
    - Annotated with `@SpringBootTest` and `@AutoConfigureMockMvc`.
    - Autowires `MockMvc` to perform mock HTTP calls against the controller layer.
    - Test cases:
      - `contextLoads()`: Asserts that Spring ApplicationContext loads without initialization failures.
      - `helloEndpointReturnsMessage()`: Asserts `GET /hello` returns HTTP 200 and `"Hello, Spring Boot!"`.
      - `invalidStudentDataReturnsBadRequest()`: Tests negative validation scenarios by dispatching invalid JSON to `POST /students` and expecting HTTP 400 with validation error messages.

12. **`mvnw`, `mvnw.cmd`, and `maven-wrapper.properties`**
    - Maven Wrapper files allowing deterministic builds on machines without a pre-installed Maven binary.

---

## 5. How the Codebase Works & What Connects to What

### 5.1 Inversion of Control & Constructor-Based Injection
The application leverages Spring's **Inversion of Control (IoC)** container. Components are not instantiated using `new` within consumer classes. Instead, `HelloController` declares its dependencies as `final` fields and receives them via its public constructor:

```java
@RestController
public class HelloController {
    private final StudentRepository studentRepository;
    private final CourseRepository courseRepository;

    public HelloController(
            StudentRepository studentRepository,
            CourseRepository courseRepository) {
        this.studentRepository = studentRepository;
        this.courseRepository = courseRepository;
    }
    // ...
}
```
*Why this matters*: Constructor injection guarantees that `HelloController` is immutable, prevents `NullPointerException` due to uninitialized dependencies, and simplifies isolated unit testing.

---

### 5.2 Bidirectional ORM Association & Circular Serialization Handling
In a bidirectional relationship (`Student` $\leftrightarrow$ `Course`), a naive serialization to JSON causes an infinite recursion loop:
`Student` $\rightarrow$ `Course` $\rightarrow$ `Student` $\rightarrow$ `Course` $\rightarrow \dots$ culminating in a fatal `StackOverflowError`.

To solve this, Jackson bidirectional references are utilized:
- **`@JsonManagedReference`** placed on `Student.java` (`courses` collection): Marks the forward part of the reference, serialized normally into a JSON array.
- **`@JsonBackReference`** placed on `Course.java` (`student` reference): Marks the back reference, omitted from JSON serialization to sever the cycle.

---

### 5.3 Cascading Lifecycle & Orphan Removal
In `Student.java`:
```java
@OneToMany(mappedBy = "student", cascade = CascadeType.ALL, orphanRemoval = true)
private List<Course> courses = new ArrayList<>();
```
- **`CascadeType.ALL`**: Any persistence state change (PERSIST, MERGE, REMOVE, REFRESH, DETACH) applied to a `Student` entity is automatically cascaded to all associated `Course` records.
- **`orphanRemoval = true`**: If a `Course` reference is removed from the `courses` list in memory and the student is saved, Hibernate automatically triggers a SQL `DELETE` for that orphaned course in MySQL.

---

### 5.4 Declarative Security & Filter Interception
Every incoming HTTP request traverses the Spring Security filter pipeline before reaching the `DispatcherServlet`:

1. `GET /hello` matches `HttpMethod.GET, "/hello"` $\rightarrow$ Whitelisted via `.permitAll()`.
2. All other endpoints (`/students/**`, `/courses/**`) hit `.anyRequest().authenticated()`.
3. The client must supply an HTTP header:
   ```http
   Authorization: Basic YWRtaW46YWRtaW4xMjM=
   ```
   *(Base64 encoding of `admin:admin123`)*. If credentials are missing or invalid, Spring Security immediately halts execution and returns `401 Unauthorized`.

---

### 5.5 Jakarta Bean Validation & Centralized Exception Translation
When a client sends a payload to `POST /students` or `PUT /students/{id}`:
1. The `@Valid` annotation triggers the Jakarta Validator on the `Student` object.
2. If fields fail `@NotBlank` or `@Email` constraints, Spring throws a `MethodArgumentNotValidException`.
3. Execution jumps directly to `GlobalExceptionHandler.java`:
   ```java
   @RestControllerAdvice
   public class GlobalExceptionHandler {
       @ExceptionHandler(MethodArgumentNotValidException.class)
       public ResponseEntity<Map<String, String>> handleValidationErrors(MethodArgumentNotValidException ex) {
           Map<String, String> errors = new HashMap<>();
           ex.getBindingResult().getFieldErrors().forEach(error ->
                   errors.put(error.getField(), error.getDefaultMessage())
           );
           return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(errors);
       }
   }
   ```
4. The client receives a clean, standardized `400 Bad Request` with an exact field error map rather than a verbose stack trace.

---

## 6. How to Start & Initialize (Installation & Setup Guide)

### 6.1 Prerequisites
Ensure the following developer tools are installed on your host system:
- **Java Development Kit (JDK)**: Version 21 LTS or newer ([Download Eclipse Temurin / OpenJDK](https://adoptium.net/)).
  ```powershell
  java -version
  ```
- **MySQL Database Server**: Version 8.0+ running locally on port `3306` ([Download MySQL Community Server](https://dev.mysql.com/downloads/installer/)).
- **Git**: For version control management.
- **Postman, cURL, or VS Code REST Client**: For API testing.

---

### 6.2 Database Initialization
Log into your local MySQL CLI or MySQL Workbench:

```powershell
mysql -u root -p
```
Enter your MySQL password, then execute the following SQL command to create the application database:

```sql
CREATE DATABASE IF NOT EXISTS studentdb;
USE studentdb;
```

> [!NOTE]
> You do **not** need to create tables manually. Thanks to `spring.jpa.hibernate.ddl-auto=update` in `application.properties`, Hibernate will automatically create the `students` and `course` tables with correct data types and foreign key constraints upon initial application launch.

---

### 6.3 Configuration Parameters
Inspect `src/main/resources/application.properties` and ensure your database credentials match your local MySQL configuration:

```properties
spring.application.name=student-management
server.port=8081

# Update username and password to match your local MySQL server setup
spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
spring.datasource.username=root
spring.datasource.password=4222134daksh

# Hibernate DDL and Logging
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

# Spring Security In-Memory Administrative Credentials
spring.security.user.name=admin
spring.security.user.password=admin123
```

---

### 6.4 Building & Running the Application

Navigate to the project root directory in your terminal:
```powershell
cd "student-management-system"
```

#### Option A: Running via Maven Wrapper (Recommended)
- **Windows (PowerShell / Command Prompt)**:
  ```powershell
  .\mvnw.cmd spring-boot:run
  ```
- **Linux / macOS**:
  ```bash
  chmod +x mvnw
  ./mvnw spring-boot:run
  ```

#### Option B: Building and Running as an Executable Fat JAR
1. Package the application:
   ```powershell
   .\mvnw.cmd clean package -DskipTests
   ```
2. Execute the compiled standalone JAR:
   ```powershell
   java -jar target/student-management-0.0.1-SNAPSHOT.jar
   ```

#### Verifying Successful Startup
When the application successfully initializes, your terminal displays output similar to:
```text
Tomcat started on port 8081 (http) with context path '/'
Started StudentManagementApplication in 2.845 seconds (process running for 3.2)
```

---

### 6.5 Running in IDEs

#### IntelliJ IDEA
1. Open IntelliJ IDEA $\rightarrow$ **File** $\rightarrow$ **Open** $\rightarrow$ Select `student-management-system` folder.
2. Allow IntelliJ to import dependencies from `pom.xml`.
3. Locate `src/main/java/com/example/uit067/studentmanagement/StudentManagementApplication.java`.
4. Right-click the file and click **Run 'StudentManagementApplication'**.

#### Eclipse / Spring Tool Suite (STS)
1. **File** $\rightarrow$ **Import...** $\rightarrow$ **Existing Maven Projects**.
2. Browse to `student-management-system` and click **Finish**.
3. Right-click the project $\rightarrow$ **Run As** $\rightarrow$ **Spring Boot App**.

#### Visual Studio Code
1. Install the **Extension Pack for Java** and **Spring Boot Extension Pack**.
2. Open `student-management-system` folder in VS Code.
3. Open `StudentManagementApplication.java` and click the **Run** button floating above the `main` method.

---

## 7. Complete API Reference & How to Get Output

### 7.1 Authentication Mechanism
- **Public Endpoint**: `GET /hello` requires no credentials.
- **Protected Endpoints**: All endpoints under `/students` and `/courses` require **HTTP Basic Authentication**:
  - **Username**: `admin`
  - **Password**: `admin123`
  - **cURL parameter**: `-u admin:admin123`
  - **HTTP Header**: `Authorization: Basic YWRtaW46YWRtaW4xMjM=`

---

### 7.2 Master Endpoint Summary

| HTTP Method | Endpoint URI | Access Level | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/hello` | Public | Service health check / smoke test endpoint |
| `GET` | `/student` | Protected | Returns a mock hardcoded student object |
| `GET` | `/students` | Protected | Retrieves a complete list of all registered students |
| `POST` | `/students` | Protected | Validates and persists a new student |
| `GET` | `/students/{id}` | Protected | Retrieves a specific student by primary key ID |
| `PUT` | `/students/{id}` | Protected | Updates existing student profile data |
| `DELETE` | `/students/{id}` | Protected | Deletes a student and cascades to their courses |
| `GET` | `/courses` | Protected | Lists all enrolled courses in the system |
| `POST` | `/students/{studentId}/courses` | Protected | Enrolls an existing student into a new course |
| `GET` | `/students/search/name/{name}` | Protected | Searches students by exact name match |
| `GET` | `/students/search/name/contains/{keyword}` | Protected | Searches students by partial name substring |
| `GET` | `/students/search/email/{email}` | Protected | Searches students by exact email address |
| `GET` | `/students/page?page=0&size=5` | Protected | Retrieves a paginated slice of students |
| `GET` | `/students/sort/name` | Protected | Retrieves all students sorted alphabetically by name |

---

### 7.3 Step-by-Step API Execution & Concrete Outputs

#### 1. Public Health Check (`GET /hello`)
- **Request**:
  ```powershell
  curl -X GET http://localhost:8081/hello
  ```
- **HTTP Status**: `200 OK`
- **Response**:
  ```text
  Hello, Spring Boot!
  ```

---

#### 2. Create a New Student (`POST /students`)
- **Request**:
  ```powershell
  curl -u admin:admin123 -X POST http://localhost:8081/students `
    -H "Content-Type: application/json" `
    -d "{\"name\":\"Aarav Sharma\",\"email\":\"aarav.sharma@example.com\"}"
  ```
- **HTTP Status**: `200 OK`
- **Output JSON**:
  ```json
  {
    "id": 1,
    "name": "Aarav Sharma",
    "email": "aarav.sharma@example.com",
    "courses": []
  }
  ```

---

#### 3. Validation Failure Demonstration (`POST /students` with Invalid Payload)
- **Request** (Passing blank name and malformed email):
  ```powershell
  curl -u admin:admin123 -X POST http://localhost:8081/students `
    -H "Content-Type: application/json" `
    -d "{\"name\":\"\",\"email\":\"not-a-valid-email\"}"
  ```
- **HTTP Status**: `400 Bad Request`
- **Output JSON**:
  ```json
  {
    "name": "must not be blank",
    "email": "must be a well-formed email address"
  }
  ```

---

#### 4. Add a Course to Student (`POST /students/{studentId}/courses`)
- **Request**:
  ```powershell
  curl -u admin:admin123 -X POST http://localhost:8081/students/1/courses `
    -H "Content-Type: application/json" `
    -d "{\"courseName\":\"Enterprise Java Lab\",\"credits\":4}"
  ```
- **HTTP Status**: `200 OK`
- **Output JSON**:
  ```json
  {
    "id": 1,
    "courseName": "Enterprise Java Lab",
    "credits": 4
  }
  ```

---

#### 5. Get Student by ID (`GET /students/{id}`)
- **Request**:
  ```powershell
  curl -u admin:admin123 -X GET http://localhost:8081/students/1
  ```
- **HTTP Status**: `200 OK`
- **Output JSON**:
  ```json
  {
    "id": 1,
    "name": "Aarav Sharma",
    "email": "aarav.sharma@example.com",
    "courses": [
      {
        "id": 1,
        "courseName": "Enterprise Java Lab",
        "credits": 4
      }
    ]
  }
  ```

---

#### 6. Retrieve Non-Existent Student (`GET /students/999`)
- **Request**:
  ```powershell
  curl -u admin:admin123 -X GET http://localhost:8081/students/999
  ```
- **HTTP Status**: `404 Not Found`

---

#### 7. Partial Name Search (`GET /students/search/name/contains/{keyword}`)
- **Request**:
  ```powershell
  curl -u admin:admin123 -X GET http://localhost:8081/students/search/name/contains/Aar
  ```
- **HTTP Status**: `200 OK`
- **Output JSON**:
  ```json
  [
    {
      "id": 1,
      "name": "Aarav Sharma",
      "email": "aarav.sharma@example.com",
      "courses": [
        {
          "id": 1,
          "courseName": "Enterprise Java Lab",
          "credits": 4
        }
      ]
    }
  ]
  ```

---

#### 8. Paginated Student Retrieval (`GET /students/page?page=0&size=1`)
- **Request**:
  ```powershell
  curl -u admin:admin123 -X GET "http://localhost:8081/students/page?page=0&size=1"
  ```
- **HTTP Status**: `200 OK`
- **Output JSON**:
  ```json
  {
    "content": [
      {
        "id": 1,
        "name": "Aarav Sharma",
        "email": "aarav.sharma@example.com",
        "courses": []
      }
    ],
    "page": {
      "size": 1,
      "number": 0,
      "totalElements": 1,
      "totalPages": 1
    }
  }
  ```

---

#### 9. Sorted Retrieval by Name (`GET /students/sort/name`)
- **Request**:
  ```powershell
  curl -u admin:admin123 -X GET http://localhost:8081/students/sort/name
  ```
- **HTTP Status**: `200 OK`
- **Output JSON**:
  ```json
  [
    {
      "id": 1,
      "name": "Aarav Sharma",
      "email": "aarav.sharma@example.com",
      "courses": []
    },
    {
      "id": 2,
      "name": "Bhavna Patel",
      "email": "bhavna.patel@example.com",
      "courses": []
    }
  ]
  ```

---

#### 10. Update an Existing Student (`PUT /students/{id}`)
- **Request**:
  ```powershell
  curl -u admin:admin123 -X PUT http://localhost:8081/students/1 `
    -H "Content-Type: application/json" `
    -d "{\"name\":\"Aarav S. Sharma\",\"email\":\"aarav.updated@example.com\"}"
  ```
- **HTTP Status**: `200 OK`
- **Output JSON**:
  ```json
  {
    "id": 1,
    "name": "Aarav S. Sharma",
    "email": "aarav.updated@example.com",
    "courses": []
  }
  ```

---

#### 11. Delete a Student (`DELETE /students/{id}`)
- **Request**:
  ```powershell
  curl -u admin:admin123 -X DELETE http://localhost:8081/students/1
  ```
- **HTTP Status**: `200 OK`
- **Output**:
  ```text
  Student deleted successfully
  ```

---

#### 12. Unauthorized Access Check (Missing / Invalid Credentials)
- **Request**:
  ```powershell
  curl -X GET http://localhost:8081/students
  ```
- **HTTP Status**: `401 Unauthorized`

---

## 8. Key Concepts & Learning Outcomes Achieved

This project synthesizes core theoretical and practical principles established across the **Enterprise Java (EJ)** curriculum:

1. **Evolution from Servlets/JSP to Modern Spring Boot Microservices**
   - Eliminated verbose `web.xml` deployment descriptors, manual `HttpServletRequest` parsing, and boilerplate `RequestDispatcher` forwarding.
   - Replaced them with declarative, lightweight REST controllers (`@RestController`) powered by Spring Web MVC.

2. **Inversion of Control (IoC) & Dependency Injection (DI)**
   - Replaced tightly coupled object instantiation with Spring IoC container management.
   - Mastered constructor-based dependency injection to establish immutable, testable architectural components.

3. **Object-Relational Mapping (ORM) & JPA vs. Raw JDBC**
   - Replaced tedious JDBC boilerplate (`Class.forName`, `Connection`, `PreparedStatement`, `ResultSet` loop mapping) with Hibernate ORM.
   - Demonstrated declarative schema generation (`ddl-auto=update`) and bidirectional relationship mapping (`@OneToMany`, `@ManyToOne`).

4. **Spring Data JPA & The Repository Pattern**
   - Mastered automated query generation through derived method naming conventions (`findByNameContaining`, `findByEmail`).
   - Implemented production-grade pagination (`Pageable`) and dynamic sorting (`Sort`).

5. **Declarative Security & Filter Chain Architecture**
   - Understood the internal mechanics of Java Servlet Filters through the `SecurityFilterChain`.
   - Implemented HTTP Basic Authentication and configured selective endpoint authorization rules.

6. **Defensive Programming via Bean Validation & Exception Advice**
   - Enforced data integrity rules declaratively using the Jakarta Bean Validation API (`@NotBlank`, `@Email`).
   - Implemented centralized exception interception via `@RestControllerAdvice` to translate low-level validation failures into standardized HTTP 400 JSON payloads.

7. **Automated Testing in Enterprise Applications**
   - Built automated integration test suites with JUnit 5, `@SpringBootTest`, and `MockMvc` to verify endpoint security, payload serialization, and constraint enforcement prior to deployment.
