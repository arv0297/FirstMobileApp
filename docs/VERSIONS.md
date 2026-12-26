# Versiones vigentes — FirstMobileApp

- **Última verificación:** 2026-12-26 (Fase 0, esqueleto mínimo).
- Fuente de verdad de las versiones actuales. Al cambiar una versión: actualizar este archivo y registrar la entrada en `UPGRADES.md`.
- Digests fijados en Dockerfiles/Compose y lockfiles versionados: `backend/Gemfile.lock` y `web/package-lock.json`.

## Backend y servicios

| Componente | Versión vigente | Imagen / fuente | Estado |
|---|---|---|---|
| Ruby | 4.0.10 | `ruby:4.0.10-slim@sha256:a8dbaa17068941812c9eeee3cfccf8ee4e46ca862eb70edf12659bc261b49f57` | fijado en Dockerfile |
| Rails | 8.1.4.1 | RubyGems | baseline |
| graphql | 2.6.17 | RubyGems | baseline |
| graphql-batch | 0.6.1 | RubyGems | baseline |
| devise | 5.0.4 | RubyGems | diferido (auth, commit aparte) |
| devise-jwt | 0.13.0 | RubyGems | diferido (auth, commit aparte) |
| pg | 1.7.1 | RubyGems | baseline |
| puma | 8.2.1 | RubyGems | baseline |
| bootsnap | 1.27.1 | RubyGems | baseline (require: false) |
| nokogiri | 1.19.8 | RubyGems | baseline |
| rack-cors | 3.0.0 | RubyGems | baseline |
| sidekiq | 8.1.8 | RubyGems | baseline |
| rspec-rails | 8.1.2 | RubyGems | diferido (testing, commit aparte) |
| rubocop | 1.93.0 | RubyGems | baseline (grupo development/test) |
| rubocop-rails | 2.38.0 | RubyGems | baseline (grupo development/test) |
| brakeman | 8.1.1 | RubyGems | baseline (grupo development) |
| bundler-audit | 0.9.3 | RubyGems | baseline (grupo development) |
| PostgreSQL | 18.x | `postgres:18-alpine@sha256:8b91ad9fee480dd9c050dd82285299bd6922db2a7cf19afb00fdb936ec561ce5` | fijado en Compose |
| Redis | 8.x | `redis:8-alpine@sha256:7c001f908c1ff6b7cb87fabf75dce17abea4de0f4a4a1e26d94a43a7c2a4ddb2` | fijado en Compose |
| Docker Engine | 29.9.3 | host detectado | entorno local, no se fija en repo |
| Docker Compose | v5.7.0 | host detectado | entorno local, no se fija en repo |

## Web (`web/`)

Versiones npm consultadas el 2026-12-25; fijadas con `package-lock.json` en Fase 0.

| Componente | Versión vigente | Estado |
|---|---|---|
| Node.js | 26.15.1 (LTS) | fijado; `.node-version` y `node:26.15.1-alpine@sha256:5f34ae846dc28d3666d2929d94301a3cf79ca946c36f467525ee869dfb171e33` |
| react / react-dom | 19.3.1 | baseline |
| vite | 8.4.6 | baseline |
| @vitejs/plugin-react | 6.4.0 | baseline |
| typescript | 6.0.3 | aprobado 2026-12-26; TS 7.1.2 incompatible con typescript-eslint 8.77 |
| @apollo/client | 4.3.12 | baseline |
| graphql | 17.1.0 | baseline |
| @graphql-codegen/cli | 8.0.0 | diferido (no instalado en esqueleto) |
| @graphql-typed-document-node/core | 3.3.0 | diferido (no instalado en esqueleto) |
| eslint | 10.17.0 | baseline |
| prettier | 3.10.3 | baseline |
| vitest | 5.1.2 | diferido (testing, commit aparte) |
| @testing-library/react | 16.3.3 | diferido (testing, commit aparte) |
| nginx (etapa production web) | 1.30-alpine | `nginx:1.30-alpine@sha256:83cc137be6094da4a311e2882a048eb15d463ff06250f4c05dd611d27468bdce` |

## Móvil (`mobile/`)

| Componente | Versión vigente | Estado |
|---|---|---|
| Expo SDK | 58 (`expo` 58.1.5, dist-tag `latest`) | baseline; fuera de Docker |
| React Native | 0.88 (fijado por `npx expo install`) | baseline |
| React | 19.3 (fijado por SDK 58) | baseline |
| Expo Go | versión de Play Store correspondiente a SDK 58 | para desarrollo |
| Apollo Client / graphql | 4.3.12 / 17.1.0 | compartido con web |
| @graphql-codegen/cli | 8.0.0 | compartido con web |
| EAS CLI | última estable al configurar Fase 2 | pendiente |

## Reglas de fijado

- **Ruby:** `.ruby-version` = `4.0.10`, `Gemfile` con `ruby "4.0.10"`, Dockerfile con `ARG RUBY_VERSION=4.0.10`.
- **Node:** `.node-version` = `26.15.1`, Dockerfile con `ARG NODE_VERSION=26.15.1`.
- **Gems:** versión exacta en `Gemfile` + `Gemfile.lock` versionado.
- **npm:** `package-lock.json` versionado y `npm ci` en CI; no actualizar con rangos abiertos.
- **Imágenes Docker:** tag exacto + digest `@sha256:...`; prohibido `latest`.
- **Móvil:** actualizar solo con `npx expo install` y registrar el cambio; no saltar de SDK sin probar un build real en Android.

## Disparadores de revisión (watchlist)

| Componente | Situación al 2026-12-25 | Cuándo evaluar actualización | Requisito |
|---|---|---|---|
| Ruby 4.1.x | 4.1.0 (25-dic-2026); sin imagen oficial `ruby:4.1.x` en Docker Hub | cuando exista imagen oficial y salga 4.1.1+ | Revisar `Regexp` congelados, `Symbol#to_s` congelado, `prism`/`tsort` en Gemfile; correr suite completa |
| Rails 8.2 | No publicada (`8.2.0.alpha` en main) | al publicarse release estable | Requiere Ruby ≥ 3.3.5; seguir guía de upgrade |
| Expo SDK 59 | 59.0.7 en dist-tag `next`; `latest` sigue en 58.1.5 | cuando `expo@latest` sea 59.x y Expo Go lo soporte | `npx expo install expo@... --fix`; probar APK en dispositivo real |
| PostgreSQL 19 | 19.0 (19-nov-2026) | tras varios minors o si se necesita una feature concreta | Probar migraciones y `pg_dump`/restore |
| Parches de seguridad | — | aviso de Brakeman/bundler-audit/npm audit o revisión mensual | Actualizar patch, correr checks y registrar en `UPGRADES.md` |

## Procedimiento de actualización

1. Anotar en `UPGRADES.md` el motivo y riesgo antes de tocar el manifiesto.
2. Cambiar la versión exacta en el archivo correspondiente.
3. Ejecutar checks (tests, lint, auditoría); usar ejecución paralela cuando exista.
4. Actualizar la tabla de este archivo y completar la entrada en `UPGRADES.md`.
5. Si falla, revertir y dejar la entrada como ❌ con el error y el rollback.
