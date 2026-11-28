# GymFit — Gym Management Web Application

A full-stack MERN application for managing gym memberships, workout routines, and progress tracking, with role-based access for members, trainers, and admins.

- **Live demo:** [[https://YOUR-APP.vercel.app](https://YOUR-APP.vercel.app](https://frontend-six-iota-82.vercel.app/dashboard)
- **API:** [[https://gymfit-api-a4o3.onrender.com](https://gymfit-api-a4o3.onrender.com](https://gymfit-api-a4o3.onrender.com/)

> **Note:** The API runs on Render's free tier and sleeps after 15 minutes of inactivity. The first request after an idle period can take up to ~50 seconds.

---

## Table of Contents
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [API Reference](#api-reference)
- [Data Models](#data-models)
- [Deployment](#deployment)

---

## Features

### Member
- Register and log in securely
- Browse and subscribe to membership plans
- View the routine assigned by a trainer
- Log workouts with weight lifted, body weight, and notes
- View a personal progress report

### Trainer
- View the list of members
- Create and assign workout routines (title, exercises, sets, reps)

### Admin
- Create membership plans (name, duration, price)
- Revenue report across subscriptions
- Report of subscriptions that are about to expire
- Can also assign routines to members

### Platform
- JWT authentication with short-lived access tokens (15 min) and refresh tokens (7 days)
- Passwords hashed with bcrypt
- Role-based authorization middleware on protected routes
- Protected client-side routes per role
- Centralised error handling

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | React 19, React Router 7, Vite |
| **Backend** | Node.js, Express 5 |
| **Database** | MongoDB with Mongoose |
| **Auth** | JSON Web Tokens, bcryptjs |
| **Hosting** | Vercel (frontend), Render (API), MongoDB Atlas (database) |

---

## Architecture
