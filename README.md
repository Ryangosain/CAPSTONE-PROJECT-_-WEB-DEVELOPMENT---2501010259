GymFit — Gym Management Web Application

A full-stack MERN application for managing gym memberships, workout routines and progress tracking, with role-based access for members, trainers and admins.

Live demo: https://YOUR-APP.vercel.app
API: https://gymfit-api-a4o3.onrender.com

The API runs on Render's free tier and sleeps after 15 minutes of inactivity. The first request after an idle period can take up to ~50 seconds.

Table of Contents
Features
Tech Stack
Architecture
Project Structure
Getting Started
Environment Variables
API Reference
Data Models
Deployment
Author
Features
Member
Register and log in securely
Browse and subscribe to membership plans
View the routine assigned by a trainer
Log workouts with weight lifted, body weight and notes
View a personal progress report
Trainer
View the list of members
Create and assign workout routines (title, exercises, sets, reps)
Admin
Create membership plans (name, duration, price)
Revenue report across subscriptions
Report of subscriptions that are about to expire
Can also assign routines to members
Platform
JWT authentication with short-lived access tokens (15 min) and refresh tokens (7 days)
Passwords hashed with bcrypt
Role-based authorization middleware on protected routes
Protected client-side routes per role
Centralised error handling
Tech Stack
Layer	Technology
Frontend	React 19, React Router 7, Vite
Backend	Node.js, Express 5
Database	MongoDB with Mongoose
Auth	JSON Web Tokens, bcryptjs
Hosting	Vercel (frontend), Render (API), MongoDB Atlas (database)
Architecture
┌──────────────┐   HTTPS / JSON   ┌──────────────────┐        ┌───────────────┐
│  React (Vite)│ ───────────────► │  Express API     │ ─────► │ MongoDB Atlas │
│  Vercel      │ ◄─────────────── │  Render          │ ◄───── │               │
└──────────────┘   JWT in header  └──────────────────┘        └───────────────┘
Project Structure
.
├── backend/
│   ├── config/          # Database connection
│   ├── controllers/     # Route handlers (auth, plans, routines, workouts)
│   ├── middleware/      # Auth (protect / authorize) and error handling
│   ├── models/          # Mongoose schemas
│   ├── routes/          # Express routers
│   └── server.js        # App entry point
└── frontend/
    ├── public/
    └── src/
        ├── components/  # Navbar, ProtectedRoute
        ├── context/     # AuthContext
        ├── pages/       # Login, Register, Dashboard, Plans, ...
        ├── App.jsx      # Routes
        └── main.jsx
Getting Started
Prerequisites
Node.js 18 or later
npm
A MongoDB database (local, or a free cluster on MongoDB Atlas)
1. Clone the repository
bash
git clone https://github.com/ayushkjha363-rgb/WEB-DEV-CAPSTONE-2.git
cd WEB-DEV-CAPSTONE-2
2. Run the backend
bash
cd backend
npm install

Create backend/.env (see Environment Variables), then:

bash
npm run dev      # development with nodemon
# or
npm start        # production

The API starts at http://localhost:5000.

3. Run the frontend
bash
cd frontend
npm install

Create frontend/.env:

VITE_API_URL=http://localhost:5000
bash
npm run dev

The app starts at http://localhost:5173.

Environment Variables
Backend (backend/.env)
Variable	Description
MONGO_URI	MongoDB connection string
JWT_ACCESS_SECRET	Secret used to sign access tokens
JWT_REFRESH_SECRET	Secret used to sign refresh tokens
PORT	Server port (optional, defaults to 5000)
NODE_ENV	development or production
Frontend (frontend/.env)
Variable	Description
VITE_API_URL	Base URL of the backend, no trailing slash

.env files are git-ignored. Never commit real secrets or database credentials.

API Reference

All protected routes expect an Authorization: Bearer <accessToken> header.

Auth — /api/auth
Method	Endpoint	Access	Description
POST	/register	Public	Create an account
POST	/login	Public	Log in, receive tokens
POST	/refresh	Public	Get a new access token
Plans — /api/plans
Method	Endpoint	Access	Description
GET	/	Public	List all membership plans
POST	/	Admin	Create a plan
POST	/subscribe	Member	Subscribe to a plan
GET	/report/revenue	Admin	Revenue report
GET	/report/expiring	Admin	Subscriptions nearing expiry
Routines — /api/routines
Method	Endpoint	Access	Description
GET	/my-routine	Member	Get own assigned routine
GET	/members	Trainer, Admin	List members
POST	/	Trainer, Admin	Create and assign a routine
Workouts — /api/workouts
Method	Endpoint	Access	Description
POST	/	Member	Log a workout
GET	/progress	Member	Get progress report
Data Models
User — name, email (unique), password (hashed), role (member | trainer | admin)
Plan — name, durationInDays, price
Subscription — user, plan, startDate, expiryDate
Routine — member, trainer, title, exercises[] { name, sets, reps }
WorkoutLog — user, date, workout, weightKg, bodyWeightKg, notes
Deployment
Part	Service	Settings
Database	MongoDB Atlas	Free M0 cluster; allow network access from 0.0.0.0/0
Backend	Render	Root directory backend, build npm install, start npm start
Frontend	Vercel	Root directory frontend, preset Vite
Set MONGO_URI, JWT_ACCESS_SECRET, JWT_REFRESH_SECRET and NODE_ENV=production on Render.
Set VITE_API_URL to the Render service URL on Vercel, then redeploy (Vite reads it at build time).
frontend/vercel.json rewrites all routes to index.html so client-side routing works on refresh.
