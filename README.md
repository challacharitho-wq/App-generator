# App-generator

Config-driven CRM and internal app generator built with Next.js 14, Prisma, and PostgreSQL.

## Problem it solves

Small teams frequently rebuild the same CRUD screens, role-gated tables, and CSV import flows for every internal tracker. This project stores app configuration and entity records in PostgreSQL so new entities and views can be driven from configuration state rather than hardcoding separate tables per workflow.

## How it works

The Next.js App Router (`app/`) serves both the UI and API routes, with `middleware.ts` and `auth.ts` enforcing session checks via NextAuth v5 beta (`@auth/prisma-adapter`). The Prisma schema (`prisma/schema.prisma`) keeps the data model intentionally compact with three core models: `User`, `EntityRecord`, and `AppConfigState`. CSV uploads are parsed using `papaparse`, passwords are hashed with `bcryptjs`, and translations are configured with `next-i18next`.

## Stack

- Next.js 14 (App Router) + React 18 + TypeScript: keeps frontend views, server actions, and auth middleware in one deployable repo.
- Prisma 6 + PostgreSQL: typed queries and migrations for `User`, `EntityRecord`, and `AppConfigState`.
- NextAuth v5 beta + `bcryptjs`: database-backed sessions and password hashing without external auth vendor lock-in.
- `papaparse`: reliable client/server CSV ingestion for bulk record imports.
- Tailwind CSS + Radix Dropdown / Base UI + `shadcn`: composable primitives without rigid styling lock-in.

## Run it locally

Prerequisites: Node.js 20+, PostgreSQL database.

```bash
npm install
npx prisma generate
npx prisma db push
npm run dev
```

Build and run production server:

```bash
npm run build
npm start
```

Lint:

```bash
npm run lint
```

Environment variables (see `.env.example`):
- `DATABASE_URL` (PostgreSQL connection string)
- `NEXTAUTH_SECRET`
- `NEXTAUTH_URL`

## Screenshot

Capture the main entity builder or table view and save it as `docs/app-generator.png`.

## Status and known limitations

- Core schema, auth setup, and UI components are implemented.
- No automated test suite yet.
- Uses `next-auth` v5 beta, which has breaking API changes between beta releases.
- Debug log files (`build-log.txt`, `next-dev.err.log`, `next-dev.out.log`) were committed in the root directory and should be removed.

## What I would build next

- Add Zod validation schemas for `AppConfigState` JSON payloads to prevent malformed configs from breaking rendered views.
- Add integration tests for CSV import and auth-protected API routes.
- Pin or upgrade `next-auth` once a stable v5 release is selected.
