# COMP 3123 Assignment 2 — Frontend (React / Axios / TanStack)

ReactJS client for the StaffVault Employee Management application.

## Features

- React 19 + Vite + Tailwind CSS v4 + `react-router-dom`
- Centralized Axios client with JWT Bearer interceptor, automatic `401` session handling, `429` cooldown feedback, and field-level `400` validation mapping
- TanStack Query (`@tanstack/react-query`) for cached search/CRUD mutations and `/health` polling
- TanStack Table (`@tanstack/react-table`) for sortable employee directory columns with profile picture avatars
- Signup, Login (username or email), Protected Routes, Add/Edit modals with photo preview, Detail view, Search/Filter bar, and Delete confirmation

## Setup

```bash
cp .env.example .env
npm install
npm run dev
```

## Production Build

```bash
npm run build
```
