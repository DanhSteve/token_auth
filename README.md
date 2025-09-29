# Token Authentication (JWT)

Demo project for authentication system using JSON Web Token (JWT) for Node.js/Express applications.

## Overview

This project demonstrates how to implement JWT authentication using:
- **JWT (JSON Web Token)**: Token-based authentication
- **bcryptjs**: Password encryption
- **Express**: Web framework
- **Mongoose**: ODM for MongoDB
- **Stateless Authentication**: No need for server-side sessions

## Features

- ✅ Account registration with hashed passwords
- ✅ Login and receive JWT token
- ✅ Stateless authentication (no session needed)
- ✅ Protected routes with JWT verification
- ✅ Token expires after 1 hour
- ✅ Bearer token in Authorization header

## Installation

```bash
npm install
```

## Dependencies

* **express**
* **mongoose**
* **jsonwebtoken**
* **bcryptjs**
* **body-parser**

---

## Usage

### Prerequisites

Ensure MongoDB is running on `mongodb://127.0.0.1:27017`

### Run the application

```bash
node app.js
```

Server will run on `http://localhost:3000`

---

## API Endpoints & Test (LAB requirements)

### 1. Registration - `POST /api/auth/register`

Create new account.

**Request body (JSON):**

```json
{
  "username": "testuser",
  "email": "test@example.com",
  "password": "password123"
}
```

**Response:**

```json
{
  "message": "User registered successfully!"
}
```

**HINT:**

* User model requires **username** and **email** (unique).
* After registration, check in MongoDB:

```bash
mongosh
use tokenAuthApp
db.users.find().pretty()
```

📸 

* ![jwt_register](./public/results/jwt_register.png)
 — Postman response after registration.
* ![jwt_register_db](./public/results/jwt_register_db.png)
 — MongoDB showing user with hashed password.

---

### 2. Login - `POST /api/auth/login`

Authenticate and receive JWT token.

**Request body (JSON):**

```json
{
  "email": "test@example.com",
  "password": "password123"
}
```

**Response:**

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**HINT:**

* Token is signed with `secretKey`, expires after **1 hour**.
* Payload contains `{ id: user._id }`.
* Copy token to test on protected routes.

📸 

* ![jwt_login](./public/results/jwt_login.png)
 — Postman response with JWT token.

---

### 3. View Profile - `GET /api/auth/profile` (Protected)

Access user information (requires JWT token).

**Headers:**

```
Authorization: Bearer <your-jwt-token>
```

**Response (valid token):**

```json
{
  "_id": "user_id",
  "username": "testuser",
  "email": "test@example.com"
}
```

**Response (no token):**

```json
{ "error": "Access denied" }
```

**Response (invalid token):**

```json
{ "error": "Invalid token" }
```

**HINT Postman:**

* **Authorization** tab → select **Bearer Token** → paste token.
* Or **Headers** tab → add:

  ```
  Key: Authorization
  Value: Bearer <your-jwt-token>
  ```

📸 

* ![jwt_profile_success](./public/results/jwt_profile_success.png)
 — Profile with valid token.
* ![jwt_profile_unauthorized](./public/results/jwt_profile_unauthorized.png)
 — Response when no token provided.

---

## JWT Authentication Flow

### 1. Token Generation (Login)

```javascript
const token = jwt.sign(
  { id: user._id },      // Payload
  'secretKey',           // Secret key
  { expiresIn: '1h' }    // Expire
);
```

### 2. Token Verification (Middleware)

```javascript
function authMiddleware(req, res, next) {
  const token = req.header('Authorization')?.replace('Bearer ', '');
  if (!token) return res.status(401).json({ error: 'Access denied' });

  try {
    const verified = jwt.verify(token, 'secretKey');
    req.user = verified; 
    next();
  } catch {
    res.status(400).json({ error: 'Invalid token' });
  }
}
```

---

## Operation Flow

1. **Registration** → Hash password → Save user to MongoDB
2. **Login** → Verify credentials → Generate JWT → Return token
3. **Protected Request** → Extract token → Verify token → Allow access
4. **Logout not needed** → Token expires automatically or client deletes it

---

## Directory Structure

```
token_auth/
├── app.js                    # Entry point
├── package.json             # Dependencies
├── models/
│   └── User.js              # User model (hash password with bcrypt)
├── routes/
│   └── auth.js              # Auth routes with JWT logic
└── README.md               # This file
```

---

## Comparison with Other Methods

| Feature         | JWT Token | Cookie Session | Passport Local |
| --------------- | --------- | -------------- | -------------- |
| Stateless       | ✅         | ❌              | ❌              |
| Scalability     | ✅         | ⚠️             | ⚠️             |
| Server Storage  | ❌         | ✅              | ✅              |
| Auto Logout     | ⚠️ Expire | ✅              | ✅              |
| Revoke Token    | ❌ Hard     | ✅ Easy         | ✅ Easy         |
| Mobile Friendly | ✅         | ⚠️             | ⚠️             |
| Complexity      | ⚠️ Medium | ⚠️ Medium      | ⚠️ High        |

---

## JWT Advantages

* ✅ **Stateless**: No server session needed
* ✅ **Scalable**: Supports horizontal scaling
* ✅ **Mobile-friendly**: Suitable for mobile apps
* ✅ **Cross-domain**: No CORS cookie issues
* ✅ **Self-contained**: Token contains user information

## JWT Disadvantages

* ❌ **Hard to revoke**: Difficult to revoke token before expiration
* ❌ **Token size**: Larger than session ID
* ❌ **Security**: If leaked, hard to block immediately
* ❌ **No auto logout**: Client must handle expiration

---

## Author: Do Cong Danh