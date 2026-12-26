# AGENTS.md — Guía universal para agentes de IA

Única fuente de verdad para cualquier IA que trabaje en este repo. Los archivos de herramientas (`CLAUDE.md`, `GEMINI.md`, `.github/copilot-instructions.md`, `.cursor/rules/00-project.mdc`) solo apuntan aquí.

## Contexto

- Proyecto: **FirstMobileApp** (monorepo).
- Stack baseline v0.1.0: Ruby 4.0.10 + Rails 8.1.4.1 API-only + GraphQL; web React + Vite + Apollo; móvil Expo SDK 58 fuera de Docker; PostgreSQL 18, Redis 8, Docker Compose.
- Estado: Fase 0 completada; esqueleto mínimo (backend Rails+GraphQL `ping`, web Vite+React+Apollo, Compose). Sin autenticación ni pruebas todavía; se añaden en commits aparte.
- Móvil: Android primero, iOS después; instalación manual solo en dispositivos propios. Sin tiendas por ahora.

## Documentos (leer solo lo necesario)

| Documento | Contenido | Cuándo leerlo |
|---|---|---|
| `docs/STACK.md` | Por qué cada herramienta y baseline v0.1.0 | Dudas de arquitectura o elección |
| `docs/VERSIONS.md` | Versiones vigentes y reglas de fijado | Tocar dependencias o imágenes |
| `docs/UPGRADES.md` | Historial de actualizaciones, estabilidad y fallos | Antes y después de actualizar |
| `docs/PLAN.md` | Fases, alcance y pendientes | Retomar trabajo o dudas de alcance |

## Reglas duras

- No cambiar versiones, dependencias ni imágenes base sin aprobación explícita del usuario.
- Toda actualización (incluido un patch) se registra en `docs/UPGRADES.md` y se refleja en `docs/VERSIONS.md`.
- Prohibido `latest` en imágenes; versiones fijas y lockfiles versionados.
- No instalar Ruby ni Node en el host: backend y web corren vía Docker Compose. Móvil fuera de Docker.
- Cambios mínimos; leer antes de editar; no refactorizar lo no pedido; sin código muerto ni comentarios obvios.
- No ejecutar `git commit`, `git push`, `git tag`, `gh pr create/merge`, `gh release` sin aprobación. Antes mostrar `git status` y `git diff` (incluido `--staged`) y proponer mensaje.
- No trabajar en tiendas, normativas ni verificación de desarrollador ahora; está diferido en `docs/PLAN.md`.
- Responder en español y breve: qué cambió y por qué. Citar `ruta:línea`.

## Flujo de trabajo (Git Flow)

- `main`: rama estable; solo recibe merges de `release/*` y `hotfix/*`; cada release se etiqueta con tag.
- `develop`: rama de integración; base para el desarrollo diario.
- `feature/<nombre>`: sale de `develop` y se integra de vuelta en `develop`.
- `release/<versión>`: sale de `develop`, se integra en `main` (con tag) y en `develop`.
- `hotfix/<nombre>`: sale de `main` y se integra en `main` y `develop`.
- No trabajar directamente en `main`; mantener commits pequeños y mensajes claros.

## Alcance acotado (obligatorio)

- Implementar únicamente lo pedido explícitamente en el mensaje actual; no ampliar alcance ni adelantar fases.
- No crear pantallas, componentes, endpoints, modelos, migraciones, pruebas, dependencias ni archivos extra si no fueron solicitados. Si parecen necesarios, proponerlos y esperar aprobación.
- No interpretar “esqueleto”, “configuración” o “base” como permiso para implementar funcionalidades completas.
- Ante ambigüedad o varias opciones, preguntar antes de asumir; ofrecer opciones concretas y recomendar una.
- Limitar cada cambio a los archivos mínimos necesarios; no refactorizar ni “mejorar” de paso.
- Al terminar, indicar solo lo cambiado y lo que quedó fuera de alcance; no hacer commits automáticos.

## Ahorro de tokens

- No imprimir archivos completos ni logs largos; resumir y citar `ruta:línea`.
- Buscar con `rg` antes de leer; leer solo el rango necesario; no releer archivos sin cambios.
- No leer lockfiles, `node_modules`, artefactos de build, tipos generados ni binarios salvo necesidad justificada.
- Tareas grandes: plan corto primero y preguntas agrupadas.
- Revisiones con diff acotado, no con todo el repo.
- Si la sesión se alarga, proponer `/handoff` y continuar en sesión nueva con resumen.
- Si el entorno ofrece subagente de revisión, usarlo para revisar cambios.

## Comandos (Fase 0)

| Acción | Comando |
|---|---|
| Levantar stack | `docker compose up -d --build` |
| Logs | `docker compose logs -f api` |
| Lint backend | `docker compose run --rm api bundle exec rubocop` |
| Seguridad | `docker compose run --rm api bundle exec brakeman -q` |
| Lint web | `docker compose run --rm web npm run lint` |
| Build web | `docker compose run --rm web npm run build` |
| Tests backend | pendiente (commit de testing) |
| Tests web | pendiente (commit de testing) |
| Móvil (host) | `cd mobile && npx expo start` (Fase 1) |

## Protocolo de actualización

1. Confirmar autorización y anotar motivo y riesgo.
2. Cambiar la versión exacta en el manifiesto o Dockerfile.
3. Ejecutar checks: tests + lint + auditoría; usar opción paralela si existe.
4. Actualizar `docs/VERSIONS.md` y añadir entrada en `docs/UPGRADES.md` (fecha, de→a, motivo, checks, resultado).
5. Si falla: revertir y registrar ❌ con error resumido y rollback. No borrar el intento.
