<div align="center">
  <img src="docs/banner.svg" alt="DELIVA — University Meal Pickup, Dispatch & Delivery Platform" width="100%" />
  <br/><br/>
  <a href="#privacy--source-code-notice"><img alt="Access" src="https://img.shields.io/badge/Access-Public%20Showcase%20%28No%20Source%20Code%29-0ea5e9?style=for-the-badge" /></a>
  <a href="#complete-visual-gallery"><img alt="Assets" src="https://img.shields.io/badge/Visual%20Assets-11-34d399?style=for-the-badge" /></a>
  <p><strong>English</strong> | <a href="README.fa.md">نسخه فارسی (مستندات کامل)</a></p>
</div>

---

## Privacy & Source Code Notice

> This repository is a **public visual showcase** containing **zero source code**, **zero secrets**, and **zero customer/user PII**. Production source code is maintained privately.

---

## Executive Overview

A Persian RTL multi-role platform coordinating pre-reserved meal pickup, multi-stop courier dispatch, and complementary add-on sales for Isfahan University of Technology (IUT). Private source repositories: `DelivaFront` (33 commits) & `DelivafoodBackend` (18 commits).

## Verified Technology Stack

`Next.js 16 (App Router, BFF) • React 19 • TypeScript • Tailwind CSS 4 • MapLibre GL • Playwright • Django 5.2 LTS • DRF 3.18 • PostgreSQL • OpenAPI 3.0 • Expo / React Native • Docker • Stalwart Mail • Nginx`

---

## Engineering Highlights & Capabilities

### 11 Modular Django Apps

`accounts`, `catalog`, `common`, `content`, `integrations`, `logistics`, `notifications`, `ordering`, `support`, `config`, `deploy`.

### Financial & Approval Integrity

Double-entry ledger, courier collections, payment integration, coupon/discount engine, supervisor role revocation lock safety, and version-controlled manual identity/food-transfer review queues.

### Multi-Surface Auth & BFF

Password login paired with OTP flows for registration, recovery, and phone verification routed through Next.js 16 `/api/backend/*` BFF endpoints.

### Testing & QA Rigor

123 passing web unit tests (Nov 27), 934 passing backend tests (Nov 26), 136 focused PostgreSQL tests (Nov 27), Playwright E2E/a11y specs, Ruff, Bandit, and `pip-audit`.

### Self-Hosted Mail & Edge Infra

Docker Compose stack running Stalwart Mail Server, SnappyMail, Nginx, Brevo SMTP relay scripts, plus zero-API static maintenance worker (`arvan-worker.js`).

### Mobile Companion App

Expo / React Native (`expo-router`, typed routes) featuring student tabs, auth flows, and courier cockpit (`SwipeToDeliver`, `expo-secure-store`, `reanimated`).

### Release Honesty

Explicitly marked `NOT_READY` as of 2026-11-27 pending live SMS/SMTP handset tests, full 4-role staging acceptance, and mobile GPS verification.

---

## Complete Visual Gallery

### 1. `Atlas 01 Public Auth`
- **File:** `images/atlas-01-public-auth.jpg` | **Size:** `148.7 KB` | **SHA-256:** `fced12b8`

![atlas-01-public-auth](images/atlas-01-public-auth.jpg)

### 2. `Atlas 02 Student Order`
- **File:** `images/atlas-02-student-order.jpg` | **Size:** `303.8 KB` | **SHA-256:** `33f17172`

![atlas-02-student-order](images/atlas-02-student-order.jpg)

### 3. `Atlas 03 Student Account`
- **File:** `images/atlas-03-student-account.jpg` | **Size:** `249.4 KB` | **SHA-256:** `0e1c9c2b`

![atlas-03-student-account](images/atlas-03-student-account.jpg)

### 4. `Atlas 04 Courier States`
- **File:** `images/atlas-04-courier-states.jpg` | **Size:** `179.2 KB` | **SHA-256:** `3a4662b9`

![atlas-04-courier-states](images/atlas-04-courier-states.jpg)

### 5. `Atlas 05 Operations Admin`
- **File:** `images/atlas-05-operations-admin.jpg` | **Size:** `79.5 KB` | **SHA-256:** `ecde83e5`

![atlas-05-operations-admin](images/atlas-05-operations-admin.jpg)

### 6. `Atlas 06 Super Admin`
- **File:** `images/atlas-06-super-admin.jpg` | **Size:** `93.9 KB` | **SHA-256:** `e3618df7`

![atlas-06-super-admin](images/atlas-06-super-admin.jpg)

### 7. `Deliva Backpack Scene`
- **File:** `images/deliva-backpack-scene.png` | **Size:** `2104.6 KB` | **SHA-256:** `98beaeb8`

![deliva-backpack-scene](images/deliva-backpack-scene.png)

### 8. `Deliva Campus Route`
- **File:** `images/deliva-campus-route.png` | **Size:** `2006.7 KB` | **SHA-256:** `cec09f1a`

![deliva-campus-route](images/deliva-campus-route.png)

### 9. `Deliva Delivery Ride`
- **File:** `images/deliva-delivery-ride.png` | **Size:** `1910.7 KB` | **SHA-256:** `5d182ff4`

![deliva-delivery-ride](images/deliva-delivery-ride.png)

### 10. `Deliva Ui Showcase 1`
- **File:** `images/deliva-ui-showcase-1.png` | **Size:** `2303.8 KB` | **SHA-256:** `0ef0f625`

![deliva-ui-showcase-1](images/deliva-ui-showcase-1.png)

### 11. `Deliva Ui Showcase 2`
- **File:** `images/deliva-ui-showcase-2.png` | **Size:** `2245.5 KB` | **SHA-256:** `9d40d975`

![deliva-ui-showcase-2](images/deliva-ui-showcase-2.png)

---

## Asset Manifest (with SHA-256)

| # | File | Format | Size | SHA-256 (8) |
| :---: | --- | :---: | :---: | :---: |
| 1 | `images/atlas-01-public-auth.jpg` | `.jpg` | `148.7 KB` | `fced12b8` |
| 2 | `images/atlas-02-student-order.jpg` | `.jpg` | `303.8 KB` | `33f17172` |
| 3 | `images/atlas-03-student-account.jpg` | `.jpg` | `249.4 KB` | `0e1c9c2b` |
| 4 | `images/atlas-04-courier-states.jpg` | `.jpg` | `179.2 KB` | `3a4662b9` |
| 5 | `images/atlas-05-operations-admin.jpg` | `.jpg` | `79.5 KB` | `ecde83e5` |
| 6 | `images/atlas-06-super-admin.jpg` | `.jpg` | `93.9 KB` | `e3618df7` |
| 7 | `images/deliva-backpack-scene.png` | `.png` | `2104.6 KB` | `98beaeb8` |
| 8 | `images/deliva-campus-route.png` | `.png` | `2006.7 KB` | `cec09f1a` |
| 9 | `images/deliva-delivery-ride.png` | `.png` | `1910.7 KB` | `5d182ff4` |
| 10 | `images/deliva-ui-showcase-1.png` | `.png` | `2303.8 KB` | `0ef0f625` |
| 11 | `images/deliva-ui-showcase-2.png` | `.png` | `2245.5 KB` | `9d40d975` |

---

<div align="center"><strong>MohammadSadegh Ghasemi</strong> — Isfahan University of Technology (IUT) • GitHub: <a href="https://github.com/mohammas3983">@mohammas3983</a></div>