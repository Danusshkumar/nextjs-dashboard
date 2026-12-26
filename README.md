# Next.js Financial Dashboard

A full-stack financial dashboard built with Next.js (App Router), TypeScript, Tailwind CSS, and PostgreSQL following the [Next.js App Router Course](https://nextjs.org/learn).

## Features
- **Authentication:** Protected `/dashboard` routes using NextAuth v5 (`Credentials` provider + `bcrypt` + `zod`)
- **Dashboard Overview (`/dashboard`):** Revenue chart, summary cards, and latest invoices with streaming loading skeletons
- **Invoices CRUD (`/dashboard/invoices`):** Search, pagination, create, edit, and delete using Next.js Server Actions and `zod` validation
- **Customers (`/dashboard/customers`):** Customer directory table

## Tech Stack
- Next.js 16 (App Router, Turbopack, Server Actions), React 19, TypeScript
- PostgreSQL (`postgres`), NextAuth v5, `bcrypt`, `zod`, Tailwind CSS

## Run Locally
1. Set `POSTGRES_URL` and `AUTH_SECRET` in `.env`
2. Install and run:
```bash
pnpm install
pnpm dev
```
3. Visit `/seed` once to initialize demo tables and data.
