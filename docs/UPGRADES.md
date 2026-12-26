# Registro de actualizaciones y estabilidad — FirstMobileApp

Catastro cronológico de cada cambio de versión del proyecto: Ruby, Rails, gems, Node, paquetes npm, imágenes Docker, SDK móvil y sistema base de las imágenes. Sirve para saber qué ha sido estable, qué se actualizó y si algo falló.

## Leyenda de resultados

| Símbolo | Significado |
|---|---|
| ✅ | Estable: checks verdes, sin incidentes |
| ⚠️ | Estable con incidentes: requirió ajustes; queda documentado |
| ❌ | Falló o se revirtió: no quedó en el proyecto |
| 🟡 | En observación: aplicado pero falta validar en dispositivo real o entorno desplegado |

## Historial

| Fecha | Componente | Cambio | Motivo | Checks / validación | Resultado | Notas / rollback |
|---|---|---|---|---|---|---|
| 2026-12-25 | Stack completo | — → baseline v0.1.0 | Inicio del proyecto | Investigación de versiones y compatibilidad (sin instalación) | ✅ Baseline aprobado | Ruby 4.0.10 + Rails 8.1.4.1; Ruby 4.1.0 descartado para base; Expo SDK 58 (no 59, aún en `next`). Sin código ni lockfiles todavía. |
| 2026-12-26 | TypeScript (web) | 7.1.2 → 6.0.3 | TS 7 ya no expone la API JS que necesita typescript-eslint 8.77; ESLint 10 falla al parsear `.ts`/`.tsx` | `npm run lint`, `npm run format:check`, `npm run build` en contenedor Node 26.15.1 | ✅ Estable | Aprobado por el usuario; se actualiza `VERSIONS.md` y `STACK.md`. Rollback: volver a 7.1.2 y quitar ESLint o usar oxlint. |

## Plantilla para nuevas entradas

Copiar al final de la tabla y, si hubo incidentes, añadir detalle debajo.

```markdown
| YYYY-MM-DD | <componente> | <versión anterior> → <versión nueva> | <motivo> | <comandos ejecutados y resultado> | ✅/⚠️/❌/🟡 | <notas, issue, rollback> |
```

Detalle ampliado (obligatorio si el resultado no es ✅):

```markdown
### YYYY-MM-DD — <componente> <anterior> → <nueva>

- **Motivo:**
- **Riesgo previsto:**
- **Checks ejecutados:** `<comando>` → resultado
- **Resultado:** ✅ / ⚠️ / ❌ / 🟡
- **Problemas encontrados:** error resumido y archivo/línea
- **Rollback:** comando o versión a la que se volvió
- **Docs actualizados:** `VERSIONS.md` [sí/no] · `STACK.md` [sí/no]
```

## Reglas

- Toda actualización se anota; nunca se borra un intento fallido.
- Un cambio solo pasa a ✅ cuando los checks terminan verdes; hasta entonces queda 🟡.
- Si un cambio falla, se revierte en el momento y se registra ❌ con el error y el rollback.
- Los cambios de versión se reflejan también en `VERSIONS.md`; si cambia una decisión de arquitectura, se anota en `STACK.md`.
- No se actualizan dependencias de forma automática sin revisión humana (Dependabot/Renovate solo como aviso).
