# MyDiscountKa Admin Dashboard

A modern admin dashboard built with **Next.js 15**, **TypeScript**, **Tailwind CSS**, **Zustand**, and **Firebase**.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 15 (App Router) |
| Language | TypeScript |
| Styling | Tailwind CSS v3 |
| State Management | Zustand (with persist middleware) |
| Backend | Firebase (Auth + Firestore) |
| Maps | React Leaflet + OpenStreetMap |

## Features

- 🔐 **Auth** — Firebase Auth login (demo: admin@bestcount.ph / admin123)
- 📊 **Overview** — Animated stat cards + recent orders
- 🏪 **Merchants** — CRUD with activate/deactivate toggle
- 👥 **Users** — Directory with search and role badges
- 🧾 **Orders** — Full order history with status filter
- 🏍️ **Riders** — Rider management with vehicle types and ratings
- 🗺️ **Map** — Live map showing rider + merchant locations via react-leaflet

## Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Configure Firebase

```bash
cp .env.example .env.local
# Edit .env.local with your Firebase project credentials
```

### 3. Run development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

## Firebase Setup

1. Create a Firebase project at [firebase.google.com](https://firebase.google.com)
2. Enable **Authentication** → Email/Password provider
3. Create **Firestore Database** in production mode
4. Add your web app and copy the config to `.env.local`
5. Create an admin user in Firebase Auth with email `admin@bestcount.ph`
6. In Firestore, add a document in `/users/{uid}` with `{ role: "admin" }`

## Replacing Mock Data with Firebase

Currently the app uses in-memory mock data (see `lib/mockData.ts` and `lib/api.ts`).

To connect real Firebase data, update the functions in `lib/api.ts`:

```typescript
import { collection, getDocs, addDoc, updateDoc, doc } from "firebase/firestore";
import { db } from "./firebase";

// Example: replace getMerchants()
export async function getMerchants(): Promise<Merchant[]> {
  const snap = await getDocs(collection(db, "merchants"));
  return snap.docs.map(d => ({ id: d.id, ...d.data() } as Merchant));
}
```

## Project Structure

```
app/
  layout.tsx          # Root layout
  page.tsx            # Auth redirect
  login/page.tsx      # Login screen
  dashboard/
    layout.tsx        # Dashboard shell (sidebar + guards)
    page.tsx          # Overview
    merchants/        # Merchant management
    users/            # User directory
    orders/           # Order history
    riders/           # Rider management ← NEW
    map/              # Live map ← NEW

components/
  Sidebar.tsx         # Navigation sidebar
  LoadingOverlay.tsx  # Full-screen spinner
  ToastContainer.tsx  # Toast notifications
  StatCard.tsx        # Animated stat cards
  StatusBadge.tsx     # Colored status pills
  PageHeader.tsx      # Reusable page header
  MerchantModal.tsx   # Add merchant form
  RiderModal.tsx      # Add rider form ← NEW
  MapView.tsx         # Leaflet map ← NEW

store/
  authStore.ts        # Zustand auth + persist
  uiStore.ts          # Loading, toasts, sidebar
  dataStore.ts        # All data + fetch actions

lib/
  firebase.ts         # Firebase init
  api.ts              # Service layer (swap for Firebase)
  mockData.ts         # Demo data

types/
  index.ts            # Shared TypeScript interfaces
```
