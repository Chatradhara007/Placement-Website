# Placement Dashboard

A modern, role-based placement management platform built for streamlining campus recruitment workflows. The project combines a React frontend, a FastAPI backend, and MongoDB persistence to provide a single workspace for administrators, faculty members, and students.

The application is designed to make placement operations easier to manage end-to-end. It helps teams track companies, drives, offers, student records, reports, notifications, and administrative settings while also giving students a personalized dashboard experience and an in-app placement chatbot.

## What This Project Does

This platform acts as a centralized placement office dashboard. Instead of juggling spreadsheets, shared folders, and manual follow-ups, users can work through a single interface that supports:

- secure login and role-based access control
- placement analytics and reports
- company and drive tracking
- offer submission and offer review workflows
- student profile management
- admin user management and settings
- notification and batch/branch configuration
- a student-facing chatbot for placement assistance

## Key Highlights

- Role-aware experience for Admin, Faculty, and Student users
- JWT-based authentication with session restoration
- Dedicated report pages for students, companies, branches, batches, and leaderboards
- Company and offer management with detail views
- Student profile updates with profile photo uploads
- Admin tools for managing users and application settings
- Backend APIs built with FastAPI and MongoDB
- Frontend built with React, React Router, Zustand, Tailwind CSS, and Vite

## Project Structure

```mermaid
flowchart LR
	A[React Frontend] --> B[FastAPI Backend]
	B --> C[(MongoDB)]
	A --> D[Placement Chatbot]
	B --> E[Static Uploads]
```

### Frontend

The frontend lives in the [frontend](frontend) folder and is built with React and Vite. It provides the UI for all major user journeys, including the dashboard, reports, login flow, profile page, company listings, offer pages, and admin tools.

The app uses:

- React for component-based UI development
- React Router for page navigation
- Zustand for lightweight state management
- Axios for API communication
- Tailwind CSS for styling
- Recharts for visual analytics
- React Hook Form, Zod, and Resolver utilities for form handling and validation

### Backend

The backend lives in the [backend](backend) folder and exposes the API layer through FastAPI. It handles authentication, data access, reporting, file uploads, settings, and all placement-related business logic.

The backend uses:

- FastAPI for API routing and request handling
- MongoDB through PyMongo for persistence
- python-jose for JWT token creation and verification
- bcrypt for password hashing
- python-dotenv for environment configuration
- python-multipart for upload handling

## Core User Roles

### Admin

Admins manage the platform at the highest level. They can view reports, manage users, configure settings, and oversee placement data across the system.

### Faculty

Faculty users focus on monitoring placement progress, reviewing reports, and tracking students, companies, and batches from an academic and administrative perspective.

### Student

Students can view their placement information, update profile details, submit offers, and use the chatbot for placement-related guidance.

## Main Features

### Dashboard

The dashboard provides a central overview of placement activity, making it easy to monitor current progress and quickly reach the most important modules.

### Reports and Analytics

The reporting section is built for decision-making. It includes:

- leaderboard views
- student reports
- company reports
- branch reports
- batch reports

These reports help teams understand trends, compare performance, and identify placement outcomes across cohorts.

### Company and Offer Management

Users can browse companies, inspect company details, review offers, and move through offer-related workflows without leaving the platform.

### Offer Submission

Students can submit offer information through a dedicated flow, making it easier to capture and centralize placement outcomes.

### Profile Management

Students can update their profile information, including profile photo uploads. Uploaded files are served from the backend through a static upload route.

### Authentication and Security

The application uses JWT-based authentication with role checks to protect routes and restrict access to sensitive views.

### Admin Controls

The admin area includes user management and settings pages so administrators can manage platform behavior and user access.

### Chatbot Support

A placement chatbot is available for student users, giving them a quick way to ask placement-related questions inside the application.

## Backend API Overview

The backend includes route groups for:

- authentication
- companies
- drives
- students
- branches
- batches
- users
- offers
- notifications
- settings
- statistics and reporting

The API is mounted alongside a static uploads directory so profile images and other uploaded files can be served directly.

## Frontend Pages

The frontend includes pages for:

- login
- dashboard
- company list and company detail
- offer list and offer detail
- submit offer
- profile
- leaderboard and reports
- admin user management
- admin settings
- placement chatbot

## Installation

### Prerequisites

- Python 3.10 or later
- Node.js 18 or later
- MongoDB connection string

### Backend Setup

From the project root:

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

### Frontend Setup

From the project root:

```bash
cd frontend
npm install
npm run dev
```

## Environment Configuration

The backend expects database and auth-related configuration through environment variables or local settings. If you want to use a custom MongoDB connection, define it in your environment before starting the backend.

## Scripts

### Frontend

- `npm run dev` starts the Vite development server
- `npm run build` creates a production build
- `npm run lint` checks code quality
- `npm run preview` previews the production build locally

## Suggested Workflow

1. Start MongoDB or point the backend at a valid MongoDB Atlas connection.
2. Start the FastAPI backend.
3. Start the React frontend.
4. Log in using the appropriate user role.
5. Navigate through reports, companies, offers, and profile tools.

## Why This Project Stands Out

This is more than a basic dashboard. It is a structured placement operations platform that combines data management, reporting, access control, uploads, and user-specific workflows into one system. The result is a cleaner operational experience for placement teams and a more guided experience for students.

## Notes

- The backend currently serves uploaded profile files from the uploads directory.
- Route access is role-aware, so some pages are available only to Admin or Faculty users.
- The current project layout separates frontend and backend concerns cleanly, which makes it easier to maintain and extend.
