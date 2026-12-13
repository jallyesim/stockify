# Stockify — Software Requirements Specification

Version: 1.0
Status: Approved for MVP development
Project: jall dev

## 1. Project Overview

Stockify is a web-based inventory management application
for small and medium-sized retail businesses.

The system helps store owners and staff manage products,
categories, stock movements, and inventory reports.

## 2. Project Goals

- Simplify daily inventory management.
- Track incoming and outgoing stock.
- Maintain accurate stock quantities.
- Provide useful inventory summaries.
- Demonstrate full-stack software development skills.

## 3. Target Users

### Owner
- Access the inventory dashboard.
- Manage products and categories.
- Record stock movements.
- View inventory reports.

### Staff
- View product information.
- Record incoming and outgoing stock.
- View stock movement history.

## 4. Functional Requirements

### FR-01 Authentication
Users must log in before accessing protected application pages.

### FR-02 Dashboard
Display:
- Total active products.
- Total stock quantity.
- Low-stock product count.
- Recent stock movements.

### FR-03 Product Management
Users can:
- Create products.
- View product details.
- Update products.
- Archive products.

Product fields:
- SKU
- Name
- Category
- Unit
- Purchase price
- Selling price
- Current stock
- Minimum stock threshold

### FR-04 Category Management
Users can create, view, update, and archive product categories.

### FR-05 Stock In
Users can record incoming stock.
Every transaction must update the product stock quantity.

### FR-06 Stock Out
Users can record outgoing stock.
The system must reject transactions that exceed available stock.

### FR-07 Stock Movement History
The system records:
- Product
- Movement type
- Quantity
- Date and time
- User
- Notes

### FR-08 Low Stock Alerts
Products at or below their minimum stock threshold
must appear in the low-stock list.

### FR-09 Inventory Reports
Users can view inventory summaries and stock movement reports.

## 5. Non-Functional Requirements

- Responsive user interface.
- Server-side input validation.
- Secure password handling.
- Protected application routes.
- Database transaction integrity.
- Clear error messages.
- Maintainable and modular source code.

## 6. Technology Stack

- Next.js
- TypeScript
- Tailwind CSS
- Next.js API
- Prisma ORM
- SQLite
- Git and GitHub

## 7. MVP Scope Limitations

Not included in version 1.0:
- Multi-branch inventory.
- Barcode scanning.
- Supplier management.
- Purchase order management.
- Online payments.
- Mobile native application.
- Advanced analytics.

## 8. Acceptance Criteria

The MVP is considered complete when:

1. Users can authenticate successfully.
2. Product and category management works.
3. Stock-in transactions update stock correctly.
4. Stock-out transactions update stock correctly.
5. Stock cannot become negative.
6. Stock movement history is recorded accurately.
7. Low-stock alerts work correctly.
8. Inventory reports display consistent data.
9. Core workflows pass documented tests.
10. README and setup instructions are complete.

## 9. Release Policy

Version 1.0 prioritizes reliable core workflows,
security, usability, documentation, and demonstrability.

New features must not be added unless they are essential
to completing the agreed MVP scope.
