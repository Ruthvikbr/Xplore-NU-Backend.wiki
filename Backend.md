# Xplore NU Backend Wiki

Welcome to the backend documentation for **Xplore NU**, the self-guided campus tour application for Northeastern University. This wiki will walk you through setup, architecture, APIs, and more.

---

## Overview

### Purpose of the Backend
The backend powers the core services of the app including authentication, event scheduling, and building tour data. It exposes secure REST APIs consumed by the Android frontend.

### Technology Stack
- **Node.js**: Server runtime
- **Express.js**: Web framework
- **MongoDB Atlas**: Cloud-hosted NoSQL database
- **Mongoose**: MongoDB ODM
- **JWT**: Authentication
- **Render.com**: Backend hosting

### Integration with Frontend
The Kotlin-based mobile frontend communicates with this backend via HTTP requests (JSON-based). JWT tokens are passed in headers for authentication.

---

## Setup / Installation

### 1. Clone the Repository
```bash
git clone https://github.com/<your-org>/xplore-nu-backend.git
cd xplore-nu-backend
```

### 2. Configure Environment Variables
Create a `.env` file using the `.env.example` template:
```
PORT=5000
MONGO_URI=your-mongodb-uri
JWT_SECRET=your-jwt-secret
EMAIL_USER=your-email@example.com
EMAIL_PASS=your-password
```

### 3. Install Dependencies
```bash
npm install
```

### 4. Start the Server
```bash
# For production
npm start

# For development with live reload
npm run dev
```

---

## API Overview

### Auth Routes (prefix: `/auth`)

| Endpoint | Method | Auth | Description |
|---------|--------|------|-------------|
| `/register` | POST | No | Register new user |
| `/login` | POST | No | Login user |
| `/logout` | POST | Yes | Logout user |
| `/forgot_password` | POST | No | Send OTP email |
| `/verify_otp` | POST | No | Verify OTP |
| `/resend_otp` | POST | No | Resend OTP |
| `/reset_password` | POST | No | Set new password |
| `/refreshtoken` | POST | Yes | Get new access token |
| `/users` | GET | No | Get all users (admin only) |

**Auth Header Required (for protected routes):**
```
Authorization: Bearer <your-access-token>
```

---

### Events API (prefix: `/event`)

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/` | POST | Yes (admin only) | Create event |
| `/upcoming` | GET | Yes | Get all upcoming events |
| `/:id` | GET | Yes | Get single event by ID |
| `/:id` | PUT | Yes (admin only) | Update event |

---

### Buildings/POI API (prefix: `/building`)

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/` | POST | Yes (admin only) | Create multiple buildings |
| `/pois` | GET | No | Get all POIs (excluding descriptions/images) |
| `/:id` | GET | Yes | Get building by MongoDB `_id` |

**Example Headers:**
```
Authorization: Bearer <JWT>
Content-Type: application/json
```

---

## Folder Structure

```bash
src/
├── config/                 # MongoDB connection setup
├── controllers/           # Business logic for each route
├── middleware/            # JWT and role middleware
├── models/                # Mongoose schemas (User, Event, Building)
├── routes/                # Express routers (auth, events, buildings)
├── utils/                 # Password hashing utilities
├── app.js                 # Express app configuration
└── server.js              # Server entry point
```

---

## Authentication & Roles

- **JWT Authentication**
  - Access token required in headers for protected routes
  - Refresh token strategy implemented

- **Roles**
  - `admin`: Can create/edit events and buildings
  - `student`: Can view tours and events
  - `visitor`: Can view tours only

Middleware validates JWT and role before allowing access to secured routes.

---

## Deployment

- **Platform**: [Render.com](https://render.com)
- **Environment variables** are securely set in Render dashboard

---

## 📄 Environment Variables

Listed in `.env.example`:
```env
PORT=
MONGO_URI=
JWT_SECRET=
EMAIL_USER=
EMAIL_PASS=
```

---