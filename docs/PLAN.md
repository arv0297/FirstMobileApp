# Plan del proyecto — FirstMobileApp

- **Estado:** Fase 0 completada (esqueleto mínimo, sin autenticación ni pruebas); baseline v0.1.0 aprobado el 2026-12-25.
- **Alcance actual:** instalación manual solo en dispositivos propios y del desarrollador colaborador. Sin Play Store, App Store, TestFlight ni cuentas de desarrollador por ahora.
- **Normativas:** diferidas al checklist de pre-lanzamiento; no son tarea de las fases actuales.

## Fases

### Fase 0 — Esqueleto del monorepo (completada)

- `git init`, `.gitignore`, `.env.example`, `compose.yaml`.
- `backend/`: Rails 8.1.4.1 API-only + GraphQL (`ping`); sin autenticación ni pruebas en esta fase; Dockerfile multi-stage con `ARG RUBY_VERSION=4.0.10`, target `development` y `production`.
- Servicios: `db` (`postgres:18-alpine`), `redis` (`redis:8-alpine`), `api`, `worker` (misma imagen, comando Sidekiq), `web`.
- `web/`: Vite + React + TypeScript 6.0.3 + Apollo Client configurado (sin consultas ni pantallas); ESLint y Prettier; Dockerfile dev/prod.
- `mobile/`: se deja para Fase 1.
- `.ruby-version`, `.node-version`, healthchecks y `depends_on` con `condition: service_healthy`.
- Logs de Rails/Docker activos; sin `Makefile` en el esqueleto.
- Repositorio GitHub con Git Flow (`main`/`develop`); CI en GitHub Actions diferido a commit aparte.
- **Diferido a commits aparte:** pruebas backend (`rspec-rails`) y web (`vitest`, Testing Library), autenticación (`devise`, `devise-jwt`, login/JWT) y CI.
- Actualizar `VERSIONS.md` con digests y lockfiles reales.
- **Criterio de salida:** `docker compose up` deja `api`, `db`, `redis`, `worker` y `web` sanos; el endpoint GraphQL responde; lint backend y web pasan. ✅ Verificado el 2026-12-26.

### Fase 1 — Móvil Android en desarrollo

- Antes de conectar móvil: implementar autenticación (Devise JWT) y pruebas en commits aparte.
- App Expo SDK 58 con auth, una query y una mutation GraphQL reales.
- Desarrollo con Expo Go y, cuando haga falta un módulo nativo, development build.
- Conectar al backend local: emulador Android con `http://10.0.2.2:3000/graphql`, dispositivo físico con `adb reverse tcp:3000 tcp:3000` o IP de LAN.
- **Criterio de salida:** flujo completo probado en teléfono Android real.

### Fase 2 — Instalación Android sin tiendas

- Perfil `preview` de EAS con `distribution: internal` y `buildType: apk`.
- Instalación por ADB (`adb install -r`) en teléfono propio y del colaborador; alternativa de APK directo.
- `autoIncrement` activo y respaldo de la keystore.
- **Criterio de salida:** APK instalable y actualizable sobre la versión anterior sin desinstalar.

### Fase 3 — iOS (cuando exista Mac o presupuesto para Apple Developer Program)

- Build de desarrollo en dispositivo propio; después Ad Hoc o TestFlight según cuántas personas lo instalen.
- **Criterio de salida:** app instalada y funcionando en iPhone propio.

## Decisiones cerradas

- Ruby 4.0.10 (no 4.1.0 todavía) y Rails 8.1.4.1.
- PostgreSQL 18 y Redis 8.
- Expo SDK 58, un solo código para Android primero e iOS después.
- Móvil fuera de Docker; backend y web en contenedores separados.
- Repositorio GitHub (`arv0297/FirstMobileApp`) con Git Flow (`main`/`develop`).
- Sin tiendas ni normativas en el alcance actual.

## Diferido — Checklist antes de lanzar o distribuir

Revisar el estado vigente en ese momento; lo investigado en dic-2026 puede cambiar.

- [ ] Revisar normativas vigentes de Android (verificación de desarrollador, requisitos de firma y registro de paquetes) y decidir tipo de cuenta si aplica.
- [ ] Revisar normativas vigentes de Apple (firma, distribución fuera del App Store, requisitos de revisión si aplica).
- [ ] Definir estrategia de distribución y respaldo de credenciales (keystore Android, certificados/perfiles iOS).
- [ ] Revisar privacidad, licencias, términos y requisitos legales aplicables.
- [ ] Reevaluar si se usará tienda o solo distribución directa.
