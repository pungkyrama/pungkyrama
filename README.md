<div align="center">

# Pungky Rama

**Junior Full-Stack Programmer** · Go · TypeScript · React · NestJS · Laravel · Docker

Yogyakarta, Indonesia · Open to Remote & Relocation

<p>
  <a href="https://pungkyrama.github.io"><img src="https://img.shields.io/badge/Portfolio-pungkyrama.github.io-1D4ED8?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <a href="https://pungkyrama.github.io/cv/CV_Pungky_Rama_EN.pdf"><img src="https://img.shields.io/badge/CV-English%20PDF-0F172A?style=flat-square&logo=adobeacrobatreader&logoColor=white" alt="English CV" /></a>
  <a href="https://www.linkedin.com/in/pungkyrama"><img src="https://img.shields.io/badge/LinkedIn-pungkyrama-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://www.threads.com/@pungkyrama"><img src="https://img.shields.io/badge/Threads-%40pungkyrama-000000?style=flat-square&logo=threads&logoColor=white" alt="Threads" /></a>
  <a href="mailto:pungkyrama@gmail.com"><img src="https://img.shields.io/badge/Email-pungkyrama%40gmail.com-0F172A?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://github.com/pungkyrama"><img src="https://img.shields.io/badge/GitHub-pungkyrama-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>
  <img src="https://img.shields.io/badge/Status-Open%20to%20Opportunities-059669?style=flat-square" alt="Open to Opportunities" />
</p>

</div>

---

## About Me

I am a **Junior Full-Stack Programmer** with **1 year of hands-on independent and project-based experience** building end-to-end web applications across **Go**, **NestJS**, **Laravel**, **Next.js**, **React**, and **TypeScript**.

I focus on **clean architecture**, **database integrity**, **clear separation of user and admin interfaces**, and **containerized delivery** with Docker, Nginx, and GitHub Actions CI/CD — turning real business workflows (cloud provisioning, event ticketing, marketplace operations, AI helpdesk, and financial accounting) into maintainable software.

- **Location:** Yogyakarta, Indonesia *(open to remote work and relocation)*
- **Languages:** Indonesian (Native) · English (Technical — API docs & engineering references)
- **Target Roles:** Junior Full-Stack Developer · Backend Developer (Go / Laravel / NestJS) · Frontend Developer (React / Next.js / TypeScript)

---

## Featured Flagship Project (Private · Active Development)

### AUFICA — Accounting & Financial Reporting Platform

> *Note: The source repository is currently private while in active development. Below is an overview of its purpose, architecture, and verified progress — see also the [visual architecture overview](https://pungkyrama.github.io/#aufica).*

**AUFICA** is a web-based accounting and financial reporting application designed for **service, trading, and manufacturing businesses** in Indonesia. It enables business owners and team members to record evidence, review journals, and trace account balances from one consistent ledger, while platform administrators manage services through a separate admin application.

| Aspect | Details |
| :--- | :--- |
| **Architecture** | Modular monorepo: **1 Go REST API** serving **2 separate React + TypeScript SPAs** (User App & Admin Console) + a shared TypeScript UI package |
| **Data & Infra** | **PostgreSQL 16** in Docker with least-privilege database roles (non-superuser app account), exact decimal handling, and optional **Redis 7** caching |
| **Core Principle** | Double-entry bookkeeping with a **Rp0 debit–credit variance target** and evidence-based reconciliation before period finalization |
| **Implemented Scope** | Company & team workspace management (Owner/Member roles, member invitation limits, permissions & attachments), journals & approval workflows, general ledger, trial balance, period controls, health/readiness probes, and automated integration/connection tests |
| **Current Limits & Roadmap** | Currently supports one commercial IDR book per calendar year with manual account entry and separate demo data. Planned next phases include business-type-specific Chart of Accounts templates (Service, Trading, Manufacturing), operational transactions, manufacturing cost tracking, Indonesian tax & fiscal reconciliation, full financial statements, and built-in chat |

---

## Public Portfolio Projects

All public repositories below are organized into dedicated frontend/backend repositories under GitHub Organizations, with automated CI checks enabled where listed.

| Project | Overview | Stack | Status & Links |
| :--- | :--- | :--- | :--- |
| **[KosmikPod](https://github.com/kosmikpod-deploy-container)** | Cloud container provisioning control plane, atomic IDR billing ledger, QRIS sandbox integration, and OpenAI-compatible AI gateway with health/Docker probes | `Go 1.27` `React 19` `TypeScript` `Vite` `PostgreSQL 16` `Redis 7` `Docker` | Active POC · [Backend](https://github.com/kosmikpod-deploy-container/backend-go) · [Frontend](https://github.com/kosmikpod-deploy-container/frontend-react) [![Backend CI](https://github.com/kosmikpod-deploy-container/backend-go/actions/workflows/ci.yml/badge.svg)](https://github.com/kosmikpod-deploy-container/backend-go/actions/workflows/ci.yml) [![Frontend CI](https://github.com/kosmikpod-deploy-container/frontend-react/actions/workflows/ci.yml/badge.svg)](https://github.com/kosmikpod-deploy-container/frontend-react/actions/workflows/ci.yml) |
| **[Warticket](https://github.com/ticketing-system-platform)** | Multi-role online event ticketing platform with separated Organizer & Buyer flows, ticket tiers, pessimistic quota locks, and Midtrans Snap payment webhooks | `Laravel 13` `PHP` `React 19` `Tailwind CSS 4` `Docker` `Midtrans` | **[Case Study & 8 Screens](https://pungkyrama.github.io/#warticket)** · [Backend](https://github.com/ticketing-system-platform/backend-ticketing-system) · [Frontend](https://github.com/ticketing-system-platform/ticketing-system-frontend) [![Frontend CI](https://github.com/ticketing-system-platform/ticketing-system-frontend/actions/workflows/ci.yml/badge.svg)](https://github.com/ticketing-system-platform/ticketing-system-frontend/actions/workflows/ci.yml) |
| **[Gesi Fresh Shopee](https://github.com/SHOPEE-INTREGATED)** | Seller dashboard, HPP pricing calculator, and REST API integration prototype for Shopee Open Platform v2 workflows (catalog, orders & pricing) | `Laravel 13` `PHP` `React` `TypeScript` `PostgreSQL` `Postman` | Prototype · [Backend](https://github.com/SHOPEE-INTREGATED/backend-laravel) · [Frontend](https://github.com/SHOPEE-INTREGATED/frontend-reactts-user) [![Backend CI](https://github.com/SHOPEE-INTREGATED/backend-laravel/actions/workflows/ci.yml/badge.svg)](https://github.com/SHOPEE-INTREGATED/backend-laravel/actions/workflows/ci.yml) [![Frontend CI](https://github.com/SHOPEE-INTREGATED/frontend-reactts-user/actions/workflows/ci.yml/badge.svg)](https://github.com/SHOPEE-INTREGATED/frontend-reactts-user/actions/workflows/ci.yml) |
| **[Sevaniq AI](https://github.com/sevaniq-ai)** | Multi-tenant AI-native customer support SaaS with real-time WebSockets, Gemini AI copilot/triage, and an isolated Platform Founder Admin SPA | `NestJS` `Next.js 16` `React 19` `Vite` `TypeScript` `Prisma` `PostgreSQL` | R&D (Paused for AI cost review) · [API](https://github.com/sevaniq-ai/backend-nestjs) · [Tenant Web](https://github.com/sevaniq-ai/frontend-nextjs-user) · [Admin SPA](https://github.com/sevaniq-ai/frontend-react-admin) [![API CI](https://github.com/sevaniq-ai/backend-nestjs/actions/workflows/ci.yml/badge.svg)](https://github.com/sevaniq-ai/backend-nestjs/actions/workflows/ci.yml) |
| **[Larashop](https://github.com/pungkyrama/larashop-ecommerce-)** | Full-stack e-commerce platform featuring Laravel REST API, Sanctum authentication, React storefront, and responsive Tailwind CSS UI | `Laravel 13` `Sanctum` `PHP` `React 19` `Tailwind CSS 4` | Full-Stack Project · [Repository](https://github.com/pungkyrama/larashop-ecommerce-) |

---

## Tech Stack & Skills

**Backend & Languages**

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)

**Frontend & UI**

![Next.js](https://img.shields.io/badge/Next.js-111827?style=flat-square&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwind-css&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)

**Databases, Testing & DevOps**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![k6](https://img.shields.io/badge/k6_Load_Testing-7D64FF?style=flat-square&logo=k6&logoColor=white)

---

## How I Work

- **Clean Separation & Modular Architecture:** Separate backend API, user frontend, and admin console repositories — keeping security boundaries explicit (e.g., isolated Founder Admin SPA in Sevaniq AI and dual User/Admin apps in AUFICA).
- **Transaction & Data Integrity First:** Double-entry balance validation and exact decimals in AUFICA, atomic IDR ledger updates in KosmikPod, and pessimistic quota locking for concurrent ticket checkout in Warticket.
- **Automated Verification & Deployment:** GitHub Actions CI workflows passing across public projects, multi-stage Docker builds, PostgreSQL/Redis health & readiness probes, and structured Postman / k6 testing.
- **Pragmatic Cost & Product Awareness:** Documenting current limitations honestly (e.g., pausing Sevaniq AI after evaluating AI compute costs rather than over-building before validation).

---

## Education & Training

- **Full-Stack Web Developer Bootcamp** — Intensive hands-on web development covering PHP, Laravel, React, Tailwind CSS, Bootstrap, HTML5, and CSS through real-world projects.
- **Self-Directed Engineering** — Focused on Go, NestJS, Next.js, TypeScript, PostgreSQL/Redis query optimization, Docker, Nginx, GitHub Actions CI/CD, and k6 load testing.

---

<div align="center">

Interested in working together or discussing a Junior Full-Stack / Backend / Frontend role?  
Explore my **[Portfolio](https://pungkyrama.github.io)**, download my **[English CV (PDF)](https://pungkyrama.github.io/cv/CV_Pungky_Rama_EN.pdf)**, or reach me anytime at **[pungkyrama@gmail.com](mailto:pungkyrama@gmail.com)**.

</div>
