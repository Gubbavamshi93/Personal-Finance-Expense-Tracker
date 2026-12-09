# Pennywise — Personal Finance & Expense Tracker

A full-stack personal finance web application built with Java, Spring Boot, Spring Data JPA, MySQL, HTML, CSS and JavaScript. It helps users record income and expenses, organise transactions by category, search/filter records and view their financial summary.

## Features

- Add, view, edit and delete income/expense transactions (CRUD).
- Categorise transactions (Food, Transport, Shopping, Bills, Education, Salary, etc.).
- Dashboard showing total income, total expenses and current balance.
- Search transactions by title/category.
- Filter by income or expense.
- Responsive interface for desktop and mobile.
- REST API with request validation and error responses.
- Persistent storage using MySQL and Spring Data JPA.

## Tech stack

- Java 17
- Spring Boot 3.4.5
- Spring Web (REST APIs)
- Spring Data JPA / Hibernate
- MySQL 8+
- HTML5, CSS3, JavaScript
- Maven

## Project structure

```text
personal-finance-expense-tracker/
├── pom.xml
├── README.md
├── .gitignore
└── src/
    └── main/
        ├── java/com/vamshi/financetracker/
        │   ├── FinanceTrackerApplication.java
        │   ├── controller/
        │   │   ├── FinanceController.java
        │   │   └── ApiExceptionHandler.java
        │   ├── model/
        │   │   ├── FinanceTransaction.java
        │   │   └── TransactionType.java
        │   ├── repository/
        │   │   └── FinanceTransactionRepository.java
        │   └── service/
        │       └── FinanceService.java
        └── resources/
            ├── application.properties
            └── static/
                ├── index.html
                ├── style.css
                └── app.js
```

## Prerequisites

Install:
1. JDK 17 or later
2. MySQL Server 8+
3. Maven 3.8+ (or use the Maven wrapper if you add one)
4. IntelliJ IDEA, Eclipse or VS Code

Check installations:

```bash
java -version
mvn -version
```

## Database setup

Start MySQL and run:

```sql
CREATE DATABASE finance_tracker;
```

Open `src/main/resources/application.properties` and update the MySQL username/password. The default configuration is:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/finance_tracker?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=your_mysql_password
```

Replace `your_mysql_password` with your local MySQL password. Do not commit real credentials to a public repository. For a public deployment, use environment variables `DB_URL`, `DB_USERNAME` and `DB_PASSWORD`.

## Run locally

Open a terminal in the project folder:

```bash
mvn clean spring-boot:run
```

Then open:

```text
http://localhost:8080
```

Spring Boot creates/updates the `transactions` table automatically using JPA (`ddl-auto=update`). For a production app, use database migrations and set schema management to `validate`.

## REST API endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/transactions` | List transactions |
| POST | `/api/transactions` | Create transaction |
| PUT | `/api/transactions/{id}` | Update transaction |
| DELETE | `/api/transactions/{id}` | Delete transaction |
| GET | `/api/dashboard` | Get financial summary |

### Example POST body

```json
{
  "title": "Monthly salary",
  "category": "Salary",
  "amount": 25000.00,
  "type": "INCOME",
  "transactionDate": "2026-12-01",
  "note": "December salary"
}
```

Expense example: set `"type": "EXPENSE"`.

## Test the API

You can use Postman or curl:

```bash
curl http://localhost:8080/api/transactions
```

Create a transaction (PowerShell users can run this as one line):

```bash
curl -X POST http://localhost:8080/api/transactions -H "Content-Type: application/json" -d "{\"title\":\"Lunch\",\"category\":\"Food\",\"amount\":250,\"type\":\"EXPENSE\",\"transactionDate\":\"2026-12-09\",\"note\":\"Lunch with friends\"}"
```

## GitHub upload

Create an empty repository on GitHub named `Personal-Finance-Expense-Tracker`. Do not initialise it with a README if you already have this README locally.

From the project folder:

```bash
git init
git add .
git commit -m "Initial commit - Personal Finance Expense Tracker"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/Personal-Finance-Expense-Tracker.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username.

## Future improvements

- User registration and login with Spring Security.
- Monthly budgets and budget-limit alerts.
- Charts for category-wise and month-wise spending.
- Export transactions to CSV/PDF.
- Recurring transactions and savings goals.
- Automated tests and cloud deployment.

## Resume description

**Pennywise – Personal Finance & Expense Tracker | Java, Spring Boot, MySQL, HTML, CSS, JavaScript**

Developed a full-stack finance management application to record and categorise income and expenses, manage transactions with RESTful CRUD APIs, and display real-time financial summaries. Integrated MySQL using Spring Data JPA and built a responsive frontend with search and filtering functionality.

## Learning outcomes

- Applied object-oriented programming and layered architecture.
- Built REST APIs using Spring Boot.
- Implemented database persistence with Spring Data JPA and MySQL.
- Used validation and exception handling.
- Connected a Java backend to a JavaScript frontend.
- Managed source code using Git and GitHub.
