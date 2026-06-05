# AI-Genius Authentication & Authorization System

## Overview

AI-Genius is a secure backend authentication and authorization system developed using Node.js, Express.js, MongoDB, JSON Web Tokens (JWT), and Role-Based Access Control (RBAC). The project simulates the security layer of an AI-powered SaaS platform that provides different levels of access to AI services based on user roles.

The system implements stateless authentication using Access Tokens and Refresh Tokens, secure password storage using bcrypt hashing, token expiration handling, silent token refresh functionality, and role-based authorization for protected AI endpoints.

This project was developed as part of the Web Engineering and Artificial Intelligence course assignment.

---

## Objectives

The primary objectives of this project are:

* Implement secure user authentication using JWT.
* Store passwords securely using bcrypt hashing and salting.
* Implement Access Token and Refresh Token mechanisms.
* Handle token expiration and token renewal.
* Implement Role-Based Access Control (RBAC).
* Protect API endpoints from unauthorized access.
* Apply security best practices using environment variables and secure cookies.
* Demonstrate a complete authentication workflow suitable for modern web applications.

---

## Technologies Used

### Backend

* Node.js
* Express.js

### Database

* MongoDB
* Mongoose

### Security

* JSON Web Token (JWT)
* bcryptjs
* cookie-parser

### Environment Configuration

* dotenv

### Development Tools

* Nodemon
* Postman / Thunder Client
* Visual Studio Code

---

## Project Structure

```text
AI-Genius
│
├── config
│   └── db.js
│
├── controllers
│   ├── authController.js
│   └── aiController.js
│
├── middleware
│   ├── authMiddleware.js
│   ├── restrictMiddleware.js
│   └── errorMiddleware.js
│
├── models
│   └── User.js
│
├── routes
│   ├── authRoutes.js
│   └── aiRoutes.js
│
├── utils
│   └── generateTokens.js
│
├── .env
├── .env.example
├── .gitignore
├── package.json
├── server.js
└── README.md
```

---

## Features

### User Authentication

* User login using email and password.
* Password verification using bcrypt.
* Secure JWT generation after successful login.

### Access Token

* Short-lived token.
* Sent in API response.
* Used for accessing protected routes.

### Refresh Token

* Long-lived token.
* Stored securely in HTTP-only cookies.
* Used to generate new Access Tokens without requiring the user to log in again.

### JWT Payload

The JWT payload contains:

```json
{
  "id": "user_id",
  "email": "user@example.com",
  "role": "Admin"
}
```

Sensitive information such as passwords is never included in the token payload.

### Role-Based Access Control

Three user roles are implemented:

* Admin
* Premium_User
* Free_User

Each role has different permissions within the system.

### Centralized Error Handling

The application uses centralized error handling middleware to manage:

* Invalid Tokens
* Expired Tokens
* Unauthorized Requests
* Forbidden Requests
* Database Errors

---

## Authentication Workflow

### Step 1: User Login

User sends credentials to:

```http
POST /api/auth/login
```

Example Request:

```json
{
  "email": "admin@example.com",
  "password": "password123"
}
```

Backend performs:

1. User lookup.
2. Password verification using bcrypt.
3. Access Token generation.
4. Refresh Token generation.

Response:

```json
{
  "accessToken": "jwt_token_here"
}
```

Refresh Token is stored as a secure HTTP-only cookie.

---

### Step 2: Access Protected Resources

Client includes Access Token in the Authorization header.

```http
Authorization: Bearer ACCESS_TOKEN
```

Authentication middleware verifies the token and grants access if valid.

---

### Step 3: Token Expiration

When the Access Token expires:

```http
401 Unauthorized
```

The client automatically sends:

```http
POST /api/auth/refresh
```

The server verifies the Refresh Token and generates a new Access Token.

---

### Step 4: Authorization

The authorization middleware checks the user's role and determines whether access should be granted.

---

## API Endpoints

### Authentication Routes

#### Login

```http
POST /api/auth/login
```

Authenticates user and issues Access and Refresh Tokens.

---

#### Refresh Token

```http
POST /api/auth/refresh
```

Issues a new Access Token using a valid Refresh Token.

---

### AI Service Routes

#### Free AI Model

```http
GET /api/ai/free-model
```

Accessible by:

* Admin
* Premium_User
* Free_User

---

#### Premium AI Model

```http
POST /api/ai/premium-model
```

Accessible by:

* Admin
* Premium_User

Not Accessible by:

* Free_User

---

#### Purge AI Cache

```http
DELETE /api/ai/purge-cache
```

Accessible by:

* Admin

Not Accessible by:

* Premium_User
* Free_User

---

## Security Measures

### Password Security

Passwords are hashed using bcrypt before being stored in the database.

Example:

```javascript
bcrypt.hash(password, 12);
```

Passwords are never stored in plaintext.

---

### Environment Variables

Sensitive information is stored in environment variables.

Example:

```env
PORT=5000

MONGO_URI=mongodb://127.0.0.1:27017/aigenius

JWT_SECRET=your_jwt_secret

JWT_REFRESH_SECRET=your_refresh_secret

ACCESS_TOKEN_EXPIRES=15m

REFRESH_TOKEN_EXPIRES=7d
```

---

### Secure Cookies

Refresh Tokens are stored using secure cookie settings:

```javascript
{
  httpOnly: true,
  secure: true,
  sameSite: "strict"
}
```

---

## Installation

### Clone Repository

```bash
git clone <repository-url>
```

### Navigate to Project Directory

```bash
cd AI-Genius
```

### Install Dependencies

```bash
npm install
```

### Configure Environment Variables

Create a `.env` file and add the required variables.

### Run Application

Development Mode:

```bash
npm run dev
```

Production Mode:

```bash
npm start
```

---

## Testing

The complete authentication workflow was tested using Postman / Thunder Client.

Test scenarios include:

### Scenario 1

Successful Login

* User logs in.
* Receives Access Token.
* Receives Refresh Token cookie.

### Scenario 2

Access Protected Route

* Valid Access Token.
* Resource returned successfully.

### Scenario 3

Unauthorized Access

* Missing or invalid token.
* Returns 401 Unauthorized.

### Scenario 4

Role Restriction

* Free_User attempts Premium endpoint.
* Returns 403 Forbidden.

### Scenario 5

Token Refresh

* Access Token expires.
* Refresh endpoint issues a new Access Token.

### Scenario 6

Admin Authorization

* Premium_User attempts Admin-only endpoint.
* Returns 403 Forbidden.

---

## Sample User Roles

### Admin

Permissions:

* Access free model.
* Access premium model.
* Purge AI cache.

### Premium_User

Permissions:

* Access free model.
* Access premium model.

Restrictions:

* Cannot purge cache.

### Free_User

Permissions:

* Access free model.

Restrictions:

* Cannot access premium model.
* Cannot purge cache.

---

## Future Enhancements

* User Registration Endpoint
* Email Verification
* Password Reset Functionality
* Refresh Token Rotation
* Account Lockout Protection
* Multi-Factor Authentication (MFA)
* API Rate Limiting
* Logging and Monitoring

---

## Learning Outcomes

Through this project, the following concepts were implemented and understood:

* JWT Authentication
* Refresh Token Mechanism
* Stateless Authentication
* Role-Based Access Control (RBAC)
* Password Hashing with bcrypt
* Express Middleware
* MongoDB Integration
* Secure Cookie Management
* Environment Variable Management
* REST API Security Best Practices

---

## Author

Name: _Saleha Zahid_____________________

Registration Number: _231209_________________________

Course: Web Engineering and Artificial Intelligence

Assignment: Assignment 03 – Authentication & Authorization System using JWT and RBAC
