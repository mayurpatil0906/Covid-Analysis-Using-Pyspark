# 📏 Quantity Measurement App — Node.js + Express.js REST API

> A backend Quantity Measurement System developed using **Node.js**, **Express.js**, **REST APIs**, and **database persistence** to perform unit conversion, comparison, arithmetic operations, and history management.

---

# 📋 Table of Contents

- [Project Overview](#project-overview)
- [Problem Statement](#problem-statement)
- [Core Features](#core-features)
- [Application Architecture](#application-architecture)
- [Main REST Endpoints](#main-rest-endpoints)
- [Project Flow](#project-flow)
- [Request & Response Structure](#request--response-structure)
- [Middleware Used](#middleware-used)
- [Database Integration](#database-integration)
- [Project Structure](#project-structure)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Sample API Requests](#sample-api-requests)
- [Error Handling](#error-handling)
- [Educational Goals](#educational-goals)
- [Future Enhancements](#future-enhancements)
- [License](#license)

---

# 📌 Project Overview

The **Quantity Measurement App** is a backend REST API application developed using **Node.js** and **Express.js**.

The system performs:

- Quantity conversion
- Quantity comparison
- Arithmetic operations
- Measurement validation
- Operation history management
- Error handling
- API-based communication

The application follows a layered backend architecture using:

- Routes
- Controllers
- Services
- Models
- Middleware
- Database layer

This project demonstrates how real-world backend APIs are designed and structured using Node.js and Express.js.

---

# 🌍 Problem Statement

Traditional quantity measurement systems often contain:

- Hardcoded logic
- No API architecture
- Poor scalability
- No operation persistence
- Weak validation
- No centralized error handling

This project solves those limitations by building a modular REST API system using Express.js and database persistence.

The application supports:

- Multiple measurement types
- Dynamic unit conversion
- Arithmetic calculations
- History tracking
- Error management
- RESTful API communication

---

# ✨ Core Features

| Module | Features |
|---|---|
| 📏 Measurement Types | Length, Weight, Volume, Temperature |
| 🔁 Unit Conversion | Convert units dynamically |
| ⚖️ Quantity Comparison | Compare normalized quantities |
| ➕ Arithmetic Operations | Add, subtract, multiply, divide |
| 🌐 REST APIs | Express.js endpoints |
| 🗃️ Database Persistence | Save operation history |
| 🧠 Service Layer | Business logic separation |
| ⚠️ Error Handling | Centralized exception middleware |
| 📊 History APIs | Retrieve previous operations |
| 🔒 Validation | Validate units and measurement types |

---

# 🏛️ Application Architecture

```text
Client / Postman / Frontend
            ↓
Express Routes
            ↓
Controllers
            ↓
Services
            ↓
Database Models
            ↓
Database
```

---

# 🌐 Main REST Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/quantity/convert` | Convert quantity |
| POST | `/api/quantity/compare` | Compare quantities |
| POST | `/api/quantity/add` | Add quantities |
| POST | `/api/quantity/subtract` | Subtract quantities |
| POST | `/api/quantity/multiply` | Multiply quantities |
| POST | `/api/quantity/divide` | Divide quantities |
| GET | `/api/quantity/history` | Get operation history |
| GET | `/api/quantity/count/:operation` | Get operation count |

---

# 🔄 Project Flow

```text
Client Sends HTTP Request
            ↓
Route Matches Endpoint
            ↓
Controller Receives Request
            ↓
Service Executes Logic
            ↓
Database Stores Result
            ↓
JSON Response Returned
```

---

# 📦 Request & Response Structure

---

# 🔹 Sample Request

```json
{
  "value1": 1,
  "value2": 12,
  "unit1": "FEET",
  "unit2": "INCHES",
  "measurementType": "length"
}
```

---

# 🔹 Sample Success Response

```json
{
  "success": true,
  "message": "Addition successful",
  "data": {
    "operation": "ADD",
    "measurementType": "length",
    "value1": 1,
    "value2": 12,
    "unit1": "FEET",
    "unit2": "INCHES",
    "result": 2,
    "isError": false
  }
}
```

---

# 🔹 Sample Error Response

```json
{
  "success": false,
  "message": "Cannot perform arithmetic between different measurement types"
}
```

---

# 🧠 Main Backend Responsibilities

| Layer | Responsibility |
|---|---|
| Routes | Define API endpoints |
| Controllers | Handle HTTP request and response |
| Services | Execute business logic |
| Models | Database schema definitions |
| Middleware | Validation and error handling |
| Database | Store operation history |

---

# ⚙️ Middleware Used

| Middleware | Purpose |
|---|---|
| express.json() | Parse JSON request body |
| CORS Middleware | Enable frontend-backend communication |
| Logger Middleware | Log API requests |
| Error Middleware | Centralized error handling |
| Validation Middleware | Validate request data |

---

# 🗃️ Database Integration

The application stores:

- Operation type
- Measurement type
- Units
- Values
- Result
- Error status
- Timestamp

---

# 📁 Project Structure

```text
quantity-measurement-nodejs/
│
├── src/
│   ├── app.js
│   │
│   ├── config/
│   │   └── database.js
│   │
│   ├── controllers/
│   │   └── quantityController.js
│   │
│   ├── services/
│   │   └── quantityService.js
│   │
│   ├── models/
│   │   ├── QuantityMeasurement.js
│   │   └── index.js
│   │
│   ├── routes/
│   │   └── quantityRoutes.js
│   │
│   ├── middleware/
│   │   ├── errorHandler.js
│   │   ├── logger.js
│   │   └── validation.js
│   │
│   ├── utils/
│   │   ├── conversionHelper.js
│   │   └── constants.js
│   │
│   └── database/
│       └── db.json
│
├── package.json
├── .env
├── README.md
└── server.js
```

---

# 💻 Tech Stack

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| Express.js | REST API framework |
| JavaScript ES6+ | Backend application logic |
| REST API | Client-server communication |
| JSON / Database | Operation persistence |
| Middleware | Request processing |
| Postman | API testing |
| CORS | Frontend integration |

---

# 🚀 Getting Started

---

# Prerequisites

```bash
Node.js
npm
Postman
```

---

# Install Dependencies

```bash
npm install
```

---

# Start Server

```bash
npm start
```

Or development mode:

```bash
npm run dev
```

---

# Server Runs On

```text
http://localhost:3000
```

---

# 🧪 Sample API Requests

---

# 🔹 Convert Quantity

```bash
POST /api/quantity/convert
```

```json
{
  "value1": 1,
  "unit1": "KILOMETER",
  "unit2": "METER",
  "measurementType": "length"
}
```

---

# 🔹 Compare Quantities

```bash
POST /api/quantity/compare
```

```json
{
  "value1": 1,
  "value2": 1000,
  "unit1": "METER",
  "unit2": "MILLIMETER",
  "measurementType": "length"
}
```

---

# 🔹 Add Quantities

```bash
POST /api/quantity/add
```

```json
{
  "value1": 1,
  "value2": 12,
  "unit1": "FEET",
  "unit2": "INCHES",
  "measurementType": "length"
}
```

---

# 🔹 Get History

```bash
GET /api/quantity/history
```

---

# ⚠️ Error Handling

The application handles:

- Invalid units
- Invalid measurement types
- Missing fields
- Divide-by-zero
- Unsupported conversions
- Database errors
- Internal server errors

Centralized error middleware returns consistent JSON responses.

---

# 🎯 Educational Goals

| Module | Learning Outcome |
|---|---|
| Node.js | Backend runtime environment |
| Express.js | REST API development |
| Routing | API endpoint management |
| Controllers | Request-response handling |
| Services | Business logic separation |
| Middleware | Request validation and errors |
| REST APIs | HTTP communication |
| Database | Data persistence |
| Error Handling | Centralized exception management |
| API Testing | Postman testing |

---

# 🔮 Future Enhancements

- JWT Authentication
- User login system
- MongoDB or MySQL integration
- Swagger API documentation
- Docker deployment
- Redis caching
- Admin dashboard
- API rate limiting
- Unit tests with Jest
- Cloud deployment

---

# 📜 License

This project is created for educational and learning purposes.

---

> 📏 *"A clean backend API is not just about calculations — it is about structured architecture, reusable logic, and reliable communication between systems."*
