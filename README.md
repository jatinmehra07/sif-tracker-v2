# SIF Tracker v2

A full-stack Next.js 16 application tracking **Indian Specialised Investment Funds (SIFs)** with PostgreSQL storage, reactive data fetching, and automated GitHub Actions sync workflows.

**Live Demo:** [sif-tracker-v2.vercel.app](https://sif-tracker-v2.vercel.app)

![SIF Tracker v2 Live Preview](./docs/preview.png)

> Supersedes the archived `sif-tracker` (v1) repository.

## Key Features

- **Automated Data Pipelines:** Scheduled GitHub Actions workflows (`.github/workflows/sync.yml` and `.github/workflows/sync-aum.yml`) keep NAV and AUM records fresh.
- **Serverless Postgres Schema:** Structured relational schema in `db/schema.sql` running on `@neondatabase/serverless`.
- **Fast Reactive UI:** Built with Next.js 16 App Router, React 19, Tailwind CSS v4, and SWR.
- **API Routes:** Dedicated server endpoints inside `app/api/`.

## Tech Stack

- **Framework:** Next.js 16.4 (App Router), React 19.3, TypeScript
- **Database:** Neon Serverless PostgreSQL (`@neondatabase/serverless`)
- **Data Fetching & Styling:** SWR, Tailwind CSS v4
- **Automation & Hosting:** GitHub Actions, Vercel

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser. Ensure your Neon database connection string is configured in `.env.local`.

## Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Run local development server |
| `npm run build` | Build production Next.js bundle |
| `npm run start` | Start production server |
| `npm run lint` | Run ESLint |
