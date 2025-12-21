# User Management System

A **User Management System** built using **Java & Spring Boot** that supports **secure authentication, authorization, and role-based access control**. The application implements **JWT-based authentication** and **secured REST APIs**.

This project is designed as a **backend-focused, interview-ready application** demonstrating real-world enterprise concepts.

---

## 🚀 Features

* User Registration & Login
* JWT Authentication & Authorization
* Role-based Access (USER / ADMIN)
* Secured RESTful APIs
* Spring Security Integration
* MySQL Database with JPA / Hibernate
* Global Exception Handling

---

## 🛠️ Tech Stack

* **Backend:** Java, Spring Boot
* **Security:** Spring Security, JWT
* **Database:** MySQL
* **ORM:** JPA / Hibernate
* **Build Tool:** Maven
* **Testing Tool:** Postman

---

## 🏗️ Project Architecture

```
Controller  →  Service  →  Repository  →  Database
                ↓
          Spring Security
                ↓
        OAuth2 / JWT Filter
```

---

## 🔐 Authentication Flow

### JWT Authentication Flow

1. User logs in using username and password
2. Credentials are validated by the application
3. JWT token is generated on successful login
4. Token is returned to the client
5. Client sends JWT token in request headers for protected APIs

### JWT Authorization

* JWT is sent in request headers
* Token is validated for every protected API
* Unauthorized users are blocked

---

## 📂 API Endpoints (Sample)

| Method | Endpoint        | Description      | Access        |
| ------ | --------------- | ---------------- | ------------- |
| POST   | `/auth/login`   | Login user       | Public        |
| GET    | `/user/profile` | Get user details | Authenticated |
| GET    | `/admin/users`  | Get all users    | ADMIN         |

---

## ⚙️ Configuration

Update `application.properties`:

```
spring.datasource.url=jdbc:mysql://localhost:3306/your_db
spring.datasource.username=your_username
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
```

JWT secret key and expiration time are configured in `application.properties`.

---

## ▶️ How to Run

1. Clone the repository

```
git clone https://github.com/your-username/user-management-system.git
```

2. Open in IDE (IntelliJ / Eclipse)
3. Configure MySQL database
4. Run the Spring Boot application
5. Test APIs using Postman

---

## 🎯 Learning Outcomes

* Understanding of Spring Security
* JWT token handling
* Secure REST API development
* Role-based authorization
* Real-world backend architecture

---

## 📌 Future Enhancements

* Refresh Token support
* Email & Password login
* Frontend integration (React / Angular)
* Dockerization

---

## 👨‍💻 Author

**Gowtham G**
Java Full Stack Developer (Fresher – 2025)

---

⭐ If you like this project, give it a star on GitHub!
