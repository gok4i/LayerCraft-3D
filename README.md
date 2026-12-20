# LayerCraft 3D — Full-Stack 3D-Printed Products E-Commerce Platform

**Istanbul Topkapı University — Web Design and Programming Final Project (2026)**\
**Student:** Saffet Gökay Kadık (`23040102023`)\
**Repository:** https://github.com/gok4i/LayerCraft-3D

---

## Overview

**LayerCraft 3D** is a full-stack e-commerce web application built for browsing, purchasing, and managing 3D-printed products across five categories (*Figurines*, *Desk Organizers*, *Home Decor*, *Keychains*, and *Mechanical Parts*).

### Key Features

* **7-Layer Spring Boot Backend:** Clean separation across `entity`, `repository`, `dto`, `service`, `controller`, `security`, and `exception` packages.
* **Firebase Authentication & Dual-Layer RBAC:** Stateless Bearer ID token verification with `ROLE_ADMIN` and `ROLE_USER` separation; administrators are restricted from purchasing products at both the UI and API levels.
* **Shopping Cart & Simulated Checkout:** Persistent `localStorage` cart with live navbar counter, stock-capped quantity controls, and validated card checkout that atomically updates PostgreSQL inventory.
* **Date-Stamped Transaction History:** Authenticated customers can review all past orders with Order IDs, quantities, totals, and timestamps.
* **Interactive Product Q&A:** Customers submit questions on any product page; administrators reply from the dashboard and verified replies appear directly on the product page.
* **Three-Tab Admin Dashboard:** Dedicated tabs for **Add Products**, **Modify Stock Quantities** (with product deletion), and **User Messages** (with live pending-question badge).

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Front-end** | React, Vite, Material UI (MUI), React Router, Axios |
| **Back-end** | Java, Spring Boot 4.2.0, Spring Web, Spring Data JPA, Spring Security |
| **Database** | PostgreSQL 19 (`ecommdb`) |
| **Security** | Firebase Authentication & Firebase Admin SDK (`NetHttpTransport`) |

---

## Project Structure

```text
├── LayerCraft_3D_Project_Report.pdf
├── README.md
└── SourceCode/
    ├── backend/       # Spring Boot 7-layer REST API (includes application.properties)
    ├── frontend/      # React + Material UI application (run `npm install`)
    └── database/      # PostgreSQL backup (`ecommdb_backup.dump`)
```

---

## Setup & Running Locally

### 1. Database (PostgreSQL)

1. Create a database named `ecommdb` in PostgreSQL.
2. Restore the included backup file:

   ```bash
   pg_restore -U postgres -h localhost -p 5432 -d ecommdb SourceCode/database/ecommdb_backup.dump
   ```
3. Verify your PostgreSQL credentials in `SourceCode/backend/src/main/resources/application.properties`.

### 2. Backend (Spring Boot)

```bash
cd SourceCode/backend
./mvnw spring-boot:run
```

*(On Windows PowerShell: `.\mvnw.cmd spring-boot:run` — runs on `http://localhost:8080`.)*

### 3. Frontend (React + Vite)

```bash
cd SourceCode/frontend
npm install
npm run dev
```

*(Runs on `http://localhost:5173`.)*

---

## Roles & Access

* **Admin Account:** `admin@ecomm.com` — accesses the 3-tab **Admin Panel** (Add Products, Modify Stock & Delete, User Messages).
* **Customer Accounts:** Any other registered email receives `ROLE_USER` — can browse, add to cart, checkout, view **Transaction History**, and ask product questions.