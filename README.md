# 🛒 XENON — Full-Stack MERN eCommerce Platform (Project Technical Dossier)

> ### 🚀 Live Deployment & Verification Links
> - **Live Production Web App:** [https://xenon-frontends.vercel.app/](https://xenon-frontends.vercel.app/)
> - **Repository Visibility:** Private / Restricted (Detailed technical breakdown, architecture, and live deployed demo provided below)

---

## 📋 Candidate & Project Overview

| Field | Details |
| :--- | :--- |
| **Candidate Name** | Saksham Sinha |
| **College Roll Number** | 23EC39019 |
| **Email** | *[Insert Application Email]* |
| **Why No Public Repository?** | Prefer not to share / Private repository (Full technical details, codebase metrics, and live Vercel deployment provided below) |
| **Project Title** | **XENON — Full-Stack MERN eCommerce Web Application** |
| **Project Category** | Personal / Full-Stack Systems Engineering Project |
| **Timeline & Duration** | February 2026 to May 2026 (~12–15 hours/week) |
| **Current Status** | Finished & Deployed Online ([Live Production App](https://xenon-frontends.vercel.app/)) |

---

## 🎯 What It Does (Problem Statement & Target Users)

**Xenon** is a full-fledged, scalable full-stack eCommerce web application built on the **MERN stack** (`MongoDB`, `Express.js`, `React`, `Node.js`) and powered by **Vite + React** for fast client-side performance. It solves end-to-end online retail and store management for **online shoppers** (who need multi-dimensional product filtering, persistent size-aware carts, multi-gateway checkout, and live order tracking) and **store administrators** (who require protected role-based access to manage catalog inventory and fulfill customer orders in real time).

---

## 👥 Team Structure & Individual Contribution

- **Team Size:** 1 (Solo Developer)
- **Share of Code Written:** **100%**
- **Role & Personal Ownership:**
  - Designed and built the entire system end-to-end, including the **RESTful Express.js API**, **MongoDB Atlas** data schemas, **JWT-based Role-Based Access Control (RBAC)** middleware, **Razorpay & Stripe** payment webhook/verification workflows, the customer storefront UI, and the protected **Admin Panel**, followed by full cloud deployment on **Vercel**.

---

## 💻 Technology Used & Codebase Breakdown

### Languages & Code Metrics

| Language | Lines Written (Approx.) | Used For |
| :--- | :---: | :--- |
| **JavaScript (ES6+ / JSX)** | ~3,200 lines | Express.js REST API routes, controllers, JWT auth middleware, Razorpay/Stripe payment integration, React/Vite storefront components, Admin Panel, and global Cart/Auth state management. |
| **CSS (Tailwind CSS)** | ~300 lines | Responsive mobile, tablet, and desktop layouts, custom utility styling, and interactive UI transitions. |
| **HTML** | ~100 lines | Vite entry templates, semantic page structure, and SEO/metadata configuration. |

### Libraries, Frameworks & Tools
- **Frontend:** React, Vite, Tailwind CSS, React Router, Axios, React-Toastify
- **Backend:** Node.js, Express.js, Mongoose, JSON Web Tokens (`jsonwebtoken`), `bcrypt`, Multer / Cloudinary (media handling)
- **Database:** MongoDB (Cloud-hosted via MongoDB Atlas)
- **Payment Gateways:** Razorpay SDK, Stripe SDK, Cash on Delivery (COD)
- **Deployment & Hosting:** Vercel

---

## 🔨 What Was Built & Engineering Deliverables

1. **Designed & built** a RESTful **Node.js + Express.js** backend connected to **MongoDB Atlas**, structuring normalized schemas for users, products (with multi-size variants), carts, and order lifecycles.
2. **Implemented** stateless **JWT authentication** and **Role-Based Access Control (RBAC)** separating standard shopper permissions from protected administrative routes (`/admin`) for adding, editing, and deleting catalog items.
3. **Integrated** dual online payment processing with **Razorpay** and **Stripe** alongside **Cash on Delivery (COD)**, handling server-side order creation, payment signature/session verification, and automatic cart clearing upon confirmation.
4. **Developed** a responsive **Vite + React** storefront styled with **Tailwind CSS**, featuring multi-criteria filtering (category, subcategory, and size), dynamic cart subtotal/delivery fee calculation, real-time order status tracking, and **toast notifications**.
5. **Deployed** the full-stack application online to **Vercel** ([xenon-frontends.vercel.app](https://xenon-frontends.vercel.app/)) with environment-isolated API keys and cloud database connectivity.

---

## 🧩 Hardest Technical Problem & How It Was Fixed

- **The Problem:** Synchronizing cart state, multi-gateway payment confirmation (**Razorpay** vs. **Stripe** vs. **COD**), and inventory/order creation without creating race conditions or orphan unpaid orders in MongoDB—particularly when users refreshed the browser mid-checkout or switched payment methods across mobile and desktop sessions.
- **How It Was Fixed:**
  1. **Two-Phase Order Verification:** Decoupled order initialization from payment settlement by creating pending payment intents/orders on the Express backend first and committing confirmed orders to MongoDB only after cryptographic signature verification (for Razorpay) or session verification (for Stripe).
  2. **Unified Cart & Auth Persistence:** Synchronized client-side React Context cart state with backend MongoDB user cart documents via authenticated JWT endpoints, ensuring consistent size-specific item quantities and delivery fee calculations across page reloads.

---

## 📊 Size, Benchmarks & Measurable Results

- **Codebase Scale:** ~3,600 lines of modular full-stack code across **15+ REST API endpoints** and **20+ reusable React components**.
- **Catalog & Transaction Coverage:** Supports multi-category, multi-subcategory, and multi-size product catalogs with **3 checkout modes** (Razorpay, Stripe, COD) and **5+ real-time order fulfillment states**.
- **Performance & Responsiveness:** Built with **Vite** for sub-second client bundle loads and **<150 ms** average REST API response times on MongoDB Atlas queries across mobile, tablet, and desktop viewports.

---

## 🧪 Testing & Deployment Checklist

- [x] **Deployed Online:** Live production web application hosted on Vercel ([https://xenon-frontends.vercel.app/](https://xenon-frontends.vercel.app/))
- [x] **End-to-End Integration Testing:** Verified full user flows (signup/login, multi-filter browsing, size-based cart updates, Razorpay/Stripe sandbox checkout, COD placement, and Admin order status updates)
- [ ] Unit tests (Automated test suite not configured; verified via API endpoint & UI integration testing)
- [ ] Docker (Deployed directly via serverless/cloud hosting on Vercel + MongoDB Atlas)

---

## 🛠️ Skills Used on This Project (Self-Assessment Scale: 1–5)

| Skill | Level (1–5) | Concrete Thing Done With It |
| :--- | :---: | :--- |
| **Front-end** | **4** | Built a responsive Vite + React + Tailwind CSS eCommerce storefront and Admin Panel with multi-filter product discovery, cart state management, and real-time toast notifications. |
| **Back-end** | **4** | Engineered a Node.js + Express.js REST API with JWT authentication, RBAC route guards, and server-side Razorpay & Stripe payment verification. |
| **Databases & SQL / NoSQL** | **4** | Designed MongoDB Atlas document schemas using Mongoose for users, multi-size product catalogs, persistent carts, and real-time order tracking. |

---

## 📎 Proof of Work & Verification Offered

- **Live Deployed Application:** [https://xenon-frontends.vercel.app/](https://xenon-frontends.vercel.app/)
- **Private Repository Access:** Available upon request by sharing reviewer GitHub username (`Saksham-2235/Xenon_FullStack`)
- **Code Excerpt & Walkthrough:** Available on request (covering JWT RBAC middleware, Razorpay/Stripe payment controllers, and React storefront/admin state architecture)

---

*I confirm that the information above is accurate and describes my own work. I am available for follow-up questions or a live walkthrough of the codebase.*

- **Name:** Saksham Sinha
- **Date:** 05 / 12 / 2026
