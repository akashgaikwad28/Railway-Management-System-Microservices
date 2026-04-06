# Railway Management System - API Reference Documentation

Welcome to the **Railway Management System** API reference. This document provides a complete guide for testing and integrating with our microservices ecosystem.

---

## 1. INTRODUCTION

### Project Overview
The Railway Management System is a production-grade, distributed application designed to handle train scheduling, seat availability, ticket bookings, and real-time notifications.

### Architecture Summary
The system follows a **Microservices Architecture** using Spring Boot 4.0.5 and Spring Cloud.
- **API Gateway**: Entry point for all requests (Port 8080).
- **Service Discovery**: Eureka Server for dynamic registration.
- **Centralized Config**: Spring Cloud Config Server.
- **Security**: Stateless JWT-based authentication.
- **Resilience**: Resilience4j Circuit Breakers and Retries.

### List of Services
1.  **Auth Service**: Identity management and JWT issuance.
2.  **User Service**: Profile management.
3.  **Train Service**: Train inventory and schedules.
4.  **Booking Service**: Transactional booking logic.
5.  **Payment Service**: Payment processing simulation.
6.  **Notification Service**: Asynchronous alerts (RabbitMQ).
7.  **Admin Service**: Analytics and statistics.

---

## 2. GLOBAL DETAILS

### Base URL
All API calls must be routed through the API Gateway:
`http://localhost:8080`

### Authentication
Most endpoints require a valid JWT token in the header.
```http
Authorization: Bearer <your_jwt_token>
Content-Type: application/json
```

---

## 3. AUTHENTICATION FLOW

### Step 1: Register a New User
`POST /api/auth/register`

**Request:**
```json
{
  "username": "rahul_sharma",
  "password": "password123",
  "email": "rahul@example.com",
  "fullName": "Rahul Sharma",
  "phoneNumber": "9876543210"
}
```

**Response (200 OK):**
```json
"User registered successfully"
```

### Step 2: Login and Obtain Token
`POST /api/auth/login`

**Request:**
```json
{
  "username": "rahul_sharma",
  "password": "password123"
}
```

**Response (200 OK):**
```text
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJyYWh1bF9zaGFybWEiLCJpYXQiOjE2ND...
```
*(Copy this token for subsequent requests)*

---

## 4. USER SERVICE

### Get User Profile by ID
`GET /api/users/{id}`

**Response:**
```json
{
  "id": 1,
  "username": "rahul_sharma",
  "email": "rahul@example.com",
  "fullName": "Rahul Sharma",
  "phoneNumber": "9876543210"
}
```

### Get User by Username
`GET /api/users/username/{username}`

---

## 5. TRAIN SERVICE

### Add a New Train (Admin only)
`POST /api/trains`

**Request:**
```json
{
  "trainNumber": "12952",
  "trainName": "Mumbai Rajdhani",
  "source": "MUMBAI",
  "destination": "DELHI",
  "departureTime": "2026-05-10T17:00:00",
  "arrivalTime": "2026-05-11T08:30:00",
  "totalSeats": 500,
  "availableSeats": 500,
  "price": 2500.00
}
```

### Search Trains
`GET /api/trains/search?source=MUMBAI&destination=DELHI`

**Response:**
```json
[
  {
    "id": 1,
    "trainNumber": "12952",
    "trainName": "Mumbai Rajdhani",
    "source": "MUMBAI",
    "destination": "DELHI",
    "availableSeats": 500,
    "price": 2500.0
  }
]
```

### Get Train by ID
`GET /api/trains/{id}`

---

## 6. BOOKING SERVICE

### Book a Ticket
`POST /api/bookings/book`

**Flow:** This endpoint triggers an internal call to Train Service (check seats), then Payment Service, then updates seats, and finally sends a RabbitMQ notification.

**Request:**
```json
{
  "userId": 1,
  "trainId": 1
}
```

**Response (Booking Success):**
```json
{
  "id": 12,
  "pnr": "RAI123XY",
  "userId": 1,
  "trainId": 1,
  "bookingDate": "2026-04-05T20:00:00",
  "status": "CONFIRMED",
  "amount": 2500.0
}
```

### Get Booking Details by PNR
`GET /api/bookings/{pnr}`

### Get User Bookings
`GET /api/bookings/user/{userId}`

---

## 7. PAYMENT SERVICE

### Process Payment (Simulated)
`POST /api/payments`

**Request:**
```json
{
  "bookingId": 12,
  "amount": 2500.0
}
```

**Response:**
```json
{
  "id": 5,
  "bookingId": 12,
  "transactionId": "550e8400-e29b-41d4-a716-446655440000",
  "status": "SUCCESS",
  "amount": 2500.0,
  "paymentDate": "2026-04-05T20:00:05"
}
```

---

## 8. NOTIFICATION SERVICE

### Event-Based Flow
The Notification Service does not expose public REST APIs for sending messages. Instead, it operates asynchronously:
1.  **Event Trigger**: `Booking Service` publishes a `NotificationMessage` to RabbitMQ exchange `notification-exchange`.
2.  **Consumption**: `Notification Service` listens on `notification-queue`.
3.  **Process**: It extracts the payload (email, phone, content) and logs the notification status.

**Example Log in Notification Service:**
```bash
RECEIVED NOTIFICATION MESSAGE FROM RABBITMQ
To: rahul@example.com
Content: Booking Confirmed! PNR: RAI123XY
```

---

## 9. ADMIN SERVICE

### Get System Statistics
`GET /api/admin/stats`

**Response:**
```json
{
  "totalUsers": 1500,
  "activeTrainSchedules": 45,
  "bookingsToday": 120,
  "revenueToday": 54000.50
}
```

### Service Health Check
`GET /api/admin/health`

---

## 10. API GATEWAY ROUTES

| Service | Path Prefix | Port |
| :--- | :--- | :--- |
| **Auth** | `/api/auth/**` | 8081 |
| **User** | `/api/users/**` | 8082 |
| **Train** | `/api/trains/**` | 8083 |
| **Booking** | `/api/bookings/**` | 8084 |
| **Payment** | `/api/payments/**` | 8085 |
| **Admin** | `/api/admin/**` | 8087 |

---

## 11. ERROR HANDLING

All services return a standard error JSON format for failed requests:

```json
{
  "timestamp": "2026-04-05T20:10:00",
  "status": 403,
  "error": "Forbidden",
  "message": "Token Expired",
  "path": "/api/bookings/book"
}
```

**Common Status Codes:**
- `401 Unauthorized`: Missing or invalid JWT.
- `403 Forbidden`: Insufficient permissions.
- `404 Not Found`: Target resource doesn't exist.
- `503 Service Unavailable`: Downstream microservice is offline (Circuit Breaker active).

---

## 12. POSTMAN TESTING GUIDE

### Flow Overview
1.  **Register**: Create two users (one for booking, one for admin simulation).
2.  **Login**: Call the login endpoint and copy the text response (JWT).
3.  **Configure Environment**: Create a Postman environment with a variable `base_url` as `http://localhost:8080`.
4.  **Add Auth Header**: In Postman, go to the **Auth** tab for a folder/request, select **Bearer Token**, and paste your JWT.
5.  **Chain Requests**: 
    - Add a Train (Admin).
    - Search for that Train.
    - Book the Train using its ID.
    - Check the Notification Service logs.

---

## 13. CURL EXAMPLES

### Register User
```bash
curl -X POST http://localhost:8080/api/auth/register \
-H "Content-Type: application/json" \
-d '{"username":"testuser","password":"password","email":"test@test.com","fullName":"Test User"}'
```

### Search Trains
```bash
curl -X GET "http://localhost:8080/api/trains/search?source=MUMBAI&destination=DELHI" \
-H "Authorization: Bearer <YOUR_TOKEN>"
```

### Book Ticket
```bash
curl -X POST http://localhost:8080/api/bookings/book \
-H "Authorization: Bearer <YOUR_TOKEN>" \
-H "Content-Type: application/json" \
-d '{"userId": 1, "trainId": 1}'
```

---

## 14. EDGE CASES

- **Expired Token**: The Gateway will reject the request before reaching the service.
- **Service Down**: If the `Train Service` is down, the `Booking Service` will return `SERVICE_UNAVAILABLE` via the fallback method.
- **Insufficient Seats**: Booking will return a `400 Bad Request` with message "No seats available".
- **Database Connection Loss**: Services will return `500 Internal Server Error` with details.
