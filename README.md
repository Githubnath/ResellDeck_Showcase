
# ResellDesk

> **Repository Notice**
>
> This is a public showcase repository for ResellDesk. The original production source code is maintained in a separate private GitHub repository and is not publicly available here. This repository presents the project's features, technical architecture, technology stack, screenshots, and development overview for recruiters, employers, and interested reviewers.

## Project Overview

ResellDesk is a lightweight, browser-based ticket inventory and sales management dashboard designed for ticket resellers.

It helps users manage ticket inventory, monitor listing and transfer statuses, record completed sales, track expenses, and calculate profitability through a centralized dashboard.

**Live Application:** https://nath-reselldesk.netlify.app



## Application Screenshots

Explore the ResellDesk dashboard and its key features.

### Dashboard Overview
![ResellDesk Dashboard](screenshots/dashboard.png)

### Inventory Management
![ResellDesk Inventory](screenshots/inventory.png)

### Sales Management
![ResellDesk Sales](screenshots/sales.png)

### Filters and Tracking
![ResellDesk Filters](screenshots/filters.png)

### Notifications
![ResellDesk Notifications](screenshots/notifications.png)



## Key Features

- Dashboard with inventory, sales, revenue, and profit metrics.
- Ticket inventory management.
- Event and date tracking.
- Listing status management.
- Ticket transfer status tracking.
- Partial and completed sales recording.
- Expense and fee tracking.
- Net profit calculations.
- CSV import and export.
- Event, date, listing, transfer, and source filters.
- User authentication and password recovery.
- Optional Telegram and Discord notifications.

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Responsive styling and design system |
| Vanilla JavaScript | Application logic and ES modules |
| IndexedDB | Local inventory and sales data storage |
| LocalStorage | User interface preferences |
| Supabase Auth | User authentication |
| Netlify | Application hosting |
| Netlify Functions | Serverless notification handling |
| Telegram Bot API | Telegram notifications |
| Discord Webhooks | Discord notifications |
| Git & GitHub | Version control and project management |

## Architecture

ResellDesk uses a lightweight frontend architecture built with native web technologies.

There is no React framework, frontend build step, or traditional Express.js application server in the current inventory workflow.

The application uses IndexedDB for browser-based data persistence and Supabase Authentication for account management. Netlify Functions handle optional notification requests.

**Data storage note:** Inventory and sales records are stored locally in the user's browser. Signing in on another device does not automatically synchronize those records. Clearing browser storage may permanently remove locally stored data.

## Business Logic

ResellDesk distinguishes between ticket asking prices and actual sales revenue.

Net profit is calculated using:

`Net Profit = Sale Amount - Cost of Goods Sold - Fees - Other Costs`

This ensures that profitability is based on actual recorded sales and expenses rather than listing prices.

## Deployment

The application is deployed on Netlify.

**Live URL:** https://nath-reselldesk.netlify.app

## Project Purpose

ResellDesk demonstrates practical software engineering capabilities in:

- Frontend application development.
- JavaScript application architecture.
- Browser-based database management.
- Authentication integration.
- Serverless function development.
- Third-party API integration.
- Responsive user interface design.
- Business logic and financial calculations.

## About the Developer

**Engr. Nathaniel Emenike**  
Founder & CEO, Nath Microsystems  
Full-Stack Software Engineer

- **Portfolio:** https://nathmicrosystems.com.ng/portfolio
- **Company Website:** https://nathmicrosystems.com.ng
- **GitHub:** https://github.com/Githubnath
- **LinkedIn:** https://www.linkedin.com/in/nathaniel-emenike/

---

**ResellDesk — Built by Nath Microsystems.**

