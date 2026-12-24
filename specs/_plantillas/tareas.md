---
issue: "#N"
spec: spec.md
diseno: diseno.md   # o "sin-diseño"
estado: borrador    # borrador | aprobado | obsoleto
version: 1
contrato: v0.1
---

# Tareas: <título>

Cada tarea tiene que poder terminarse en menos de 2 horas. Se marcan a medida que se completan.
Los commits mencionan la tarea: `feat(materias): agregar tabla de materias (T-02)`.

| ID | Tarea | Cubre | Archivos | Hecha |
|---|---|---|---|---|
| T-01 | ... | RF-01, CA-01 | `...` | [ ] |

## Cobertura de criterios de aceptación

| CA | Tareas |
|---|---|
| CA-01 | T-01 |

## Notas de implementación

<!-- Desvíos respecto del diseño y su motivo. Si cambia el comportamiento, actualizar primero la spec. -->

---

## Validación (contrato de Desarrollo)

- [ ] Este archivo se escribió antes de empezar el código
- [ ] Todas las tareas están hechas
- [ ] Cada `CA` está cubierto por al menos una tarea
- [ ] El código no agrega comportamiento fuera de la spec
- [ ] PR hacia `develop` con template completo, `Closes #N` y link a esta carpeta
- [ ] Checks en verde
