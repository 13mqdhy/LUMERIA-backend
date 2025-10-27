# ⚙️ Backend of Lumeria

Spring Boot REST API for e-commerce platform with Amazon-style architecture.

## 🚀 Quick Start

```bash
mvn spring-boot:run
```

Visit: **http://localhost:8080/api/products**

## ✅ Features

- RESTful API endpoints
- Product & Category management
- Database integration (H2/PostgreSQL)
- Search functionality
- User & Order management
- JWT authentication ready

## 🛠️ Tech Stack

- Java 17
- Spring Boot 3.1.5
- Spring Data JPA
- H2 Database (dev)
- PostgreSQL (prod)
- Maven

## 📋 API Endpoints

### Products
- GET /api/products - List all
- GET /api/products/{id} - Get one
- POST /api/products - Create
- PUT /api/products/{id} - Update
- DELETE /api/products/{id} - Delete
- GET /api/products/search?name=... - Search

### Categories
- GET /api/categories - List all

## 📁 Project Structure

```
src/main/java/com/lumeria/ecommerce/
├── model/          # JPA entities
├── repository/     # Data access
├── service/        # Business logic
└── controller/     # REST endpoints
```

## 📝 License

MIT
