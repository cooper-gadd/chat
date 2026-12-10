# Chat

A [Next.js](https://nextjs.org) AI chat application built with the Vercel AI SDK, Drizzle ORM, and PostgreSQL.

## Getting Started

1. Install dependencies:

```bash
bun install
```

2. Copy `.env.example` to `.env` and fill in your environment variables (`DATABASE_URL` and `OPENAI_API_KEY`):

```bash
cp .env.example .env
```

3. Push the database schema (or run migrations):

```bash
bun run db:push
# or
bun run db:migrate
```

4. Start the development server:

```bash
bun dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to view the app.

## Available Scripts

- `bun dev` — Start the Next.js development server
- `bun run build` — Build the application for production
- `bun start` — Start the production server
- `bun run lint` — Run ESLint
- `bun run db:generate` — Generate Drizzle migrations
- `bun run db:migrate` — Run Drizzle migrations
- `bun run db:push` — Push the Drizzle schema to the database
- `bun run db:studio` — Open Drizzle Studio
