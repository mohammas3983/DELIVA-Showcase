<div align="center">
  <h1>DELIVA — Public Showcase</h1>
  <p><strong>Multi-Role University Meal Pickup, Multi-Stop Courier Dispatch & Add-on Delivery Platform (IUT)</strong></p>
  <p>
    <img src="https://img.shields.io/badge/Access-Public%20Showcase%20%28No%20Source%20Code%29-blue" />
    <img src="https://img.shields.io/badge/Frontend-Next.js%2016%20%7C%20React%2019%20%7C%20TS-000000?logo=nextdotjs&logoColor=white" />
    <img src="https://img.shields.io/badge/Backend-Django%205.2%20LTS%20%7C%20DRF-092E20?logo=django&logoColor=white" />
    <img src="https://img.shields.io/badge/DB-PostgreSQL-4169E1?logo=postgresql&logoColor=white" />
    <img src="https://img.shields.io/badge/Mobile-Expo%20%2F%20React%20Native-000020?logo=expo&logoColor=white" />
  </p>
  <p><strong>English</strong> | <a href="README.fa.md">نسخه فارسی</a></p>
</div>

> **Notice:** This repository is a **public showcase** containing only UI previews, visual screen atlases, branding artwork, architecture overview, and verified summary metrics. **The source code is maintained in private repositories (`DelivaFront`, `DelivafoodBackend`) and is intentionally NOT included here.**

---

## Visual Showcase

| Campus Delivery UI Showcase 1 | Campus Delivery UI Showcase 2 |
| :---: | :---: |
| ![DELIVA UI 1](images/deliva-ui-showcase-1.png) | ![DELIVA UI 2](images/deliva-ui-showcase-2.png) |

| Delivery Concept | Campus Route | Delivery Backpack Scene |
| :---: | :---: | :---: |
| ![Ride](images/deliva-delivery-ride.png) | ![Route](images/deliva-campus-route.png) | ![Backpack](images/deliva-backpack-scene.png) |

### Full Screen Atlas Overviews (All Roles)

| Public & Auth | Student Ordering | Student Account & Support |
| :---: | :---: | :---: |
| ![Atlas 1](images/atlas-01-public-auth.jpg) | ![Atlas 2](images/atlas-02-student-order.jpg) | ![Atlas 3](images/atlas-03-student-account.jpg) |

| Courier & States | Operations Admin | Super Admin |
| :---: | :---: | :---: |
| ![Atlas 4](images/atlas-04-courier-states.jpg) | ![Atlas 5](images/atlas-05-operations-admin.jpg) | ![Atlas 6](images/atlas-06-super-admin.jpg) |

---

## Architecture Overview

```mermaid
flowchart LR
    WEB["Web App / PWA (RTL)<br/>Next.js 16 + React 19 + MapLibre GL"] --> BFF["Next.js BFF Proxy<br/>(/api/backend/*)"]
    MOB["Expo / React Native<br/>Student & Courier Cockpit"] --> API
    BFF --> API["Django 5.2 LTS + DRF 3.18<br/>(11 Modular Apps, OpenAPI 3.0)"]
    API --> PG["PostgreSQL"]
    API --> WORKER["Ops Background Worker<br/>(heartbeat health probe)"]
    API --> MAIL["Stalwart Mail / SnappyMail<br/>Brevo SMTP Relay"]
```

---

## Engineering Highlights (Verified Pre-Deploy V1)

- **11 Modular Django Apps:** `accounts`, `catalog`, `common`, `content`, `integrations`, `logistics`, `notifications`, `ordering`, `support` (+ config/deploy/docs).
- **Financial & Approval Integrity:** Double-entry ledger, courier collections, payment integration, coupon/discount engine, and version-controlled manual identity/food-transfer review queues.
- **Automated Testing:** **123 passing web unit tests**, **934 passing backend tests** (Nov 26 run), **136 focused PostgreSQL tests** (Nov 27 run), plus **Playwright** E2E & accessibility specs.
- **Infrastructure:** Self-hosted Docker Compose mail stack (**Stalwart**, **SnappyMail**, **Nginx**, **Brevo** relay), static maintenance page (`arvan-worker.js`), Ruff, Bandit, and `pip-audit`.
- **Current Status:** Pre-deploy V1 (`NOT_READY` pending live SMS/SMTP tests, final 4-role staging acceptance, and mobile GPS verification).

---

## Author

**MohammadSadegh Ghasemi** — Isfahan University of Technology (IUT)  
GitHub: [`@mohammas3983`](https://github.com/mohammas3983)
