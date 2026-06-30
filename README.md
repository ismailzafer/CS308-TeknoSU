# Online Store — Full-Stack E-Commerce Platform

A full-stack e-commerce web application built with the **MERN stack** (MongoDB, Express, React, Node.js). Originally developed as a university course project (CS308), it implements a complete online store with customer-facing shopping features and a role-based admin back office for product, order, refund, and review management.

## Features

### Customer
- User registration and login with JWT-based authentication and bcrypt password hashing
- Product catalog with categories, search, and product detail pages
- Shopping cart and wishlist
- Checkout flow with shipping address and order placement
- Order history with per-item delivery status tracking
- Refund requests for delivered items
- Product ratings and reviews (moderated before becoming public)
- Automatic discount pricing on eligible products
- Order invoices generated as PDF and emailed to the customer

### Admin / Back Office
Access is controlled via user roles (`customer`, `sales_manager`, `product_owner`):

- **Product management** — add/remove products and categories, update stock quantity
- **Pricing & discounts** — set product prices and discount percentages
- **Order administration** — view all orders, update order and per-product delivery status, cancel orders (with automatic stock restoration)
- **Delivery list** — track and update shipment status across orders
- **Refund management** — review, approve, or decline customer refund requests (approved refunds automatically restock inventory)
- **Review moderation** — approve or decline pending product reviews before they go live
- **Sales analytics** — revenue and profit/loss charts over a selectable date range (Chart.js)
- **Invoice lookup** — generate and view/download invoices for any order

## Tech Stack

**Backend:** Node.js, Express, MongoDB with Mongoose, JSON Web Tokens, bcrypt, Nodemailer, PDFKit
**Frontend:** React, React Router, Axios, Chart.js / react-chartjs-2, React Toastify
**Tooling:** Nodemon, Concurrently (run backend + frontend together)

## Project Structure

```
.
├── controllers/        # Auth controller (JWT login/signup logic)
├── model/               # Mongoose schemas (User, Product, Category, Order, Refund)
├── routes/               # Express route handlers (REST API)
├── invoices/            # Generated PDF invoices
├── frontend/             # React single-page application
│   └── src/
│       ├── components/  # Pages: customer-facing + admin views
│       └── App.js       # Routing and role-based route protection
└── index.js              # Express app entry point
```

## Getting Started

### Prerequisites
- Node.js (v18+ recommended)
- A MongoDB connection string (e.g. MongoDB Atlas)

### Installation

```bash
git clone <repo-url>
cd e-commerce-website-main
npm install
npm install --prefix frontend
```

### Environment Variables

Create a `.env` file in the project root (this file is git-ignored and must never be committed):

```env
DBURI=<your MongoDB connection string>
JWT_SECRET=<your JWT signing secret>
PORT=5000
EMAIL_USER=<gmail address used to send invoice emails>
EMAIL_PASS=<gmail app password>
```

### Running the App

Run backend and frontend together in development mode:

```bash
npm run dev
```

Or run them separately:

```bash
npm run backend    # Express API on http://localhost:5000
npm run frontend   # React dev server on http://localhost:3000
```

The React app proxies API requests to the backend at `http://localhost:5000`.

## User Roles

| Role | Access |
|---|---|
| `customer` | Default role — browsing, cart, wishlist, checkout, order history, refund requests |
| `product_owner` | Product/category/inventory management, review moderation, delivery tracking |
| `sales_manager` | Pricing, discounts, order administration, refund approval, sales analytics |

## License

This project was developed for educational purposes as part of a university course (CS308).
