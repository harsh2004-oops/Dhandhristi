# DhanDrishti (धन दृष्टि)

### Inventory, Financial Accounting & Invoice OCR Platform for Small Retailers
DhanDrishti is an **academic team project** (2 members) that helps small and medium retail businesses, such as clothing retailers, manage daily operations from one place: stock, sales, purchases, customers, suppliers, expenses and financial reports. It also includes a Python-based OCR service that reads invoice images and PDFs to reduce manual data entry.

## Key Features

**Inventory Management**
- Real-time stock tracking.
- Automatic stock deduction on sales and increment on purchases (atomic updates).
- Low-stock alerts (default threshold: 10 units).

**Sales & Purchases**
- Record sales and link them to customers, with stock validation before a sale is saved.
- Record purchases linked to suppliers.
- Transaction rollback if an operation fails, so data stays consistent.

**Customer & Supplier Management**
- Central records for customers and suppliers.

**Expense Management**
- Categorised operating expenses (rent, utilities, logistics, maintenance).

**Financial Reports & Insights**
- Weighted-average Cost of Goods Sold (COGS).
- Gross profit and net profit calculation.
- Dead-stock detection (products with no sales).
- 12-month sales trend charts.

**Invoice OCR**
- Upload invoice images or PDFs and extract structured data with PaddleOCR.
- Review and correct the extracted data before saving.

## System Architecture

```mermaid
flowchart TD
    A["React 19 + Vite<br/>(Axios, Recharts)"] -->|REST / JSON| B["Spring Boot Backend<br/>Controllers → Services → Repositories"]
    B -->|Spring Data JPA / Hibernate| C[("MySQL 8")]
    A -->|Invoice upload| D["OCR Service<br/>Python FastAPI + PaddleOCR"]
```

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, Vite, Axios, Lucide React, Recharts, CSS |
| Backend | Java 21, Spring Boot, Spring Data JPA, Hibernate, Maven |
| Database | MySQL 8 |
| OCR Service | Python 3, FastAPI, Uvicorn, PaddleOCR, PyPDFium2, Pillow |
| Tools | Git, GitHub, Postman, VS Code |

## Backend at a Glance
- **8 controllers** exposing **31 REST endpoints** for products and inventory, sales, purchases, customers, suppliers, expenses and financial reports.
- **6 JPA entities** mapped with Hibernate, with relationships across inventory, sales, purchases, customers, suppliers and expenses.
- **Transactional stock updates** with automatic rollback on failure.
- Layered structure: `controller` → `service` → `repository` → `entity`.

## Project Structure
```text
DhanDrishti/
├── backend/        Spring Boot application (Java 21, Maven)
├── frontend/       React 19 + Vite application
├── ocr-service/    Python FastAPI OCR service
└── README.md
```
## Getting Started

### Prerequisites
- Java 21
- Node.js 18+ and npm
- MySQL 8
- Python 3.x (for the OCR service)

### 1. Clone the repository
```bash
git clone https://github.com/harsh2004-oops/Dhandhristi.git
cd Dhandhristi
```

### 2. Set up the database
```sql
CREATE DATABASE dhandhristi;
```
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/dhandhristi
spring.datasource.username=YOUR_DB_USER
spring.datasource.password=YOUR_DB_PASSWORD
```

### 3. Run the backend
```bash
cd backend
./mvnw spring-boot:run
```
The backend runs on `http://localhost:8080`.

### 4. Run the frontend
```bash
cd frontend
npm install
npm run dev
```
The frontend runs on `http://localhost:5173`.

### 5. Run the OCR service (optional)
```bash
cd ocr-service
python -m venv venv
# Windows: venv\Scripts\activate    |    macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```
The OCR service runs on `http://localhost:8000`.

## Team & Contributions

| Team Member | Contribution |
|---|---|
| **Harsh Sharma** | Spring Boot backend and REST APIs, MySQL schema and JPA entities, transaction management, COGS and profit reporting, React components and logic, frontend–backend API integration |
| **Ram** | Python FastAPI OCR service (PaddleOCR, invoice extraction) and visual design / CSS styling |

## Future Enhancements
- Machine-learning-based demand forecasting.
- Size- and colour-level inventory analytics.
- Seasonal demand analysis.
- Customer segmentation and retention recommendations.
- Multi-store inventory management.
- Better OCR support for regional languages and more invoice formats.

## Project Information
- **Type:** Academic team project (2 members)
- **Domain:** Retail management and business analytics
- **Backend:** Java, Spring Boot, Spring Data JPA, Hibernate
- **Frontend:** React.js
- **Database:** MySQL
