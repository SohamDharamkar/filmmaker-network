# CineCore

All-in-one SaaS platform for film and media professionals.

## Tech Stack
- Next.js (App Router)
- Prisma + PostgreSQL
- NextAuth
- Tailwind CSS
- Stripe

## Getting Started

1. **Install dependencies:**
   ```bash
   npm install
   # or
   pnpm install
   ```
2. **Set up your environment variables:**
   - Copy `.env.example` to `.env` and fill in your values.
3. **Set up the database:**
   ```bash
   npx prisma migrate dev --name init
   ```
4. **Run the development server:**
   ```bash
   npm run dev
   # or
   pnpm dev
   ```

## Deployment
- Deploy frontend to [Vercel](https://vercel.com/)
- Deploy backend/database to [Railway](https://railway.app/) or [Render](https://render.com/)

## Features
- Authentication (NextAuth + Prisma)
- User profiles & networking
- Job marketplace
- Project management
- Equipment & studio rental
- Messaging system

---

MIT License 