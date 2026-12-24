---
issue: "#N"
spec: spec.md
pr: "#N"
estado: borrador   # borrador | aprobado
version: 1
contrato: v0.1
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

| Caso | CA | Pasos | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|---|
| P-01 | CA-01 | 1. ... 2. ... | ... | ... | ✅ / ❌ |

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

- [ ] Hay un caso por cada `CA` de la spec
- [ ] Todos los casos en ✅
- [ ] Probado en celular y en al menos dos navegadores
- [ ] Defectos resueltos o pasados a issues nuevas
- [ ] Veredicto Aprobado
