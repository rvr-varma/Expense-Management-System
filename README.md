# 💰 Expense Management System

A full-stack Expense Management System designed to help users record, manage, and track their daily expenses.

The application is being developed using **Java, Spring Boot, React, and MySQL**. The backend provides RESTful APIs for expense management, while React will be integrated to deliver an interactive and user-friendly frontend.

**Project Status:** Backend REST API implemented | React integration planned.

---

## 🚀 Project Overview

The Expense Management System provides a structured way to manage personal expenses.

Users can create, retrieve, update, delete, and filter expense records based on categories.

The application follows a layered architecture using Spring Boot and Spring Data JPA, ensuring separation of concerns between the controller, service, repository, and database layers.

## ✨ Features

### Implemented Features

- Create new expense records.
- Retrieve all expense records.
- Retrieve individual expenses using their ID.
- Filter expenses by category.
- Update existing expense records.
- Delete expense records.
- RESTful API development.
- MySQL database integration.

### Planned Features

- React-based frontend.
- Interactive expense dashboard.
- Monthly and yearly expense summaries.
- Expense filtering and sorting.
- Expense analytics and charts.
- User registration and login.
- Spring Security integration.
- JWT-based authentication.
- Personal expense reports.

---

## 🛠️ Technology Stack

### Backend
- Java
- Spring Boot
- Spring Data JPA
- Hibernate
- Maven

### Frontend (Planned)
- React.js
- JavaScript
- HTML5
- CSS3

### Database
- MySQL

### Development Tools
- Eclipse / Spring Tool Suite
- Visual Studio Code
- Postman
- Git & GitHub

---

## 🏗️ Application Architecture

The application follows a layered architecture.

```text
             Client
          (Postman / React)
                 |
                 | HTTP Requests
                 | REST APIs
                 v
        +--------------------+
        |  Controller Layer  |
        |  ExpenseController |
        +--------------------+
                 |
                 v
        +--------------------+
        |   Service Layer    |
        | ExpenseTracker     |
        | ServiceImpl        |
        +--------------------+
                 |
                 v
        +--------------------+
        |  Repository Layer  |
        | ExpenseTrackerRepo |
        +--------------------+
                 |
                 v
        +--------------------+
        |   MySQL Database   |
        +--------------------+
```

---

## 📂 Project Structure

```text
expense-management-system/
│
├── backend/
│   └── ExpenseTracker/
│       ├── src/
│       │   ├── main/
│       │   │   ├── java/
│       │   │   │   └── com/rvr/expensetracker/
│       │   │   │       ├── controller/
│       │   │   │       │   └── ExpenseController.java
│       │   │   │       │
│       │   │   │       ├── service/
│       │   │   │       │   ├── ExpenseTrackerService.java
│       │   │   │       │   └── ExpenseTrackerServiceImpl.java
│       │   │   │       │
│       │   │   │       ├── repo/
│       │   │   │       │   └── ExpenseTrackerRepo.java
│       │   │   │       │
│       │   │   │       └── model/
│       │   │   │           └── ExpenseTracker.java
│       │   │   │
│       │   │   └── resources/
│       │   │       └── application.properties
│       │   │
│       │   └── test/
│       │
│       └── pom.xml
│
├── frontend/                 # React frontend (planned)
│
├── screenshots/
│
├── README.md
└── .gitignore
```

*Note: The folder structure represents the intended organization. Update it to match your actual repository structure.*

---

## 🔗 REST API Endpoints

**Base URL:**

```http
http://localhost:9999/expense
```

| HTTP Method | Endpoint | Description |
|---|---|---|
| POST | `/create` | Create a new expense |
| GET | `/getExpenses` | Retrieve all expenses |
| GET | `/getExpense/{expenseId}` | Retrieve expense by ID |
| GET | `/getExpense/cat/{category}` | Retrieve expenses by category |
| PUT | `/update/{expenseId}` | Update an existing expense |
| DELETE | `/del/{expenseId}` | Delete an expense |
| GET | `/hello` | Test API connectivity |

### 1. Create Expense

**Method:** POST

```http
/expense/create
```

**Request Body:**

```json
{
    "title": "Lunch",
    "amount": 250,
    "category": "Food",
    "description": "Lunch with friends",
    "expenseDate": "2026-12-18",
    "location": "Hyderabad",
    "merchantName": "Restaurant",
    "paymentMode": "UPI"
}
```

### 2. Get All Expenses

**Method:** GET

```http
/expense/getExpenses
```

### 3. Get Expense By ID

**Method:** GET

```http
/expense/getExpense/1
```

### 4. Get Expenses By Category

**Method:** GET

```http
/expense/getExpense/cat/Food
```

### 5. Update Expense

**Method:** PUT

```http
/expense/update/1
```

**Request Body:**

```json
{
    "title": "Dinner",
    "amount": 350,
    "category": "Food",
    "description": "Dinner with friends",
    "expenseDate": "2026-12-18",
    "location": "Hyderabad",
    "merchantName": "Restaurant",
    "paymentMode": "UPI"
}
```

### 6. Delete Expense

**Method:** DELETE

```http
/expense/del/1
```

---

## ⚙️ Installation and Setup

### Prerequisites

Make sure you have installed:

- Java JDK
- Maven
- MySQL Server
- Postman
- Eclipse / IntelliJ IDEA

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/expense-management-system.git
```

### Step 2: Create MySQL Database

```sql
CREATE DATABASE expense_tracker;
```

### Step 3: Configure Database Connection

Update your `application.properties` file with your MySQL database configuration.

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/expense_tracker
spring.datasource.username=YOUR_USERNAME
spring.datasource.password=YOUR_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

server.port=9999
```

**Important:** Never commit actual database passwords or sensitive credentials to GitHub.

### Step 4: Run the Backend

Run the main Spring Boot application class from your IDE.

Alternatively, use:

```bash
mvn spring-boot:run
```

### Step 5: Test APIs

Use Postman to test the available REST API endpoints.

The backend will be available at:

```text
http://localhost:9999
```

---

## 📈 Development Roadmap

- [x] Spring Boot project setup
- [x] Expense entity creation
- [x] Spring Data JPA repository
- [x] Service layer implementation
- [x] REST API development
- [x] CRUD operations
- [x] MySQL integration
- [ ] Global exception handling
- [ ] Input validation
- [ ] DTO implementation
- [ ] React frontend development
- [ ] Frontend and backend integration
- [ ] Spring Security integration
- [ ] JWT authentication
- [ ] Expense dashboard and analytics
- [ ] Unit and integration testing
- [ ] Application deployment

---

## 🎯 Learning Objectives

Through this project, I am developing practical knowledge of:

- Java backend development.
- Spring Boot application development.
- RESTful API design and implementation.
- Layered architecture.
- Spring Data JPA and Hibernate.
- MySQL database integration.
- API testing using Postman.
- Git and GitHub version control.
- Full-stack application development.

---

## 👨‍💻 Author

**Ravi Varma**

B.Tech – Computer Science and Engineering

Interested in Java Backend Development and Full-Stack Development.

---

⭐ If you find this project interesting, feel free to explore the repository!
