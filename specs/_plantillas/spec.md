---
issue: "#N"
titulo: ""
estado: borrador   # borrador | aprobado | obsoleto
version: 1
contrato: v0.1
---

# Spec: <título>

## 1. Resumen

<!-- Una o dos oraciones: qué se va a poder hacer cuando esto esté terminado. -->

## 2. Problema

<!-- Qué necesidad o dolor resuelve. Por qué ahora. -->

## 3. Usuarios

<!-- Quién lo usa y en qué situación (por ejemplo: "estudiante, desde el celular, antes de inscribirse"). -->

## 4. Historias de usuario

- **HU-01:** Como <usuario>, quiero <acción>, para <beneficio>.

## 5. Requisitos funcionales

| ID | Requisito | Historia |
|---|---|---|
| RF-01 | El sistema debe ... | HU-01 |

## 6. Requisitos no funcionales

| ID | Requisito |
|---|---|
| RNF-01 | Se tiene que poder usar en una pantalla de 360 px de ancho |

## 7. Criterios de aceptación

| ID | Requisito | Dado | Cuando | Entonces |
|---|---|---|---|---|
| CA-01 | RF-01 | ... | ... | ... |

## 8. Fuera de alcance

- ...

## 9. Dependencias

<!-- Otras issues o specs que tienen que estar terminadas antes. "Ninguna" si no hay. -->

## 10. Preguntas abiertas

<!-- Tienen que quedar todas respondidas antes de aprobar. -->

| Pregunta | Respuesta |
|---|---|

---

## Validación (contrato de Análisis)

- [ ] Cada `RF` tiene al menos un `CA` que lo verifica
- [ ] Todos los `CA` usan Dado / Cuando / Entonces y son verificables
- [ ] No menciona tecnologías, archivos ni código
- [ ] Fuera de alcance explícito
- [ ] Sin preguntas abiertas sin respuesta
- [ ] Tamaño estimado S o M
