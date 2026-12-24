---
issue: "#N"
spec: spec.md
estado: borrador   # borrador | aprobado | obsoleto
version: 1
contrato: v0.1
---

# Diseño: <título>

## 1. Enfoque

<!-- Cómo se resuelve, en pocas líneas. -->

## 2. Interfaz

<!-- Boceto o wireframe (imagen en esta carpeta o link a Figma), pensado primero para celular.
     Describir pantallas, estados (vacío, cargando, error) y navegación. "No aplica" si no hay UI. -->

## 3. Modelo de datos

<!-- Estructura de los archivos JSON o del almacenamiento que se agregan o cambian, con un ejemplo.
     "No aplica" si no hay datos. -->

```json
{
}
```

## 4. Componentes y archivos

| Archivo / componente | Acción | Responsabilidad |
|---|---|---|
| `index.html` | modificar | ... |

## 5. Decisiones

| Decisión | Motivo | Alternativas descartadas |
|---|---|---|

## 6. Riesgos

<!-- Qué puede salir mal y cómo se mitiga. -->

## 7. Trazabilidad

| Requisito | Cubierto por |
|---|---|
| RF-01 | ... |
| RNF-01 | ... |

---

## Validación (contrato de Diseño)

- [ ] Todos los `RF` y `RNF` de la spec están en la trazabilidad
- [ ] Si hay UI: boceto pensado primero para celular
- [ ] Si hay datos: estructura y ejemplo del JSON
- [ ] Cada decisión tiene motivo y alternativas descartadas
- [ ] No contradice la spec
