# replit.md

## Overview

This is a **Password Generator** web application that creates passwords based on a username input. Users type a username, the app generates a password by reversing the username, capitalizing the first letter, and appending a random number and symbol. The app also maintains a history log of generated passwords stored in PostgreSQL.

The stack is a full-stack TypeScript monorepo with a React frontend (Vite) and Express backend, using PostgreSQL with Drizzle ORM for data persistence.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Project Structure
- **`client/`** — React frontend (Vite-powered SPA)
- **`server/`** — Express backend API
- **`shared/`** — Shared types, schemas, and API route definitions used by both client and server
- **`migrations/`** — Drizzle-generated database migrations
- **`script/`** — Build scripts

### Frontend Architecture
- **Framework**: React with TypeScript, bundled by Vite
- **Routing**: `wouter` for client-side routing (single page: Home + 404)
- **State/Data Fetching**: `@tanstack/react-query` for server state management
- **UI Components**: shadcn/ui (new-york style) with Radix UI primitives, styled with Tailwind CSS
- **Animations**: `framer-motion` for smooth transitions
- **Input Handling**: `use-debounce` to debounce username input before API calls (600ms)
- **Fonts**: Outfit (display), DM Sans (body), JetBrains Mono (password display)
- **Dark Theme**: The app uses a dark, tech-focused color palette defined via CSS variables in `client/src/index.css`
- **Path Aliases**: `@/` maps to `client/src/`, `@shared/` maps to `shared/`

### Backend Architecture
- **Framework**: Express 5 on Node.js with TypeScript (run via `tsx`)
- **API Design**: RESTful JSON API with two endpoints:
  - `POST /api/generate` — Accepts `{ username }`, returns `{ password, explanation }`
  - `GET /api/history` — Returns the 10 most recent generation logs (username + timestamp only, no passwords exposed)
- **Validation**: Zod schemas defined in `shared/schema.ts` and `shared/routes.ts`, used on both client and server
- **API Contract**: Route definitions in `shared/routes.ts` provide a typed contract (method, path, input schema, response schemas) shared between frontend and backend
- **Storage Pattern**: `IStorage` interface in `server/storage.ts` with `DatabaseStorage` implementation — allows swapping storage backends

### Database
- **Database**: PostgreSQL (required, via `DATABASE_URL` environment variable)
- **ORM**: Drizzle ORM with `drizzle-zod` for schema-to-Zod conversion
- **Schema**: Single table `generation_logs` with columns: `id` (serial PK), `username` (text), `generated_password` (text), `created_at` (timestamp, defaults to now)
- **Schema Push**: Use `npm run db:push` (runs `drizzle-kit push`) to sync schema to database

### Build & Development
- **Dev**: `npm run dev` runs the server with `tsx` which handles both the Express API and Vite dev server middleware (HMR enabled)
- **Production Build**: `npm run build` runs a custom script (`script/build.ts`) that builds the client with Vite and bundles the server with esbuild. Output goes to `dist/`
- **Production Start**: `npm start` runs `node dist/index.cjs`
- **Vite Dev Integration**: In development, `server/vite.ts` sets up Vite as middleware on the Express server with HMR via WebSocket at `/vite-hmr`

### Key Design Decisions
1. **Shared API contract** — Route definitions and Zod schemas live in `shared/` so both client and server stay in sync on types and validation
2. **Debounced auto-generation** — The frontend auto-generates passwords as the user types (debounced at 600ms), rather than requiring a button click
3. **Query invalidation** — After generating a password, the history query is automatically invalidated to refresh the list
4. **Dark-only theme** — No light mode toggle; the app uses a fixed dark color scheme

## External Dependencies

### Required Services
- **PostgreSQL Database** — Required. Connection string must be provided via `DATABASE_URL` environment variable. Used with `pg` (node-postgres) pool and Drizzle ORM.

### Key NPM Packages
- **Frontend**: React, Vite, wouter, @tanstack/react-query, framer-motion, use-debounce, shadcn/ui components (Radix UI + Tailwind CSS), date-fns, lucide-react
- **Backend**: Express 5, drizzle-orm, drizzle-zod, pg, zod, connect-pg-simple
- **Build Tools**: esbuild (server bundling), Vite (client bundling), tsx (TypeScript execution)
- **Replit Plugins**: @replit/vite-plugin-runtime-error-modal, @replit/vite-plugin-cartographer (dev only), @replit/vite-plugin-dev-banner (dev only)