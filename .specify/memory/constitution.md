<!--
  Sync Impact Report:
  - Version change: 1.1.0 → 1.2.0
  - Modified principles: VIII. Calidad y Testing Riguroso (added BDD)
  - Added sections: Documentación
  - Removed sections: N/A
  - Templates requiring updates: spec-template.md ✅, plan-template.md ✅, tasks-template.md ✅, checklist-template.md ✅
  - Follow-up TODOs: None
-->

# Vibrans Barbería Constitution

## Core Principles

### I. Hexagonal Architecture (Puertos y Adaptadores)
El dominio debe ser puro, sin dependencias de frameworks, bases de datos ni
bibliotecas externas. Las entidades, value objects, repositorios (puertos) y
eventos de dominio residen en `packages/core`. Los adaptadores (Prisma, API
Routes, Event Bus) se implementan en `apps/` o `packages/` de infraestructura.
Nunca importar directamente desde la infraestructura hacia el dominio.

### II. Event-Driven desde el Día 1
Todas las operaciones de negocio que generan efectos secundarios (notificar,
actualizar agenda, etc.) deben disparar Domain Events. El Event Bus es
in-process (EventEmitter) al inicio, con persistencia en tabla de Outbox para
garantizar entrega. La capa de dominio define los eventos; los handlers son
adaptadores intercambiables. Mañana se reemplaza el bus por RabbitMQ/Kafka sin
tocar el dominio.

### III. Monorepo con Turborepo
El proyecto es un monorepo gestionado con Turborepo. Cada `apps/` es una unidad
de deploy independiente (web, admin, api, worker). Los `packages/` contienen
código compartido (core, db, events, validation, config). Turborepo reconstruye
y redeploya solo los proyectos afectados por un cambio, gracias al DAG de
dependencias. Commits atómicos que pueden tocar múltiples paquetes.

### IV. Exportable y Sin Vendor Lock-In
Ningún componente del sistema debe depender de un proveedor específico de
infraestructura. La DB se accede vía ORM (Prisma/Drizzle) — cambiar de
Supabase a Neon o a Postgres autogestionado solo requiere cambiar el connection
string. El frontend se deploya en Vercel hoy y en cualquier VPS con Node
mañana. Docker Compose garantiza entorno local idéntico al de producción.

### V. Validación y Contratos Compartidos
Los schemas de validación (Zod) se definen en `packages/validation` y se
comparten entre frontend y backend. Cualquier cambio en un contrato (request,
response, evento) se refleja inmediatamente en ambos lados por estar en el mismo
repo. Tipos de TypeScript se generan desde los schemas de Zod.

### VI. Simplicity (YAGNI) con Visión de Futuro
No se implementa nada que no sea necesario para el sprint actual. Micro-frontends,
CQRS, Kafka, etc. se evalúan solo cuando el problema lo exige. La arquitectura
hexagonal y el event-driven ya garantizan que el sistema pueda evolucionar sin
rewrites. Preferir código explícito sobre abstracciones prematuras.

### VII. Seguridad por Defecto (Backend y Frontend)
Toda entrada de usuario DEBE ser validada con Zod antes de procesarse (backend
y frontend). Las API Routes deben verificar autenticación y autorización en cada
endpoint — nunca confiar en el cliente. Proteger contra XSS (escapado de output,
Content-Security-Policy), CSRF (SameSite cookies, tokens) e inyección SQL (ORM
parametrizado). No exponer información sensible en errores (stack traces, internals).
Usar HTTPS siempre y secrets gestionados con env vars (no hardcodeados). En el
frontend, no incluir secrets ni API keys en el bundle del cliente; usar Next.js
middleware o BFF (Backend for Frontend) para delegar llamadas sensibles al
servidor.

### VIII. Calidad y Testing Riguroso
El código debe pasar por un pipeline de calidad antes de mergear:
- **TypeScript strict mode**: `strict: true` en tsconfig — sin `any` implícitos
- **Linting**: ESLint con reglas de seguridad y accesibilidad. Sin warnings en CI
- **Formatting**: Prettier con reglas compartidas. Código formateado antes de commit
- **BDD (Behavior-Driven Development)**: Los features se definen en lenguaje
  Gherkin (Given/When/Then) usando Cucumber o similar. Los escenarios BDD son
  la fuente de verdad del comportamiento esperado y se automatizan con
  Playwright. Cada user story en los specs debe tener al menos un escenario
  BDD que valide el flujo feliz y un escenario de error
- **Testing**: Tests unitarios para el dominio (vitest), tests de integración
  para adaptadores (Prisma, API Routes). Tests E2E con Playwright que ejecutan
  los escenarios BDD contra la app real. Mínimo 80% de cobertura en capa de
  dominio. Smoke test del flujo crítico de reserva antes de cada deploy
- **Type safety**: Zod schemas como fuente de verdad para tipos. Sin duplicación
  manual de tipos entre frontend y backend
- **Code Review**: Todo PR debe ser revisado por al menos otra persona. No se
  mergea código sin aprobación ni con checks de CI fallando

## Technology Stack

| Capa | Tecnología | Justificación |
|---|---|---|
| Frontend/Backend | Next.js (React) | SSR/SSG, API Routes, despliegue gratis en Vercel |
| DB | PostgreSQL | Relacional, madura, soporte en Supabase/Neon gratis |
| ORM | Prisma o Drizzle | Abstracción de DB, cambio de proveedor sin dolor |
| Validación | Zod | Schemas compartidos frontend/backend |
| DI | tsyringe | Inyección de dependencias liviana para desacoplar capas |
| Event Bus | In-process (EventEmitter) + Outbox en DB | Event-driven desde el inicio sin infra pesada |
| Container | Docker Compose | Entorno local reproducible, deploy futuro a VPS |
| Monorepo | Turborepo + npm/pnpm workspaces | Build cache, deploys parciales, código compartido |
| Hosting | Vercel (free tier) | Next.js nativo, 100GB ancho de banda gratis |
| Auth | Supabase Auth o NextAuth.js | Autenticación con email/Google, exportable |
| Linting | ESLint + Prettier | Reglas compartidas, seguridad y accesibilidad |
| Testing | Vitest + Playwright + Cucumber | Tests unitarios, integración, E2E y BDD |
| Documentation | Storybook +README + ADRs | UI components文档, quickstart, decisiones arquitectónicas |
| Security | Zod + Helmet + CSP | Validación en frontera, headers HTTP seguros |

## Development Workflow

1. **Feature por rama**: Cada feature se desarrolla en una rama derivada de
   `main` siguiendo la numeración secuencial de speckit.
2. **Commits atómicos**: Un commit debe representar un cambio completo y
   funcional. Preferir varios commits pequeños sobre uno gigante.
3. **Pull Request obligatorio**: Todo cambio a `main` pasa por PR con revisión.
4. **Tests**: Las entidades de dominio deben tener tests unitarios. Las
   integraciones con DB requieren tests de integración contra PostgreSQL real.
5. **Validación de esquemas**: Toda API Route o Server Action debe validar
   input/output con Zod.
6. **Eventos documentados**: Cada Domain Event nuevo se registra en la
   documentación del paquete `packages/events`.
7. **BDD primero**: Antes de implementar una feature, se escriben los
   escenarios Gherkin en el spec correspondiente. Esos escenarios guían la
   implementación y se automatizan como tests de aceptación.

## Documentación

El proyecto debe mantener documentación viva y accesible:

### Para desarrolladores
- **README.md** en la raíz: qué es el proyecto, stack, cómo levantar entorno
  local con Docker Compose, cómo ejecutar tests
- **docs/architecture.md**: diagramas y decisiones de arquitectura ( hexágono,
  event-driven, monorepo)
- **docs/adr/**: Architecture Decision Records para decisiones importantes
  (ej: "por qué Prisma", "por qué Next.js API Routes")
- **docs/events.md**: catálogo de Domain Events con payload, quien lo emite y
  quien lo consume
- **docs/api.md**: documentación de endpoints generada desde los schemas Zod

### Para UI
- **Storybook** en `packages/ui`: catálogo de componentes con variantes y
  estados. Cada componente nuevo debe tener su historia documentada

### Para negocio
- **backlog/backlog.md**: features de alto nivel con prioridades
- Los **specs** en Gherkin dentro de cada feature specification funcionan como
  documentación viva del comportamiento esperado

### Security Checklist (obligatorio por feature)

Cada especificación de feature debe incluir validación explícita de:

- [ ] Autenticación: ¿el endpoint requiere sesión? ¿está protegido?
- [ ] Autorización: ¿el usuario tiene permiso para esta acción?
- [ ] Validación de input: ¿se valida con Zod antes de procesar?
- [ ] Sanitización de output: ¿se escapan datos antes de renderizar?
- [ ] Rate limiting: ¿aplica límite de peticiones?
- [ ] Secrets: ¿hay alguna credencial hardcodeada?
- [ ] Errores: ¿se ocultan detalles internos en respuestas de error?

## Governance

Esta constitución es la autoridad máxima sobre decisiones técnicas y de
arquitectura en el proyecto Vibrans Barbería.

- **Enmiendas**: Cualquier cambio a la constitución requiere documentar la
  propuesta, justificar el cambio, y ser aprobado.
- **Versionado**: MAJOR para cambios incompatibles (eliminación de principios),
  MINOR para nuevas secciones/principios, PATCH para aclaraciones.
- **Revisión**: Cada 3 meses se revisa la constitución para asegurar que sigue
  reflejando las necesidades del proyecto.
- **Excepciones**: Una excepción a un principio debe documentarse en el
  spec/task correspondiente con justificación explícita. Las excepciones
  expiran al finalizar el sprint.

**Version**: 1.2.0 | **Ratified**: 2026-05-09 | **Last Amended**: 2026-05-09
