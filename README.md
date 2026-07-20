# 💳 Card Management Console

A modern **React-based Card Management Console** for bank employees to manage debit cards, credit cards, prepaid cards, and virtual cards. The application provides an intuitive interface for viewing card information, managing the card lifecycle, monitoring transactions, and interacting with the Card Management System backend through secure REST APIs.

---

# 📖 Overview

The Card Management Console is an administrative web application designed for banking operations teams. It communicates with the Spring Boot Card Management System to provide real-time card management capabilities.

The application focuses on:

- Modern user experience
- Secure authentication
- Responsive design
- Efficient card management
- REST API integration

---

# ✨ Features

## 🔐 Authentication

- Secure Login
- JWT Authentication
- Role-Based Access Control
- Session Management

### Roles

- Administrator
- Bank Employee

---

## 📊 Dashboard

- Total Cards
- Active Cards
- Blocked Cards
- Expired Cards
- Recent Transactions
- Quick Statistics

---

## 💳 Card Management

Manage multiple card types:

- Debit Cards
- Credit Cards
- Prepaid Cards
- Virtual Cards

### Available Actions

- View Cards
- Search Cards
- Filter Cards
- Issue New Card
- Activate Card
- Block Card
- Unblock Card
- Close Card
- Replace Card

---

## 👤 Customer Management

- View Customers
- Search Customers
- Customer Profile
- Customer Card List
- Customer Details

---

## 💰 Transaction Management

- View Transaction History
- Filter Transactions
- Search Transactions
- Transaction Details

---

## 🔔 Notifications

- Card Issued
- Card Activated
- Card Blocked
- Card Expired
- System Notifications

---

## 🔍 Search & Filters

- Search by Card Number
- Search by Customer Name
- Filter by Card Type
- Filter by Status
- Filter by Date
- Pagination

---

# 🏗️ Frontend Architecture

```text
                      React Application
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
        ▼                     ▼                     ▼
     Pages                Components            Services
        │                     │                     │
        ▼                     ▼                     ▼
 Authentication        Shared UI           API Integration
 Dashboard             Forms               Axios Client
 Customers             Tables              JWT Service
 Cards                 Cards               Auth Service
 Transactions          Modals              Card Service
 Notifications         Layout              Customer Service
                              │
                              ▼
                     Spring Boot REST APIs
                              │
                              ▼
                        PostgreSQL Database
```

---

# 📁 Project Structure

```text
card-management-console
│
├── public
│
├── src
│   ├── assets
│   ├── components
│   │   ├── common
│   │   ├── cards
│   │   ├── customers
│   │   ├── dashboard
│   │   ├── transactions
│   │   └── layout
│   │
│   ├── pages
│   │   ├── Login
│   │   ├── Dashboard
│   │   ├── Customers
│   │   ├── Cards
│   │   ├── Transactions
│   │   └── Notifications
│   │
│   ├── services
│   ├── hooks
│   ├── context
│   ├── routes
│   ├── utils
│   ├── constants
│   ├── api
│   └── styles
│
├── package.json
└── README.md
```

---

# 🛠️ Technology Stack

| Category | Technology |
|----------|------------|
| Framework | React 19 |
| Language | TypeScript |
| Build Tool | Vite |
| Routing | React Router |
| State Management | Context API |
| HTTP Client | Axios |
| Styling | Tailwind CSS |
| UI Components | Material UI |
| Forms | React Hook Form |
| Validation | Zod |
| Icons | Lucide React |
| Charts | Recharts |
| Notifications | React Toastify |

---

# 📱 Application Pages

- Login
- Dashboard
- Customers
- Cards
- Card Details
- Transactions
- Notifications
- Profile
- Settings

---

# 🔗 Backend Integration

The frontend communicates with the Spring Boot backend using REST APIs.

### Authentication

```
POST /api/auth/login
POST /api/auth/refresh
```

### Customers

```
GET /api/customers
GET /api/customers/{id}
POST /api/customers
PUT /api/customers/{id}
DELETE /api/customers/{id}
```

### Cards

```
GET /api/cards
GET /api/cards/{id}
POST /api/cards
PUT /api/cards/{id}

PUT /api/cards/{id}/activate
PUT /api/cards/{id}/block
PUT /api/cards/{id}/unblock
PUT /api/cards/{id}/close
```

### Transactions

```
GET /api/transactions
GET /api/transactions/{id}
```

---

# 🎨 UI Features

- Responsive Design
- Dark / Light Theme
- Data Tables
- Pagination
- Sorting
- Filtering
- Search
- Form Validation
- Loading States
- Error Handling
- Toast Notifications
- Confirmation Dialogs

---

# 🚀 Future Enhancements

- Card Analytics Dashboard
- Export Reports (PDF/Excel)
- Real-Time Notifications
- Multi-language Support
- Activity Logs
- Role Management
- Audit History
- Advanced Search
- Dashboard Charts
- Accessibility Improvements

---

# 🎯 Learning Objectives

This project demonstrates:

- React Architecture
- Component-Based Design
- TypeScript Best Practices
- API Integration
- JWT Authentication
- Protected Routes
- State Management
- Form Handling
- Responsive UI Design
- Clean Code Principles
- Modern Frontend Development

---

# 📄 License

This project is developed for learning, portfolio, and demonstration purposes.
