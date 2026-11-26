# Loop — Finance & Habit Tracker

A personal dashboard that brings money and habits together: track spending, net worth and investments next to the daily habits you want to build.

## Features

- **Habits** — create habits, track streaks and see progress per habit.
- **Focus mode** — distraction-free view for the day's priorities.
- **Finance** — income and expenses overview with charts.
- **Net worth & investments** — portfolio tracking with live market prices (Yahoo Finance).
- **Plans & payments** — subscription plans with Stripe Checkout and webhook-driven billing.
- **Auth** — email/password sign-up with email verification (Supabase Auth + Resend).
- **Light / dark theme**.

## Tech stack

Next.js 16 · React 19 · TypeScript · Supabase (Postgres + Auth) · Stripe · Resend · Recharts · Tailwind CSS · Radix UI

## Getting started

```bash
git clone https://github.com/Kayo04/Loop.git
cd Loop
npm install
```

Create a `.env.local` file:

```env
NEXT_PUBLIC_APP_URL=http://localhost:3000
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
RESEND_API_KEY=
```

```bash
npm run dev   # http://localhost:3000
```

## Author

**Tiago Ribeiro** — [LinkedIn](https://www.linkedin.com/in/tiago-dos-santos-ribeiro-4b8572200/) · [GitHub](https://github.com/Kayo04)
