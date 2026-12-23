# DhanDrishti – Intelligent Business Management & Inventory Analytics Platform

**A full-stack business management platform built to simplify inventory, sales, purchases, expenses and financial reporting for small clothing retailers.**

DhanDrishti is an academic team project designed to help small clothing retailers manage their daily business operations through a centralized digital platform.

The application combines a React-based frontend, Java Spring Boot backend and MySQL database to provide an integrated solution for inventory management, sales and purchase tracking, customer and supplier management, and financial reporting.

It also integrates a Python-based OCR microservice to digitize invoices and reduce manual data entry.

## Key Features

- **Inventory Management:** Track product availability, automatically update stock after sales and purchases, and generate low-stock alerts.
- **Sales Management:** Record sales transactions, associate customers with orders and validate stock availability before processing transactions.
- **Purchase Management:** Manage purchase records, supplier details and automatic inventory updates.
- **Customer & Supplier Management:** Maintain centralized customer and supplier records.
- **Expense Management:** Record and categorize operating expenses such as rent, utilities, logistics and maintenance.
- **Financial Reporting:** Calculate Cost of Goods Sold (COGS), gross profit and net profit using business transaction data.
- **Business Insights:** Analyse sales trends, identify non-moving products and monitor inventory performance.
- **Invoice OCR Integration:** Upload invoice images and PDFs, extract structured information using PaddleOCR and review extracted data before saving it.

## My Technical Contributions

I worked as the **Full Stack Developer** on DhanDrishti, taking ownership of the frontend, backend and database implementation.

### 1. Backend Development – Java & Spring Boot

- Developed the Spring Boot backend with 8 controllers and 31 REST API endpoints.
- Implemented RESTful APIs for inventory, sales, purchases, customers, suppliers and expense management.
- Developed business logic for sales and purchase workflows.
- Implemented transactional stock updates with automatic deduction and increment.
- Used transaction rollback to maintain database consistency when operations fail.
- Implemented backend calculations for COGS and profit reporting.

### 2. Frontend Development – React

- Developed the React 19 frontend using Vite.
- Built application components and integrated frontend workflows with Spring Boot REST APIs using Axios.
- Implemented data-driven dashboards and business management interfaces.
- Connected frontend modules with backend services for sales, purchases, inventory and expense operations.
- Integrated application data and reporting functionality into the user interface.

### 3. Database Development – MySQL

- Designed and implemented the MySQL relational database schema.
- Created and mapped entities using Spring Data JPA and Hibernate.
- Managed relationships between products, inventory, sales, purchases, customers, suppliers and expenses.
- Implemented database persistence through repository-based operations.
- Maintained data consistency across transactional business workflows.

## Technical Highlights

| Component | Implementation |
|---|---|
| Frontend | React 19, Vite, Axios |
| Backend | Java 21, Spring Boot |
| API Development | 31 REST endpoints |
| Controllers | 8 Spring Boot controllers |
| Database | MySQL 8.x |
| ORM | Spring Data JPA, Hibernate |
| Transaction Management | Atomic stock updates and rollback |
| Reporting | COGS and profit calculations |
| External Integration | Python FastAPI OCR service |

## System Architecture

             FRONTEND
          React 19 + Vite
                 |
              Axios
                 |
             REST APIs
                 |
                 v
             BACKEND
        Java 21 + Spring Boot
                 |
          Business Logic
                 |
       +---------+---------+
       |                   |
   Controllers          Services
       |                   |
       +---------+---------+
                 |
           Repositories
                 |
          JPA / Hibernate
                 |
                 v
             DATABASE
              MySQL
                 |
       Business Transactions


         OCR INTEGRATION
                 |
                 v
          Python FastAPI
                 |
             PaddleOCR
                 |
        Invoice Extraction

The Spring Boot application acts as the central business layer, handling application logic, REST API requests, database operations and communication with the OCR service.

## Technology Stack
| Category | Technologies |
|---|---|
| Languages | Java, JavaScript, SQL, Python |
| Frontend | React 19, Vite, Axios, Lucide React, Recharts |
| Backend | Java 21, Spring Boot |
| ORM & Persistence | Spring Data JPA, Hibernate |
| Database | MySQL 8.x |
| API Architecture | REST APIs, JSON |
| OCR Integration | Python, FastAPI, PaddleOCR |
| PDF Processing | PyPDFium2 |
| Tools | Git, GitHub, Maven, Postman, VS Code |

## Project Structure
```text
DhanDrishti/
│
├── backend/
│   ├── src/main/java/
│   │   └── com/dhandhristi/
│   │       ├── controller/
│   │       ├── service/
│   │       ├── repository/
│   │       ├── entity/
│   │       └── config/
│   │
│   ├── src/main/resources/
│   └── pom.xml
│
├── frontend/
│   ├── src/
│   ├── components/
│   └── package.json
│
├── ocr-service/
│   ├── main.py
│   └── requirements.txt
│
└── README.md
```

## Getting Started

### Prerequisites
- Java 21
- Maven
- MySQL 8.x
- Node.js and npm
- Python 3.x

### 1. Clone the Repository
```bash
git clone https://github.com/harsh2004-oops/Dhandhristi.git
cd Dhandhristi
```

### 2. Configure MySQL
 sql
CREATE DATABASE dhandhristi;

Configure database credentials in the backend `application.properties` file.

### 3. Start the Spring Boot Backend

cd backend
mvn spring-boot:run

Backend URL: `http://localhost:8080`

### 4. Start the React Frontend

cd frontend
npm install
npm run dev

Frontend URL: `http://localhost:5173`

### 5. Start the OCR Microservice

cd ocr-service
pip install -r requirements.txt
uvicorn main:app --reload --port 8000

OCR service URL: `http://localhost:8000`

## Team Contributions
DhanDrishti was developed collaboratively, with responsibilities divided across application development and specialized modules.

| Team Member      | Contribution                                                                                                                         |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| **Harsh Sharma** | Full Stack Development – React frontend, Spring Boot backend, MySQL database design, REST API development and transaction management |
| **Yash**         | UI/UX design and frontend experience contribution                                                                                    |
| **Ram**          | AI/OCR engineering – Python FastAPI, PaddleOCR and invoice extraction                                                                |
| **Prince**       | Business insights, financial analytics, COGS and profit/loss reporting                                                               |


## Future Enhancements
- Machine-learning-based product demand forecasting.
- Size- and colour-level inventory analytics.
- Seasonal demand analysis.
- Customer segmentation and retention recommendations.
- Explainable AI-driven inventory recommendations.
- Multi-store inventory management.
- Improved OCR support for regional languages and different invoice formats.

## Project Information
- **Project Type:** Academic Team Project
- **Domain:** Retail Management & Business Analytics
- **My Role:** Full Stack Developer
- **Backend:** Java, Spring Boot
- **Frontend:** React.js
- **Database:** MySQL
---
**DhanDrishti demonstrates my experience in building a full-stack business application, from designing relational databases and developing RESTful backend services to building and integrating a React frontend.**
