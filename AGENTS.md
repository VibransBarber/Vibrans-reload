<!-- SPECKIT START -->
For additional context about technologies to be used, project structure,
shell commands, and other important information, read the current plan

## Project: Vibrans Barbería

Tech decisions are documented in `.specify/memory/constitution.md`.
- **Stack**: Next.js (React) + PostgreSQL + Prisma + Zod
- **Architecture**: Hexagonal (Puertos y Adaptadores) + Event-Driven
- **Monorepo**: Turborepo con apps/web, apps/admin, packages/core, etc.
- **Hosting**: Vercel (free tier), DB en Supabase o Neon (free tier)
- **Container**: Docker Compose para entorno local
<!-- SPECKIT END -->
