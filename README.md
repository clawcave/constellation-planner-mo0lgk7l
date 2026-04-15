# Constellation Planner

A playful task and habit planner where each task becomes a “star” you place on a nightly sky canvas, connecting stars into custom constellations that represent projects or routines. Users can create tasks, assign due dates/tags, drag stars to arrange clusters, and mark completion to make stars glow or fade; progress is visualized via a simple sky “brightness” meter and streak counts. Everything runs client-side with localStorage, and the UI is split into clear components: Task Form + List, Sky Canvas (drag/drop), Constellation Builder (connect/label), and Stats/Filters panel.

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
