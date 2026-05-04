# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.

## Artifacts

### Serenity Massage & Wellness (`artifacts/serenity-spa`)

A boutique massage spa marketing site with online booking. Customers reserve a time and pay in store at their appointment.

- **Frontend**: React + Vite + Wouter + TanStack Query + framer-motion + Tailwind v4 + shadcn-style components
- **Theme**: sage green / warm clay / cream, Fraunces serif + Plus Jakarta Sans
- **Pages**: Home, Services, Service detail, Book (4-step flow), Booking confirmation, About, Contact, 404
- **API hooks**: imported from `@workspace/api-client-react` (Orval-generated)

### API Server (`artifacts/api-server`)

Express server backing the spa site.

- **Routes**: services list/detail, availability (9am–8pm, 30-min slots, overlap detection), bookings CRUD + summary
- **DB schemas**: `lib/db/src/schema/services.ts`, `lib/db/src/schema/bookings.ts` — 8 services seeded
- **Booking references**: `SR-XXXXXX` format generated server-side

