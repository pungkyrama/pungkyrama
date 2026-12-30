<div align="center">

# Pungky Rama

### Full-Stack Programmer

Go · Laravel · NestJS · React · Next.js · TypeScript · PostgreSQL · Docker

Yogyakarta, Indonesia · Open to remote work and relocation

<p>
  <a href="https://pungkyrama.github.io"><img src="https://img.shields.io/badge/Portfolio-1D4ED8?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <a href="https://pungkyrama.github.io/cv/CV_Pungky_Rama_EN.pdf"><img src="https://img.shields.io/badge/CV_(PDF)-0F172A?style=for-the-badge&logo=readthedocs&logoColor=white" alt="English CV in PDF" /></a>
  <a href="https://www.linkedin.com/in/pungkyrama"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn" /></a>
  <a href="mailto:pungkyrama@gmail.com"><img src="https://img.shields.io/badge/Email-B91C1C?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

</div>

Full-stack development from database design to deployment, with a focus on **complex business logic**: double-entry accounting, inventory costing, payments, and concurrent transactions. The priorities are accurate data, clear separation between user and admin applications, and code that stays easy to maintain.

---

## Flagship project: AUFICA

**A multi-branch accounting and financial reporting system** for service, trading, and manufacturing businesses in Indonesia. Every business activity posts to a single general ledger.

`Go` `React` `TypeScript` `PostgreSQL 16` `Redis 7` `Docker` · Private repository, in development · [Architecture overview](https://pungkyrama.github.io/#aufica)

| 3 × 3 | ~80 | 4 | 125,650 |
| :---: | :---: | :---: | :---: |
| accounting standards × business types | PostgreSQL tables in one data model | inventory costing methods | ledger entries tested with matching balances |

```mermaid
flowchart LR
    A[Sales and purchasing] --> L
    B[Cash and bank] --> L
    C[Inventory and production] --> L
    D[Fixed assets and payroll] --> L
    L[(General ledger<br/>double-entry)] --> R[Financial reports<br/>SAK EMKM · SAK EP · SAK Indonesia]
    L --> K[Automatic reconciliation<br/>and month lock]
```

- **Accounting engine.** Journals with role-based approval, general ledger, and full financial reports. Every reported figure traces back to its journal and evidence.
- **Inventory and production.** FIFO, moving average, periodic average, and specific identification. Backdated entries recalculate the cost of goods sold. Production covers versioned bills of materials, work in progress, and overhead allocation.
- **Data integrity.** Duplicate requests that arrive at the same time are recorded once. The ledger is reconciled with cash, invoices, stock, assets, and payroll before a month can be locked.
- **Architecture.** One Go REST API serves two separate React applications, one for customers and one for administrators.

---

## Live applications

Both sites are open with demo accounts. Payments run in Midtrans test mode, so no real money moves.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://larashop.my.id"><img src="assets/larashop.jpg" alt="LaraShop home page" /></a>
      <h3><a href="https://larashop.my.id">LaraShop</a></h3>
      <p>Online store with an admin panel, from choosing a product to returns and refunds. Row locking prevents the same stock from being sold twice. 525 automated tests.</p>
      <p><code>Laravel 13</code> <code>React 19</code> <code>MySQL</code> <code>Tailwind CSS 4</code></p>
      <p><a href="https://larashop.my.id/login?demo">Store demo</a> · <a href="https://panel.larashop.my.id/login?demo=1">Admin demo</a> · <a href="https://github.com/pungkyrama/larashop-ecommerce-">Code</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://warticket.my.id"><img src="assets/warticket.jpg" alt="Warticket home page" /></a>
      <h3><a href="https://warticket.my.id">Warticket</a></h3>
      <p>Concert ticketing with online payment, QR e-tickets, and camera check-in. Pessimistic locking prevents overselling. 100+ backend tests and Playwright browser tests.</p>
      <p><code>Laravel 13</code> <code>React 19</code> <code>MySQL</code> <code>Tailwind CSS 4</code></p>
      <p><a href="https://warticket.my.id/login">User and admin demo</a> · <a href="https://github.com/ticketing-system-platform/backend-ticketing-system">API code</a> · <a href="https://github.com/ticketing-system-platform/ticketing-system-frontend">Web code</a></p>
    </td>
  </tr>
</table>

---

## Supporting projects

| Project | What it does | Stack | Code |
| :--- | :--- | :--- | :--- |
| **[KosmikPod](https://github.com/kosmikpod-deploy-container)** | Container deployment with an IDR wallet and automatic refunds on failure. Proof of concept. | Go, React 19, PostgreSQL, Redis, Docker | [API](https://github.com/kosmikpod-deploy-container/backend-go) · [Web](https://github.com/kosmikpod-deploy-container/frontend-react) |
| **[Gesi Fresh Shopee](https://github.com/SHOPEE-INTEGRATED)** | Seller dashboard and cost calculator for Shopee Open Platform v2. Prototype. | Laravel 13, React, TypeScript, PostgreSQL | [API](https://github.com/SHOPEE-INTEGRATED/backend-laravel) · [Web](https://github.com/SHOPEE-INTEGRATED/frontend-reactts-user) |
| **[Sevaniq AI](https://github.com/sevaniq-ai)** | Multi-tenant customer support with real-time chat and Gemini AI. R&D, paused. | NestJS, Next.js 16, Prisma, PostgreSQL | [API](https://github.com/sevaniq-ai/backend-nestjs) · [Web](https://github.com/sevaniq-ai/frontend-nextjs-user) · [Admin](https://github.com/sevaniq-ai/frontend-react-admin) |

---

## Technical skills

| Area | Tools |
| :--- | :--- |
| **Backend** | Go, NestJS, Laravel, PHP, TypeScript, JavaScript, REST APIs, WebSockets |
| **Frontend** | React, Next.js, Vite, Tailwind CSS, Bootstrap, HTML5, CSS3 |
| **Data and testing** | PostgreSQL, MySQL, Redis, Prisma, Pest, Playwright, Postman, k6 |
| **DevOps and architecture** | Docker, Nginx, Ubuntu VPS, GitHub Actions, Clean Architecture, Modular Monolith |

---

<div align="center">

Open to **Full-Stack**, **Backend**, and **Frontend** roles

[Portfolio](https://pungkyrama.github.io) · [English CV](https://pungkyrama.github.io/cv/CV_Pungky_Rama_EN.pdf) · [LinkedIn](https://www.linkedin.com/in/pungkyrama) · [Threads](https://www.threads.com/@pungkyrama) · [pungkyrama@gmail.com](mailto:pungkyrama@gmail.com)

</div>
