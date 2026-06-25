# Hotel Management App

A full-stack hotel booking and management web app built with Next.js 13, Sanity CMS, Stripe payments, and NextAuth authentication.

## Features
- Browse and search hotel rooms
- Room booking with date picker
- Stripe payment integration
- User auth via NextAuth
- Room reviews and ratings
- CMS-powered content via Sanity
- Dark/light theme toggle
- Admin dashboard with booking charts

## Tech Stack
- **Frontend:** Next.js 13, React, TypeScript, Tailwind CSS
- **CMS:** Sanity
- **Auth:** NextAuth
- **Payments:** Stripe
- **Charts:** Chart.js

## Getting Started

```bash
npm install
npm run dev
```

Open `http://localhost:3000`

## Environment Variables

Create a `.env.local` file:
```
NEXTAUTH_SECRET=
NEXTAUTH_URL=
NEXT_PUBLIC_SANITY_PROJECT_ID=
NEXT_PUBLIC_SANITY_DATASET=
STRIPE_SECRET_KEY=
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=
```
