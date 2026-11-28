# GymFit — Gym Management Web Application

A full-stack **MERN (MongoDB, Express.js, React.js, Node.js)** application designed to simplify gym management. GymFit provides a platform for managing memberships, workout routines, and fitness progress with role-based access for Members, Trainers, and Admins.

**Live Demo:** [GymFit Web App](https://frontend-six-iota-82.vercel.app/dashboard)  
**Backend API:** [GymFit API](https://gymfit-api-a4o3.onrender.com/)

> **Note:** The backend API is hosted on Render's free tier and may go to sleep after 15 minutes of inactivity. The first request after inactivity may take up to approximately 50 seconds to respond.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Application Architecture](#application-architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [API Reference](#api-reference)
- [Data Models](#data-models)
- [Deployment](#deployment)

---

## Features

### Member

- Secure registration and login.
- Browse available membership plans and subscribe.
- View workout routines assigned by trainers.
- Log workouts with weight lifted, body weight, and personal notes.
- Track fitness progress through personalized reports.

### Trainer

- View and manage the list of gym members.
- Create workout routines with titles, exercises, sets, and repetitions.
- Assign workout routines to individual members.

### Admin

- Create and manage membership plans with duration and pricing.
- View revenue reports across subscriptions.
- Track subscriptions that are approaching their expiration dates.
- Assign workout routines to members.

### Platform & Security

- JWT-based authentication with short-lived access tokens (15 minutes) and refresh tokens (7 days).
- Secure password hashing using bcryptjs.
- Role-based authorization middleware for protected API routes.
- Role-based protected frontend routes.
- Centralized backend error handling.
- RESTful API architecture.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, React Router 7, Vite |
| Backend | Node.js, Express 5 |
| Database | MongoDB, Mongoose |
| Authentication | JSON Web Tokens (JWT), bcryptjs |
| Deployment | Vercel (Frontend), Render (Backend) |
| Database Hosting | MongoDB Atlas |

---

## Application Architecture

GymFit follows a client-server architecture with separate frontend and backend applications.

```text
                 ┌──────────────────────┐
                 │      Users           │
                 │ Members / Trainers   │
                 │       Admins         │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │   React Frontend     │
                 │  React Router + Vite │
                 │      (Vercel)        │
                 └──────────┬───────────┘
                            │
                       REST API
                            │
                            ▼
                 ┌──────────────────────┐
                 │   Express Backend    │
                 │   Node.js + JWT      │
                 │      (Render)        │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │    MongoDB Atlas     │
                 │     Database         │
                 └──────────────────────┘
