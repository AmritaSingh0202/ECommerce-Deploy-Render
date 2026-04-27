# 🛒 E-Commerce Application

A full-stack e-commerce web application built with the **MERN Stack** (MongoDB, Express.js, React.js, Node.js), featuring secure authentication, product management, and a responsive UI.

🔗 **Live Demo:** [https://ecommerce-deploy-render-1-2twu.onrender.com](https://ecommerce-deploy-render-1-2twu.onrender.com)

---

## 📌 Table of Contents

- [About the Project](#about-the-project)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Folder Structure](#folder-structure)
- [Key Learnings](#key-learnings)
- [Author](#author)

---

## 📖 About the Project

This project is a production-ready e-commerce platform that simulates real-world shopping experiences. It covers the complete flow — from user registration and login to browsing products, managing a cart, and placing orders — all backed by a secure and scalable MERN architecture.

Built to demonstrate practical skills in full-stack development, REST API design, authentication, and database management.

---

## ✨ Features

- 🔐 **Secure Authentication** — JWT-based login & registration with password hashing (bcrypt)
- 🛍️ **Product Management** — Full CRUD operations for products (Create, Read, Update, Delete)
- 👤 **Role-Based Access Control** — Separate permissions for Admin and Customer roles
- 🛒 **Shopping Cart** — Add, update, and remove items with real-time state management
- 📦 **Order Management** — Place and track orders
- 📱 **Responsive UI** — Mobile-friendly design built with React.js and Tailwind CSS
- ⚡ **Optimised Performance** — Reduced unnecessary re-renders using React best practices
- 🔄 **RESTful APIs** — Clean and structured API endpoints for all operations

---

## 🛠️ Tech Stack

### Frontend
| Technology | Purpose |
|---|---|
| React.js | UI library |
| Vite | Build tool & dev server |
| Tailwind CSS | Styling & responsive design |
| React Router | Client-side navigation |
| Context API / State Management | Global state handling |

### Backend
| Technology | Purpose |
|---|---|
| Node.js | Runtime environment |
| Express.js | Web framework & REST APIs |
| JWT (jsonwebtoken) | Authentication & authorization |
| bcrypt | Password hashing |

### Database
| Technology | Purpose |
|---|---|
| MongoDB | NoSQL database |
| Mongoose | ODM for MongoDB |

### DevOps & Tools
| Technology | Purpose |
|---|---|
| Render | Cloud deployment |
| GitHub | Version control |
| Postman | API testing |

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:
- [Node.js](https://nodejs.org/) (v18+)
- [MongoDB](https://www.mongodb.com/) (local or Atlas)
- [Git](https://git-scm.com/)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/AmritaSingh0202/ECommerce-Deploy-Render
   cd E-Commerce-App
   ```

2. **Install backend dependencies**
   ```bash
   cd backend
   npm install
   ```

3. **Install frontend dependencies**
   ```bash
   cd ../frontend
   npm install
   ```

4. **Set up environment variables** (see below)

5. **Run the backend**
   ```bash
   cd backend
   npm run dev
   ```

6. **Run the frontend**
   ```bash
   cd frontend
   npm run dev
   ```

7. Open [http://localhost:5173](http://localhost:5173) in your browser.

---

## 🔑 Environment Variables

Create a `.env` file in the `/backend` directory and add the following:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
NODE_ENV=development
```

---

## 📁 Folder Structure

```
├── frontend/
│   ├── src/
│   │   ├── components/       # Reusable UI components
│   │   ├── pages/            # Page-level components
│   │   ├── context/          # Global state management
│   │   ├── utils/            # Helper functions
│   │   └── App.jsx
│   └── package.json
│
├── backend/
│   ├── controllers/          # Route handler logic
│   ├── models/               # Mongoose schemas
│   ├── routes/               # API route definitions
│   ├── middleware/           # Auth & error middleware
│   └── server.js
│
└── README.md
```

---

## 💡 Key Learnings

- Implementing secure **JWT authentication** with refresh token handling
- Designing **RESTful APIs** following best practices
- Managing **complex global state** in React without Redux
- Deploying a full-stack MERN app on **Render**
- Applying **role-based access control** patterns in a real application

---

## 👩‍💻 Author

**Amrita Singh**

- 📧 amrita.cse.singh@gmail.com
- 💼 [LinkedIn](https://www.linkedin.com/in/amrita-singh-3b754b25b/)
- 🐙 [GitHub](https://github.com/AmritaSingh0202)

---

> ⭐ If you found this project helpful or interesting, consider giving it a star on GitHub!
