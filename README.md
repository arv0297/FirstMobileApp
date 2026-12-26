# FirstMobileApp

Monorepo de FirstMobileApp: backend Rails API-only con GraphQL, web React + Vite + Apollo y móvil Expo (Fase 1).

## Estado

Fase 0 completada: esqueleto mínimo levantable con Docker Compose. Sin autenticación ni pruebas todavía; se añaden en commits aparte.

## Stack

- Backend: Ruby 4.0.10, Rails 8.1.4.1 API-only, GraphQL 2.6.17, Sidekiq 8.1.8, PostgreSQL 18 y Redis 8 (`backend/`).
- Web: React 19, Vite 8, TypeScript 6.0.3 y Apollo Client 4 (`web/`).
- Orquestación: Docker Compose (`compose.yaml`).
- Móvil: Expo SDK 58 fuera de Docker (Fase 1).

## Inicio rápido

Requisitos: Docker y Docker Compose (sin Ruby ni Node en el host).

```bash
cp .env.example .env
docker compose up -d --build
```

- Web: http://localhost:5173
- GraphQL: http://localhost:3000/graphql
- Healthcheck API: http://localhost:3000/up

## Documentación

- `AGENTS.md`: guía de agentes, reglas, alcance y Git Flow.
- `docs/PLAN.md`: fases, alcance y pendientes.
- `docs/STACK.md`: decisiones y stack.
- `docs/VERSIONS.md`: versiones fijadas y digests.
- `docs/UPGRADES.md`: historial de actualizaciones.

## Flujo de trabajo (Git Flow)

- `main`: rama estable; solo recibe releases y hotfixes.
- `develop`: rama de integración diaria.
- `feature/*`, `release/*` y `hotfix/*` según Git Flow.
