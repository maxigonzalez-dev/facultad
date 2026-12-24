---
issue: "#N"
spec: spec.md
design: scope-design.md   # o "no-design"
status: draft    # draft | approved | obsolete
version: 1
contract: v0.1
---

# Tareas: <título>

Cada tarea tiene que poder terminarse en menos de 2 horas. Se marcan a medida que se completan.
Los commits mencionan la tarea: `feat(subjects): agregar tabla de materias (T-02)`.

| ID | Tarea | Cubre | Archivos | Hecha |
|---|---|---|---|---|
| T-01 | ... | FR-01, AC-01 | `...` | [ ] |

## Cobertura de criterios de aceptación

| AC | Tareas |
|---|---|
| AC-01 | T-01 |

## Notas de implementación

<!-- Desvíos respecto del diseño y su motivo. Si cambia el comportamiento, actualizar primero la spec. -->

---

## Validación (contrato de Desarrollo)

- [ ] Este archivo se escribió antes de empezar el código
- [ ] Todas las tareas están hechas
- [ ] Cada `AC` está cubierto por al menos una tarea
- [ ] El código no agrega comportamiento fuera de la spec
- [ ] PR hacia `develop` con template completo, `Closes #N` y link a esta carpeta
- [ ] Checks en verde
