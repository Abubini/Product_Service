# Product Service — Spring Boot REST API

![CI](https://github.com/abubini/product-servicec/actions/workflows/ci.yml/badge.svg)

## Overview

A simple RESTful microservice built with **Spring Boot 3** and **Java 17**.
The service allows clients to create and retrieve products using HTTP endpoints.
It follows a **layered architecture**: Controller → Service → Repository → Entity.

The application uses an **H2 in-memory database**, includes **unit tests**, and runs automated builds using **GitHub Actions CI**.

---

## Tech Stack

* Java 17+
* Spring Boot 3.x
* Spring Web
* Spring Data JPA
* H2 Database
* Maven
* JUnit 5 & Mockito

---

## Run the Application

```bash
mvn spring-boot:run
```

Server runs at:

```
http://localhost:8080
```

---

## API Endpoints

| Method | Endpoint       | Description          |
|--------|----------------|----------------------|
| GET    | /products      | List all products    |
| GET    | /products/{id} | Get product by ID    |
| POST   | /products      | Create new product   |
| GET    | /health        | Service health check |

---

## Example Request

**Create Product**

POST /products
```json
{
  "name": "Webcam",
  "price": 99.99
}
```

Response:

```json
{
  "id": 4,
  "name": "Webcam",
  "price": 99.99
}
```

---

## Run Tests

```bash
mvn test
```

---

## Reflection

**1. Purpose of Service Layer**
Handles business logic and separates controllers from database access.

**2. Why Layered Architecture**
Improves maintainability, testing, and separation of concerns.

**3. Advantage of Spring Data JPA**
Automatically provides CRUD methods and ORM mapping without writing SQL.

**4. Why Use Mocks in Tests**
Mocks isolate the class being tested and remove dependency on real databases.

**5. create-drop vs update**
`create-drop` recreates the database on each run (good for development).
`update` modifies the schema without deleting existing data.
