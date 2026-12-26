# Stack y decisiones — FirstMobileApp

- **Baseline:** v0.1.0 · 2026-12-25
- **Estado:** plan de inicio aprobado; Fase 0 completada (esqueleto mínimo sin auth ni pruebas).
- Este documento explica **por qué** se eligió cada herramienta y queda como referencia estable del arranque.
- Las versiones vigentes viven en `VERSIONS.md`; los cambios y fallos, en `UPGRADES.md`.

## Principios

1. **Última versión con madurez suficiente:** se usa lo más nuevo que ya tenga imagen oficial, parches y ecosistema probado. Estrenar una versión el día de su lanzamiento no cumple "a prueba de fallas".
2. **Estabilidad antes que velocidad:** versiones fijadas, lockfiles versionados y cambios registrados.
3. **Un servicio por contenedor:** `api`, `worker`, `web`, `db` y `redis` corren en contenedores separados; `api` y `worker` comparten una sola imagen.
4. **Móvil fuera de Docker:** el teléfono debe alcanzar el bundler de Expo por LAN o túnel; contenerizar Metro añade fricción sin beneficio.
5. **Contrato único GraphQL:** web y móvil consumen el mismo endpoint y comparten tipos generados.

## Stack inicial (baseline v0.1.0)

| Capa | Herramienta | Versión baseline | Por qué se eligió |
|---|---|---|---|
| Lenguaje backend | Ruby | 4.0.10 | Serie más nueva con imagen oficial `ruby:4.0.10-slim` y 10 parches. Ruby 4.1.0 salió el mismo día del baseline, sin imagen oficial en Docker Hub y con cambios incompatibles; se adopta cuando madure. |
| Framework backend | Rails (API-only) | 8.1.4.1 | Última estable (parche de seguridad del 4-nov-2026), soporte de seguridad hasta 10-oct-2027, requiere Ruby ≥ 3.2.0. Rails 8.2 aún no está publicada. API-only porque el frontend es React y React Native. |
| API | graphql-ruby + graphql-batch | 2.6.17 / 0.6.1 | Un solo endpoint tipado para web y móvil; batching para evitar N+1. Soporte declarado Ruby ≥ 2.7 y soporte de interrupciones de fibers de Ruby 4.1 ya integrado. |
| Autenticación | Devise + devise-jwt | 5.0.4 / 0.13.0 | Autenticación madura con JWT para clientes web y móviles. Devise 5 exige Railties ≥ 7.0. |
| Base de datos | PostgreSQL | 18.x (`postgres:18-alpine`) | Integridad y transacciones ACID; PostgreSQL 19.0 salió el 19-nov-2026 y todavía es muy nueva. |
| Cola y caché | Redis + Sidekiq | 8.x (`redis:8-alpine`) / sidekiq 8.1.8 | Colas con reintentos y dead set, caché y ActionCable. Sidekiq exige Ruby ≥ 3.2. |
| Servidor web | Puma | 8.2.1 | Servidor por defecto de Rails. |
| Drivers y soporte | pg, bootsnap, nokogiri, rack-cors | 1.7.1 / 1.27.1 / 1.19.8 / 3.0.0 | Driver PostgreSQL, arranque más rápido, parseo HTML/XML y CORS controlado. |
| Pruebas y calidad backend | rspec-rails, RuboCop (+ rubocop-rails), Brakeman, bundler-audit | 8.1.2 / 1.93.0 / 2.38.0 / 8.1.1 / 0.9.3 | Pruebas, estilo, análisis de seguridad y auditoría de gemas. |
| Contenedores | Docker Engine + Docker Compose | 29.9.3 / v5.7.0 (host) | Reproducibilidad sin Ruby ni Node en el host; healthchecks, volúmenes y redes aisladas. |
| Repositorio y CI | GitHub + GitHub Actions | repo privado / Actions | Git Flow (`main`/`develop`), PRs y checks; buena integración con Expo/EAS y runners con Docker. CI se añade en commit aparte. |
| Runtime web/móvil | Node.js LTS | 26.15.1 | Active LTS compatible con Vite 8 y Expo SDK 58. |
| Web | React + Vite + TypeScript + Apollo Client | 19.3.1 / 8.4.6 / 6.0.3 / 4.3.12 | Mismo lenguaje y cliente GraphQL que el móvil; Vite para desarrollo rápido; Apollo Client 4.3.12 soporta React 19 y graphql 16/17. TypeScript 6.0.3 por compatibilidad con typescript-eslint 8.77. |
| Tipos GraphQL | graphql + graphql-codegen | 17.1.0 / 8.0.0 | Cliente GraphQL y generación de tipos TypeScript compartidos entre web y móvil. |
| Pruebas y calidad web | Vitest, Testing Library, ESLint, Prettier | 5.1.2 / 16.3.3 / 10.17.0 / 3.10.3 | Pruebas unitarias de componentes y estilo consistente. |
| Móvil | Expo SDK 58 (React Native 0.88, React 19.3) | expo 58.1.5 | Un solo código TypeScript; Android primero e iOS después; instalación manual con Expo Go, development builds y APK `preview`. SDK 59 (59.0.7) sigue en dist-tag `next`, no en `latest`; se adopta cuando sea estable. |

## Notas de las decisiones críticas

- **Ruby 4.0.10 y no 4.1.0:** 4.1.0 se publicó el 25-dic-2026; no existe `ruby:4.1.0` ni `ruby:4.1.0-slim` en Docker Hub (solo preview/rc). Además 4.1 congela todos los `Regexp`, congela el string de `Symbol#to_s`, convierte `prism` y `tsort` en bundled gems (hay que declararlas en el Gemfile) y elimina `ObjectSpace._id2ref`.
- **Rails 8.1.4.1 y no 8.2:** 8.2 no está publicada; en `main` es `8.2.0.alpha` y exigirá Ruby ≥ 3.3.5. Rails 8.1.4.1 pide Ruby ≥ 3.2.0 sin tope superior.
- **Expo SDK 58 y no 59:** `expo@latest` en npm es 58.1.5 (22-dic-2026); 59.0.7 está en `next`. SDK 58 usa React Native 0.88 y es el que corresponde a Expo Go estable.
- **PostgreSQL 18 y no 19:** 19.0 salió el 19-nov-2026; 18.x ofrece el mismo modelo relacional con más rodaje.
- **`api` y `worker` comparten imagen:** mismo Dockerfile multi-stage (`development`/`production`), distinto comando (`rails server` vs `bundle exec sidekiq`).
- **Web:** versiones npm consultadas el 2026-12-25; se fijan con `package-lock.json` en Fase 0. TypeScript 7.1.2 se descartó el 2026-12-26 porque su paquete ya no expone la API JS que necesita typescript-eslint 8.77; se usa TypeScript 6.0.3, compatible con ESLint 10, y queda registrado en `UPGRADES.md`.
- **Pruebas y auth diferidas:** el esqueleto de Fase 0 no incluye RSpec, Vitest/Testing Library ni Devise/JWT; se añaden en commits aparte para revisar su configuración con calma.

## Fuera de alcance por ahora

- Publicación en Play Store o App Store, TestFlight, verificación de desarrollador y normativas: diferido en `PLAN.md`.
- Kubernetes, microservicios y contenedores efímeros por tarea: sobredimensionado para este proyecto.
- Comparativa de otros frameworks móviles (Capacitor, Flutter, React Native CLI): la decisión es Expo y no se replantea sin pedido explícito.

## Fuentes de la investigación inicial (2026-12-25)

- Ruby 4.1.0: https://www.ruby-lang.org/en/news/2026/12/25/ruby-4-1-0-released/
- Rails 8.1.4.1: https://rubyonrails.org/2026/11/4/Rails-8.0.5.2-and-8.1.4.1-have-been-released
- Mantenimiento de Rails: https://rubyonrails.org/maintenance
- Docker Hub: https://hub.docker.com/_/ruby · https://hub.docker.com/_/postgres · https://hub.docker.com/_/redis · https://hub.docker.com/_/node
- RubyGems: https://rubygems.org/gems/rails · https://rubygems.org/gems/graphql · https://rubygems.org/gems/devise
- Expo: https://docs.expo.dev/build/internal-distribution/ · https://expo.dev/changelog/sdk-58
- Node.js releases: https://nodejs.org/en/about/previous-releases
