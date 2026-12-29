<div align="center">

  # 🛒 NovaMart — E-Commerce Shopping Experience

  <p align="center">
    <strong>A modern React e-commerce web application built with Vite, Redux Toolkit, and Tailwind CSS.</strong>
  </p>

  <p align="center">
    <img src="https://img.shields.io/badge/Vite-8.1-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
    <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
    <img src="https://img.shields.io/badge/Redux%20Toolkit-2.0-764ABC?style=for-the-badge&logo=redux&logoColor=white" alt="Redux Toolkit" />
    <img src="https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  </p>

  <br />

</div>

**Live demo:** https://novamart-blue-ten.vercel.app

---

## 📌 Table of Contents

- [🌟 Features Overview](#-features-overview)
- [📦 Product Catalog & Categories](#-product-catalog--categories)
- [🖼️ Image Handling](#️-image-handling)
- [🛠️ Tech Stack & Architecture](#️-tech-stack--architecture)
- [🚀 Quick Start & Installation](#-quick-start--installation)
- [📁 Directory Structure](#-directory-structure)
- [👨‍💻 Author / Connect](#-author--connect)

---

## 🌟 Features Overview

### 🛍️ User Experience & Storefront
- **🎨 Modern Responsive UI:** Built with Tailwind CSS, featuring glassmorphism badges, smooth animations, and clean cards.
- **🔎 Search & Filtering:** Filter the product catalog by category, search query, and price range.
- **🛒 Real-Time Cart Management:** Powered by Redux Toolkit for seamless cart items management, quantity controls, and live subtotal calculations.
- **⭐ Interactive Reviews & Ratings:** Customers can post star ratings and detailed product reviews stored per item.
- **📱 Fully Mobile Responsive:** Optimized grid layouts for Mobile, Tablet, and Desktop displays.

### 🛡️ Auth & Client Database
- **🔒 Async Client Storage Engine (`db.js`):** Asynchronous LocalStorage persistence layer simulating a real backend database.
- **🔐 User & Admin Authentication:** Instant Registration, Login, and Role-Based Route Protection (`ProtectedRoute.jsx`).
- **👤 Dedicated Admin Dashboard:** Admin controls to Add, Edit, or Delete product entries live with instant storage sync.

---

## 📦 Product Catalog & Categories

NovaMart ships with a seeded demo catalog across 10 categories:

| Category | Example Products |
| :--- | :--- |
| 💻 **Electronics** | Apple iPhone 15 Pro, RGB Mechanical Keyboard, 4K Smart TV, Multiport USB-C Hub |
| 👕 **Men's Fashion** | Classic Blue Denim Jacket, Black Leather Biker Jacket, Slim Fit Chino Pants |
| 👗 **Women's Fashion** | Floral Print Summer Dress, Oversized Knit Sweater, Brown Trench Coat |
| 👟 **Footwear** | Classic White Leather Sneakers, Formal Brown Oxford Shoes, Athletic Running Shoes |
| ⌚ **Watches & Jewelry** | Women Rose Gold Mesh Watch, Men Luxury Steel Chronograph, Fitness Tracker |
| 👜 **Bags & Luggage** | Hard Shell Travel Suitcase Trolley, Leather Laptop Backpack, Leather Wallet |
| 🍳 **Home & Kitchen** | Non-Stick Frying Pan Cookware, Stainless Electric Water Kettle, Espresso Machine |
| 💄 **Beauty & Care** | Hydrating Face Serum, Electric Salon Hair Dryer, Matte Liquid Lipstick |
| ⚽ **Sports & Fitness** | Non-Slip Yoga Mat, Cast Iron Dumbbells, Leather Match Football |
| 📚 **Books & Stationery** | Classic Brass Fountain Pen, Wooden Desk Organizer, Sketchbook Notebook |

---

## 🖼️ Image Handling

Product images are loaded through the Unsplash CDN with size and quality parameters, so cards request appropriately sized images instead of full-resolution originals:

- **CDN resizing:** image URLs are rewritten with `w=400` and `q=70` parameters for catalog cards.
- **Native lazy loading:** images use `loading="lazy"` and `decoding="async"`.
- **Shimmer skeleton:** an animated placeholder is shown while each image loads.

---

## 🛠️ Tech Stack & Architecture

```mermaid
graph TD
    A[Vite + React SPA] --> B[Redux Toolkit Store]
    A --> C[React Router DOM v7]
    A --> D[Tailwind CSS UI Layer]
    B --> E[Async LocalStorage Engine - db.js]
    E --> F[Seeded Demo Products Catalog]
    E --> G[User Auth & Reviews Engine]
```

### Core Dependencies

| Technology | Purpose |
| :--- | :--- |
| **Vite 8** | High-performance modern build tool and dev server |
| **React 19** | UI component library |
| **Redux Toolkit 2** | Centralized global state management (Products & Cart) |
| **React Router 7** | Client-side routing and deep linking |
| **Tailwind CSS 4** | Utility-first styling framework |

---

## 🚀 Quick Start & Installation

### Prerequisites
Make sure you have **Node.js 18+** installed on your machine.

### 1. Clone the Repository
```bash
git clone https://github.com/Daimx1214/NovaMart.git
cd NovaMart
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Start Development Server
```bash
npm run dev
```
Open your browser and navigate to `http://localhost:5173`.

### 4. Build for Production
```bash
npm run build
```

---

## 📁 Directory Structure

```
NovaMart/
├── public/                  # Static assets & SVG icons
├── src/
│   ├── api/                 # Data access & LocalStorage engine
│   │   └── db.js            # Products, Users, Reviews & Seeding Engine
│   ├── components/          # Reusable UI Components
│   │   ├── Navbar.jsx       # Header Navigation & Cart Badge
│   │   ├── Footer.jsx       # Footer Links & Copyright
│   │   ├── ProductCard.jsx  # Grid Product Card with Skeleton Loading
│   │   ├── ReviewSection.jsx# Star Ratings & Comments Component
│   │   └── ProtectedRoute.jsx# Auth Route Guard
│   ├── context/             # Authentication React Context
│   │   └── AuthContext.jsx  # Auth Provider & Session Handler
│   ├── pages/               # Application Views & Routes
│   │   ├── Home.jsx         # Catalog Hero & Product Grid
│   │   ├── ProductDetail.jsx# Single Item View & Cart Actions
│   │   ├── Cart.jsx         # Shopping Cart & Price Breakdown
│   │   ├── Checkout.jsx     # Order Checkout Form
│   │   ├── AdminDashboard.jsx# Product Management Panel
│   │   ├── Login.jsx        # Login Form
│   │   └── Register.jsx     # Registration Form
│   ├── redux/               # Global Redux Store & Slices
│   │   ├── cartSlice.js     # Cart State Management
│   │   ├── productsSlice.js # Products Catalog State
│   │   └── store.js         # Redux Store Config
│   ├── utils/               # Helper utilities & image fast CDN formatter
│   │   └── image.js         # Unsplash CDN Speed Optimizer
│   ├── App.jsx              # Main App Routes & Layout
│   └── main.jsx             # Entry Point
├── package.json
└── vite.config.js
```


## 👨‍💻 
**Daim Ali** — Full Stack Developer (React, Node.js, ASP.NET Core, WordPress & SEO)

- Portfolio: https://daim-portfolio-wine.vercel.app
- GitHub: https://github.com/Daimx1214
- LinkedIn: https://www.linkedin.com/in/daimx1214
- Fiverr: https://www.fiverr.com/daimx1214
- Email: daimx1214@gmail.com
