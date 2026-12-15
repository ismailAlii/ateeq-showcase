<div align="center">

<img src="https://ateeqsys.tech/og.png" alt="Ateeq" width="100%" />

# Ateeq · عتيق

**A management system for perfume shops: every gram counted.**

[Website](https://ateeqsys.tech) · [Web App](https://app.ateeqsys.tech)

</div>

---

## About

Ateeq is a web-based management system built for perfume shops and wholesalers in Egypt, including shops that blend their own scents. It replaces paper notebooks and generic POS software with a system that understands how a perfume shop actually works: oils are sold by the gram, blends have their own cost, and stock moves between branches and warehouses.

I designed, built, deployed and sell Ateeq on my own. The idea came from working in perfume retail before, where I saw these problems first-hand.

> **Note:** This repository is a showcase. The source code is private because Ateeq is a commercial product.

## Features

| Area | What it does |
| --- | --- |
| Inventory by the gram | Every sale deducts the exact grams of oil used |
| Blend costing | Cost and profit per blend, plus the yearly cost of extra grams |
| Point of sale | Invoicing, cash drawer and shift closing |
| Discount control | Owner-set discount caps with a daily discount report |
| Multi-branch | Branch dashboards and warehouse-to-warehouse transfers |
| Shortage alerts | Warns before stock runs out |
| Customers & credit | Customer profiles and accounts receivable/payable |
| Staff & security | Roles and permissions, with an audit trail for every money movement |
| Integrations | Barcode scale support and Excel product import |
| Returns | Approval workflow for returns and cancellations |

## Screenshots

> Real screens with demo-shop data. The interface is in Arabic (RTL) and works on desktop, tablet and mobile.

### Point of sale
<img src="https://ateeqsys.tech/screens/pos-desktop-light.webp" alt="Point of sale" width="100%" />

### Inventory
<img src="https://ateeqsys.tech/screens/inventory-desktop-light.webp" alt="Inventory" width="100%" />

### Transfers between warehouses
<img src="https://ateeqsys.tech/screens/transfer-desktop-light.webp" alt="Transfers" width="100%" />

### Customer credit accounts
<img src="https://ateeqsys.tech/screens/credit-desktop-light.webp" alt="Customer credit" width="100%" />

### Employees & permissions
<img src="https://ateeqsys.tech/screens/employees-desktop-light.webp" alt="Employees" width="100%" />

### Mobile
<p>
  <img src="https://ateeqsys.tech/screens/pos-mobile-light.webp" alt="POS on mobile" width="32%" />
  <img src="https://ateeqsys.tech/screens/dashboard-mobile-dark.webp" alt="Dashboard on mobile" width="32%" />
  <img src="https://ateeqsys.tech/screens/shortages-mobile-light.webp" alt="Shortages on mobile" width="32%" />
</p>

## Tech stack

- **App:** MongoDB, Express, React, Node.js (MERN)
- **Landing page:** Astro
- **Hosting:** Linux VPS, deployed and maintained by me

## Author

**Ismail Ali Mansour**, Full Stack Developer, Cairo

[LinkedIn](https://www.linkedin.com/in/ismail-ali-3a3888202) · [GitHub](https://github.com/ismailAlii) · Ismail.ali.mans@gmail.com
