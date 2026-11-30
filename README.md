<div align="center">

# 🧡 ORANGE RIDER

**Local pick-up & delivery platform for Koronadal City, Banga and Surallah (South Cotabato, PH)**

A three-sided platform connecting **customers**, **riders** and **merchants**, run from a web-based **admin & dispatch portal**.

![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=flat&logo=expo&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white)

**Status:** Google Play closed testing → preparing for production release

</div>

> **Note:** This repository is a portfolio showcase. The application source code is kept in a private repository.

---

## 📌 The Problem

Smaller towns in South Cotabato rely on informal delivery arrangements — text messages, personal contacts and cash-only deals with no tracking. ORANGE RIDER gives customers, local stores and riders one app for booking, tracking and paying for deliveries, with an admin team overseeing operations.

## ⚙️ What It Does

| Role | Key features |
|---|---|
| 👤 **Customer** | Book pick-up & delivery, pabili (buy-for-me), food, grocery, parcel and document delivery · pin pickup/drop-off on a map · see nearby online riders · choose payment method · chat with rider/merchant · order history |
| 🛵 **Rider** | Motorcycle and tricycle riders · go online/offline with GPS location · accept and complete deliveries · status updates · cash remittance to the platform |
| 🏪 **Merchant** | Store profile with approval flow · product & menu management (price, category, sold-out toggle) · store hours & operating days · exact store map pin · incoming-order dashboard |
| 🖥️ **Admin** | Live operations map · live dispatch · rider applications & customer verification · merchant management · payments & remittance · adjustable fares and commission · support inbox · reports & audit · light/dark mode |

## 🧠 Technical Highlights

- **Route-based fare calculation** — fares are computed from the actual road distance between the two pins (OSRM routing on OpenStreetMap), using one uniform fare model across all three service areas.
- **Role-based access** — one Supabase backend serves four roles; data access is enforced with PostgreSQL Row Level Security policies.
- **Live location** — rider GPS positions are shown on Leaflet / OpenStreetMap maps in both the customer app and the admin portal.
- **Admin-configurable business rules** — base fare, per-km rate, minimum fare and platform commission are set from the admin portal, not hard-coded.
- **Multiple payment flows** — cash before purchase (for pabili), cash on delivery, and online payment.
- **Production readiness** — Firebase Crashlytics for crash reporting, Google Play data-safety declaration, closed testing track.

## 🏗️ Architecture

```
┌──────────────────────────┐        ┌──────────────────────────┐
│  Mobile app (Expo / RN)  │        │  Admin & dispatch portal │
│  Customer · Rider ·      │        │  Vite + TypeScript       │
│  Merchant                │        │  Hosted on Vercel        │
└────────────┬─────────────┘        └────────────┬─────────────┘
             │                                   │
             └───────────────┬───────────────────┘
                             ▼
              ┌──────────────────────────────┐
              │           Supabase           │
              │  Auth · PostgreSQL + RLS ·   │
              │  Storage                     │
              └──────────────────────────────┘
                             │
              OpenStreetMap / OSRM (maps & routing)
```

---

## 📸 Screenshots

### Customer app

<p align="center">
  <img src="CUSTOMER-DASHBOARD.jfif" width="200" alt="Customer home screen" />
  <img src="CUSTOMER%20LIVE%20MAP.jfif" width="200" alt="Nearby riders live map" />
  <img src="BOOKING%20SCREEN.jfif" width="200" alt="Booking screen with map pins" />
  <img src="MODE%20OF%20PAYMENT.jfif" width="200" alt="Payment method and fare" />
</p>
<p align="center"><sub>Home &nbsp;·&nbsp; Nearby riders map &nbsp;·&nbsp; Booking &nbsp;·&nbsp; Payment & automatic fare</sub></p>

### Merchant app & messaging

<p align="center">
  <img src="MERCAHNT%20DASHBOARD.jfif" width="200" alt="Merchant dashboard" />
  <img src="MERCHANT%20MENU.jfif" width="200" alt="Merchant product menu" />
  <img src="MERCHANT%20SCHEDULE.jfif" width="200" alt="Merchant store hours" />
  <img src="MESSAGING.jfif" width="200" alt="Customer and merchant chat" />
</p>
<p align="center"><sub>Merchant dashboard &nbsp;·&nbsp; Products & menu &nbsp;·&nbsp; Store hours &nbsp;·&nbsp; In-app messaging</sub></p>

### Admin & dispatch portal

<p align="center">
  <img src="admin%20dashboard.PNG" width="800" alt="Admin control center, light mode" />
</p>
<p align="center">
  <img src="admindarkmode.PNG" width="800" alt="Admin control center, dark mode" />
</p>
<p align="center"><sub>Control center with live map, rider status, revenue and review queue — light & dark mode</sub></p>

---

## 🛠️ Tech Stack

| Layer | Tools |
|---|---|
| Mobile | React Native, Expo, TypeScript |
| Web admin | Vite, TypeScript, Vercel |
| Backend | Supabase (Auth, PostgreSQL, Row Level Security, Storage) |
| Maps & routing | Leaflet, OpenStreetMap, OSRM |
| Monitoring | Firebase Crashlytics |
| Distribution | Google Play Console (closed testing) |

## 👨‍💻 About the Developer

Built by **Rex Casinto** — full-stack mobile app developer using AI-assisted workflows to design, build, test and ship real products.

📂 More projects: [github.com/racasinto-hash](https://github.com/racasinto-hash)
