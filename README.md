# 🏨 Home Crest SaaS PMS

A **cloud-based multi-tenant Property Management System (PMS)** designed for managing multiple hotels under one centralized SaaS platform.

---

## 🌐 Overview

Home Crest SaaS PMS is built as a **Software-as-a-Service (SaaS)** solution for the hospitality industry.

Instead of a single-hotel system, this platform allows **multiple hotels to operate independently** while sharing the same core infrastructure.

Each hotel has isolated data using a unique `hotel_id`, ensuring security and separation of operations.

---

## 🧠 Core Concept

- One platform → Multiple hotels
- Each hotel = independent system instance
- Shared backend, isolated data
- Cloud-based access (anywhere, anytime)

---

## 🏗 Architecture
CLOUD SAAS PLATFORM │ ┌──────┼─────────┐ │      │         │ Hotel A Hotel B  Hotel C │      │         │ PMS     PMS       PMS
- Multi-tenant architecture
- Centralized API backend
- Role-based access control
- Secure data isolation per hotel

---

## 🏨 Features (Per Hotel)

- Room Management (status, pricing, availability)
- Reservation System (check-in / check-out)
- Guest Management
- Billing & Payment Tracking
- Staff Roles (Admin, Receptionist, Staff)
- Reports & Analytics Dashboard

---

## 🌍 SaaS Owner Dashboard

System owner can manage:

- Total registered hotels
- Subscription status per hotel
- Revenue analytics
- System usage monitoring
- Client management

---

## 💰 Business Model

**Software-as-a-Service (SaaS)**

- Monthly subscription per hotel
- Setup / onboarding fee
- Premium add-ons:
  - Online booking system
  - Payment gateway integration
  - Advanced analytics dashboard

---

## ⚙️ Tech Stack (Planned)

- Frontend: React / HTML / Tailwind CSS
- Backend: Node.js / Express
- Database: MySQL / PostgreSQL
- Authentication: JWT + Role-based Access
- Hosting: Cloud (Render / AWS / Vercel)

---

## 🔐 Multi-Tenant Logic

Each record is linked to a `hotel_id`:

- Ensures data isolation
- Prevents cross-hotel data access
- Enables scalable SaaS structure

---

## 🚀 Vision

To evolve into a **full-scale hospitality SaaS platform** serving multiple hotels locally and expanding into regional and global markets.

---

## 📌 Status

🚧 Currently in MVP Development Phase  
✔ Core architecture design  
✔ Database schema planning  
⏳ Backend API development (next step)

---

## 🧑‍💻 Author

Built as a SaaS startup concept for scalable hotel management systems.

---
