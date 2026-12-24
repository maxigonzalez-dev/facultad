---
version: vX.Y.Z
date: YYYY-MM-DD
status: draft   # draft | published
contract: v0.1
---

# Release vX.Y.Z

## 1. Incluye

| Spec | Issue | Tipo | Testing |
|---|---|---|---|
| `specs/NNN-.../` | #N | feat / fix | ✅ |

## 2. Cambios

### Nuevas funcionalidades

- ...

### Correcciones

- ...

### Otros

- ...

## 3. Verificación en producción

| Verificación | Estado |
|---|---|
| La web carga en https://maxigonzalez-dev.github.io/facultad/ | ✅ / ❌ |
| Prueba rápida de cada cambio incluido | ✅ / ❌ |

## 4. Rollback

<!-- Cómo volver atrás si algo falla: revertir el merge del PR de release en master. -->

---

## Validación (contrato de Deploy)

- [ ] Todas las specs incluidas tienen `verification.md` aprobado
- [ ] Versión calculada según Semantic Versioning
- [ ] PR de release con `Closes #N` de cada issue
- [ ] Web verificada en producción
- [ ] Tag y GitHub Release creados
