<div align="center">

# 🥗 EatHealthy — Health & Nutrition Management System

**Modern health-tech web application built with React, Vite, TypeScript, Tailwind CSS, Firebase Authentication, Firestore, Recharts, and Framer Motion.**

![React](https://img.shields.io/badge/React-Vite-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-Frontend-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-Styling-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth_%26_Firestore-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-Animations-0055FF?style=for-the-badge&logo=framer&logoColor=white)

</div>

---

## Table of Contents
- [Overview](#overview)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Local Setup & Installation](#local-setup--installation)
- [Firebase Deployment & Security Rules](#firebase-deployment--security-rules)
- [Notes](#notes)

---

## Overview

**EatHealthy** is a responsive health and nutrition tracking web application designed with a modern glassmorphism interface, real-time authentication, automated user profile provisioning, and interactive data visualizations for calories, macronutrients, hydration, and weight trends.

---

## Key Features

- **Glassmorphism UI & Micro-Interactions:** Soft gradients, rounded cards, smooth number counters, loading skeletons, toast notifications, and fluid page transitions powered by Framer Motion.
- **Split-Screen Authentication:** Clean Login and Sign Up flows featuring floating labels, password visibility toggles, real-time input validation, password strength indicators, and password mismatch warnings.
- **Firebase Auth & Auto-Profile Creation:** Supports Email/Password sign-in and Google OAuth (secure popup), automatically initializing a user profile document in Cloud Firestore upon registration.
- **Interactive Health Dashboard:** Tracks daily hydration with animated indicators, calorie progress, macronutrient ring charts, historical weight trend charts, and AI-driven wellness insights.

---

## Tech Stack

| Layer / Category | Technologies |
| :--- | :--- |
| **Frontend Framework** | React, Vite, TypeScript |
| **Styling & Icons** | Tailwind CSS, CSS Variables, Lucide Icons |
| **Animations** | Framer Motion |
| **Data Visualization** | Recharts |
| **Backend & Auth** | Firebase Authentication (Email/Password & Google OAuth), Cloud Firestore |

---

## Project Structure

```text
eathealthy-health-nutrition-management-system/
├── src/
│   ├── pages/              # Login, Signup, and Dashboard views
│   ├── components/         # Reusable UI building blocks and charts
│   ├── context/            # Auth and Toast state providers
│   ├── lib/                # Firebase initialization and configuration
│   ├── data/               # Dashboard datasets and nutrition metrics
│   └── hooks/              # Custom hooks (including password strength helpers)
├── firestore.rules         # Firestore user profile access control rules
├── .firebaserc             # Firebase project configuration
├── .env.example            # Environment variable template
└── package.json            # Project scripts and dependencies
