---
issue: "#N"
spec: spec.md
pr: "#N"
status: draft   # draft | approved
version: 1
contract: v0.1
---

# Testing: <título>

## 1. Entorno

| Dato | Valor |
|---|---|
| Rama / commit | `...` |
| Fecha | AAAA-MM-DD |
| Probado por | @usuario |

## 2. Casos de prueba

Un caso por cada criterio de aceptación de la spec.

| Caso | AC | Pasos | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|---|
| V-01 | AC-01 | 1. ... 2. ... | ... | ... | ✅ / ❌ |

## 3. Dispositivos y navegadores

| Dispositivo | Navegador | Estado |
|---|---|---|
| Celular | ... | ✅ / ❌ |
| Computadora | ... | ✅ / ❌ |
| Computadora | ... | ✅ / ❌ |

## 4. Defectos encontrados

| Defecto | Severidad | Resolución |
|---|---|---|
| ... | bloqueante / menor | corregido en el PR / issue #N |

## 5. Veredicto

<!-- Aprobado | Rechazado (vuelve a Desarrollo o Análisis, con el motivo). -->

---

## Validación (contrato de Testing)

- [ ] Hay un caso por cada `AC` de la spec
- [ ] Todos los casos en ✅
- [ ] Probado en celular y en al menos dos navegadores
- [ ] Defectos resueltos o pasados a issues nuevas
- [ ] Veredicto Aprobado
