# Lab 17.2 — Backend (Authentication + Protected Routes)

This is the backend for **Lab 17.2 – Split Deployment**, built using **Node.js, Express, MongoDB, and JWT Authentication**.  
It handles user registration, login, profile access, and user updates with secure token‑based authentication.

---

## 🚀 Features

- User Registration  
- User Login  
- JWT Token Generation  
- Protected Routes using Middleware  
- Get User Profile  
- Update User Details  
- MongoDB Atlas Integration  
- CORS Enabled for Frontend  
- Ready for Render Deployment  

---

## 📁 Project Structure

```
backend/
│── models/
│     └── User.js
│── routes/
│     └── authRoutes.js
│── middleware/
│     └── authMiddleware.js
│── server.js
│── package.json
│── .env  (not pushed to GitHub)
```

---

## 🔧 Technologies Used

- Node.js  
- Express.js  
- MongoDB + Mongoose  
- JSON Web Token (JWT)  
- bcryptjs  
- CORS  
- dotenv  

---

## 🔑 Environment Variables

Create a `.env` file in the backend folder:

```
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
CLIENT_ORIGIN=http://localhost:5173
```

⚠️ **Never push `.env` to GitHub.**

---

## ▶️ Running the Backend Locally

Install dependencies:

```
npm install
```

Start the server:

```
npm start
```

If everything is correct, you should see:

```
Server running on port 5000
MongoDB connected
```

---

## 🔗 API Endpoints

### **1️⃣ Register User**
**POST** `/api/auth/register`

Body:
```json
{
  "name": "Preeti",
  "email": "preeti@test.com",
  "password": "123456"
}
```

---

### **2️⃣ Login User**
**POST** `/api/auth/login`

Returns:
- JWT Token  
- User Info  

---

### **3️⃣ Get Profile (Protected)**
**GET** `/api/auth/profile`

Header:
```
Authorization: Bearer <token>
```

---

### **4️⃣ Update User (Protected)**
**PUT** `/api/auth/update`

Body (any field optional):
```json
{
  "name": "Updated Name",
  "email": "updated@test.com",
  "password": "newpassword"
}
```

---

## 🌐 Deployment (Render)

- Create a new **Web Service**
- Root Directory → `backend`
- Build Command → `npm install`
- Start Command → `npm start`
- Add environment variables in Render dashboard

---

## ✔️ Status

Backend is fully functional and ready for deployment & frontend integration.

---

## ✨ Author

**Preeti Sawant**  
Lab 17.2 — Split Deployment  
