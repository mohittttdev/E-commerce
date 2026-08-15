#  E-Commerce Platform

A production-style **E-Commerce Web Application** built with **PHP, Laravel, MySQL, Blade, JavaScript, and Tailwind CSS**.

##  Features

*  JWT Authentication & Role-Based Authorization
*  User Account & Profile
*  Forgot / Reset / Change Password
*  Products & Categories
*  Search, Filter & Pagination
*  Cart & Buy Now
*  Payment Integration
*  Orders & Order Tracking
*  Inventory Management
*  Wishlist
*  Reviews & Ratings
*  Coupons & Discounts
*  Email Notifications
*  Invoice Generation
*  Admin Panel & Analytics
*  Queue, Scheduler & Caching
*  Responsive UI
*  REST API & API Documentation

##  Tech Stack

**Frontend:** Blade, HTML, CSS, JavaScript, Tailwind CSS
**Backend:** PHP, Laravel
**Database:** MySQL
**Authentication:** JWT
**Payment:** Razorpay
**Cache & Queue:** Redis, Laravel Queue
**Tools:** Git, GitHub, Postman, Swagger/OpenAPI

##  Admin Panel

* Dashboard & Analytics
* Product Management
* Category Management
* User Management
* Order Management
* Inventory Management
* Coupon Management
* Review Management

##  Order Flow

```text
Product
   ↓
Cart
   ↓
Checkout
   ↓
Payment
   ↓
Backend Verification
   ↓
Order Creation
   ↓
Inventory Update
   ↓
Invoice
```

##  Git Branch Strategy

```text
main
  ↑
develop
  ↑
feature/*
```

* `main` → Stable production-ready code
* `develop` → Development & feature integration
* `feature/*` → Individual feature development

### Example

```bash
git checkout -b feature/auth

git add .
git commit -m "feat: implement JWT authentication"

git push origin feature/auth
```

Features are developed in separate branches and merged into `develop` after testing. Stable releases are merged into `main`.

##  Installation

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
cd YOUR_REPOSITORY

composer install
npm install

cp .env.example .env
php artisan key:generate

php artisan migrate
npm run dev

php artisan serve
```

Configure database, JWT, mail, payment, and Redis credentials in `.env`.

>  Never commit `.env` or secret credentials to GitHub.

##  Project Goal

Built to demonstrate **real-world Laravel development**, including authentication, authorization, REST APIs, database relationships, payments, inventory, order management, background jobs, and business logic.

##  Author

**Mohit Sharma**
PHP / Laravel Developer

⭐ If you find this project useful, consider giving it a star.
