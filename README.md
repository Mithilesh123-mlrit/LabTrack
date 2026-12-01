# 🔬 LabTrack – Laboratory Equipment & Resource Management System

LabTrack is a full-stack web application that helps colleges manage laboratory equipment, bookings, and equipment status in one simple dashboard. It replaces paper registers and scattered spreadsheets with a single, role-based system for students, lab assistants, and administrators.

🌐 **Live Demo:** [https://labtrack-3r44.onrender.com](https://labtrack-3r44.onrender.com)

> ⏳ The app is hosted on Render's free tier, so the first request after a period of inactivity may take 30–60 seconds while the server wakes up.

---

## 📌 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [How It Works](#-how-it-works)
- [User Roles](#-user-roles)
- [API Overview](#-api-overview)
- [Getting Started](#-getting-started)
- [Environment Variables](#-environment-variables)
- [Seeding the Database](#-seeding-the-database)
- [Deployment](#-deployment)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

---

## ✨ Features

- 📦 **Equipment Inventory** – Maintain a complete record of every instrument: ID, name, category, laboratory, quantity, status, purchase date, and notes.
- 🗓️ **Easy Booking** – Reserve equipment for a date and time slot and avoid clashes between lab sessions.
- 🔧 **Maintenance Status** – Equipment marked as *Under Maintenance* is automatically blocked from booking.
- 👥 **Role-Based Access** – Separate permissions for students, lab assistants, and administrators.
- 📊 **Live Dashboard** – See total, available, actively booked, and under-maintenance equipment at a glance.
- 🔔 **Status Updates** – Instantly know whether an item is available, in use, or under maintenance.
- 🔍 **Search & Filter** – Filter equipment by status and browse the inventory in a table view.
- 🔐 **Authentication** – Login-protected actions using middleware-based route protection.
- ✅ **Form Validation** – Required-field and quantity checks on the equipment form.

---

## 🛠 Tech Stack

| Layer | Technology |
| --- | --- |
| **Frontend** | HTML5, CSS3, JavaScript (AngularJS-style templating and controllers) |
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB (MongoDB Atlas), Mongoose |
| **Authentication** | Middleware-based auth (`middleware/auth.js`) |
| **Deployment** | Render (app), MongoDB Atlas (database) |

---

## 📁 Project Structure

```
LabTrack/
├── backend/
│   ├── config/
│   │   └── db.js              # MongoDB connection setup
│   ├── middleware/
│   │   └── auth.js            # Authentication / role-check middleware
│   ├── models/
│   │   ├── Booking.js         # Booking schema
│   │   ├── Equipment.js       # Equipment schema
│   │   └── User.js            # User schema
│   ├── routes/
│   │   ├── auth.js            # Register / login routes
│   │   ├── bookings.js        # Booking routes
│   │   ├── equipment.js       # Equipment CRUD routes
│   │   └── stats.js           # Dashboard statistics route
│   ├── .env                   # Environment variables (not committed)
│   ├── .gitignore
│   ├── package.json
│   ├── package-lock.json
│   ├── README.md
│   ├── seed.js                # Seeds sample equipment data
│   ├── seedUsers.js           # Seeds sample users
│   └── server.js              # Express app entry point
├── frontend/
│   ├── css/                   # Stylesheets
│   ├── js/                    # Client-side scripts
│   ├── index.html             # Home page, dashboard & equipment inventory
│   ├── bookings.html          # Bookings page
│   └── login.html             # Login page
└── README.md
```

---

## ⚙️ How It Works

1. **Find Equipment** – Search the inventory and check real-time availability.
2. **Book a Slot** – Pick a date and time, then submit a booking request.
3. **Use & Return** – Use the equipment, return it, and the record updates automatically.

Under the hood:

- The **frontend** pages call the Express REST API and render live data from MongoDB.
- The **backend** exposes routes for authentication, equipment, bookings, and statistics.
- **Mongoose models** (`User`, `Equipment`, `Booking`) define the data structure and validation.
- **Auth middleware** protects routes so only permitted roles can add, edit, or delete data.
- The **stats route** aggregates equipment and booking data for the dashboard cards.

---

## 👥 User Roles

| Role | Permissions |
| --- | --- |
| **Student** | View equipment, check availability, create and view own bookings |
| **Lab Assistant** | Everything a student can do, plus add, edit, and delete equipment and manage bookings |
| **Admin** | Full access to equipment, bookings, and users |

---

## 🔌 API Overview

Base URL: `/api`

| Route group | Purpose |
| --- | --- |
| `/api/auth` | User registration and login |
| `/api/equipment` | Create, read, update, and delete equipment |
| `/api/bookings` | Create and manage equipment bookings |
| `/api/stats` | Dashboard statistics (total, available, active bookings, maintenance) |

> Update this table with exact endpoints, methods, and request/response examples as the API evolves.

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v16 or later)
- [MongoDB](https://www.mongodb.com/) – a local instance or a free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster
- Git

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/Mithilesh123-mlrit/LabTrack.git
   cd LabTrack
   ```

2. **Install backend dependencies**

   ```bash
   cd backend
   npm install
   ```

3. **Configure environment variables**

   Create a `.env` file inside the `backend/` folder (see [Environment Variables](#-environment-variables)).

4. **Start the server**

   ```bash
   node server.js
   ```

5. **Open the app**

   Visit `http://localhost:5000` (or the port you configured) in your browser.

---

## 🔑 Environment Variables

Create a `backend/.env` file with the following:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

> ⚠️ Never commit your `.env` file. It is already listed in `.gitignore`.

---

## 🌱 Seeding the Database

Populate the database with sample data for testing:

```bash
cd backend

# Add sample equipment
node seed.js

# Add sample users (student, lab assistant, admin)
node seedUsers.js
```

---

## ☁️ Deployment

| Component | Platform |
| --- | --- |
| Application (frontend + backend) | [Render](https://render.com/) |
| Database | [MongoDB Atlas](https://www.mongodb.com/atlas) |

**Deploying on Render**

1. Push the project to GitHub.
2. Create a new **Web Service** on Render and connect the repository.
3. Set the **Root Directory** to `backend`.
4. Set the **Build Command** to `npm install` and the **Start Command** to `node server.js`.
5. Add the environment variables (`MONGO_URI`, `JWT_SECRET`, etc.) in the Render dashboard.
6. In MongoDB Atlas, allow Render's IP access under **Network Access**.

---

## 🔮 Future Improvements

- 📧 Email notifications for booking approvals and returns
- 📱 QR code scanning for quick equipment check-in and check-out
- 📅 Calendar view for bookings
- 🧾 Booking approval workflow and overdue reminders
- 📈 Usage analytics and downloadable reports
- 🛠️ Maintenance scheduling and service history per item

---

## 👨‍💻 Author

**Vutukuru Venkata Mithilesh**
B.Tech CSE (Data Science), MLR Institute of Technology, Hyderabad

- GitHub: [Mithilesh123-mlrit](https://github.com/Mithilesh123-mlrit)
- LinkedIn: [vutukuruvenkata-mithilesh119](https://www.linkedin.com/in/vutukuruvenkata-mithilesh119)

---

⭐ If you found this project useful, consider giving it a star!
