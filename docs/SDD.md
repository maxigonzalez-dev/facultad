# Desarrollo guiado por especificaciones (SDD)

> **Estado de los contratos:** v0.1, borrador base. Se van a validar con el uso y se ajustarán o
> mantendrán según los resultados (ver [Validación de los contratos](#7-validación-de-los-contratos)).

## 1. Qué es y por qué

En SDD (*Spec Driven Development*) la **especificación es la fuente de verdad**: primero se escribe qué
hay que construir y cómo se va a verificar, y recién después se escribe el código. El código, las
pruebas y la documentación se derivan de la spec y se pueden rastrear hasta ella.

En este proyecto cada etapa del [flujo kanban](WORKFLOW.md) tiene un **contrato**: qué recibe,
qué artefacto entrega, con qué formato y cómo se valida antes de pasar a la etapa siguiente.

## 2. Principios

1. **Spec primero.** No se escribe código sin una spec aprobada en el repo.
2. **Los artefactos viven en el repo**, versionados junto al código, en `specs/`.
3. **Trazabilidad.** Cada requisito y criterio de aceptación tiene un identificador. Las tareas, el código
   y las pruebas lo referencian.
4. **Criterios verificables.** Todo criterio de aceptación se escribe con el formato *Dado / Cuando / Entonces*
   y tiene que poder probarse.
5. **Si cambia el qué, cambia la spec.** Si en Diseño, Desarrollo o Testing aparece algo que cambia el
   comportamiento, primero se actualiza la spec y después el código.
6. **Un contrato no cumplido no avanza.** La tarjeta solo pasa de columna cuando el artefacto cumple su
   checklist de validación.

## 3. Estructura en el repo

```
specs/
├── README.md
├── _templates/
│   ├── spec.md          # Análisis
│   ├── scope-design.md        # Diseño
│   ├── task.md        # Desarrollo
│   ├── verification.md       # Testing
│   └── release.md       # Deploy
└── 012-subject-list/     # NNN = número de issue, con ceros a la izquierda
    ├── spec.md
    ├── scope-design.md
    ├── task.md
    └── verification.md
```

- La carpeta se llama `NNN-description`, con el mismo número y descripción que la issue y la rama
  (`feat/12-subject-list` → `specs/012-subject-list/`).
- Las notas de cada release van en `releases/vX.Y.Z.md`, creadas a partir de `specs/_templates/release.md`.
- Cada artefacto empieza con un encabezado YAML (*front matter*) con `issue`, `estado` y `version`.

### Estados de un artefacto

| Estado | Significado |
|---|---|
| `draft` | En elaboración. La tarjeta está en la columna de trabajo de esa etapa |
| `approved` | Cumple el checklist de validación. La tarjeta puede pasar a la columna de acumulación |
| `obsolete` | Reemplazado por otro artefacto (se indica cuál) |

## 4. Contratos por etapa

Cada contrato define **entradas**, **artefacto de salida**, **formato obligatorio** y **validación**
(la condición para que la tarjeta avance).

### 4.0 Backlog: la issue

| | |
|---|---|
| **Entrada** | Una necesidad, idea o bug |
| **Artefacto** | Issue de GitHub creada con un template (feature, bug o tarea) |
| **Formato** | Campos obligatorios del template: problema/necesidad y propuesta (feature), pasos y resultado esperado (bug), descripción (tarea) |
| **Validación** | Template completo, sin duplicar otra issue, prioridad asignada en la revisión semanal |

### 4.1 Análisis: `spec.md`

Define **qué** se construye y **cómo se sabe que está bien**. No habla de implementación.

| | |
|---|---|
| **Entrada** | Issue priorizada (contrato 4.0) |
| **Artefacto** | `specs/NNN-description/spec.md` a partir de [`_templates/spec.md`](../specs/_templates/spec.md) |
| **Formato** | Resumen, problema, usuarios, historias de usuario (`US-NN`), requisitos funcionales (`FR-NN`), requisitos no funcionales (`NFR-NN`), criterios de aceptación (`AC-NN`, *Dado/Cuando/Entonces*), fuera de alcance, dependencias, preguntas abiertas |
| **Validación** | Ver checklist abajo |

Checklist de validación:

- [ ] Cada `FR` tiene al menos un `AC` que lo verifica.
- [ ] Todos los `AC` usan *Dado / Cuando / Entonces* y son verificables.
- [ ] No menciona tecnologías, archivos ni código (eso va en Diseño).
- [ ] Fuera de alcance explícito.
- [ ] Sin preguntas abiertas sin respuesta.
- [ ] Tamaño estimado S o M (si es L, se divide en varias issues/specs).
- [ ] `status: approved` en el encabezado.

### 4.2 Diseño: `scope-design.md`

Define **cómo** se va a construir, respetando la spec.

| | |
|---|---|
| **Entrada** | `spec.md` aprobada |
| **Artefacto** | `specs/NNN-description/scope-design.md` a partir de [`_templates/scope-design.md`](../specs/_templates/scope-design.md) |
| **Formato** | Enfoque, interfaz (boceto o wireframe), modelo de datos (estructura JSON), componentes y archivos afectados, decisiones con alternativas descartadas, riesgos, matriz de trazabilidad `FR` → componente |
| **Validación** | Ver checklist abajo |

Checklist de validación:

- [ ] Todos los `FR` y `NFR` de la spec están cubiertos en la matriz de trazabilidad.
- [ ] Si hay UI: boceto pensado primero para celular.
- [ ] Si hay datos: estructura y ejemplo del JSON.
- [ ] Cada decisión importante tiene su motivo y alternativas descartadas.
- [ ] No contradice la spec (si hace falta cambiarla, se vuelve a Análisis).
- [ ] `status: approved` en el encabezado.

Si la issue tiene el label `no-design`, este artefacto no se crea y la tarjeta pasa directo a Desarrollo.

### 4.3 Desarrollo: `task.md` y código

Divide el diseño en tareas chicas y las implementa.

| | |
|---|---|
| **Entrada** | `scope-design.md` aprobado (o label `no-design` con `spec.md` aprobada) |
| **Artefacto** | `specs/NNN-description/task.md` a partir de [`_templates/task.md`](../specs/_templates/task.md), el código y el PR |
| **Formato** | Lista de tareas `T-NN` en orden, cada una con los `FR`/`AC` que cubre y los archivos que toca. Commits con Conventional Commits que mencionan la tarea (`feat(subjects): agregar tabla de materias (T-02)`) |
| **Validación** | Ver checklist abajo |

Checklist de validación:

- [ ] `task.md` escrito **antes** de empezar el código.
- [ ] Todas las tareas marcadas como hechas.
- [ ] Cada `AC` de la spec está cubierto por al menos una tarea.
- [ ] El código no agrega comportamiento que no esté en la spec.
- [ ] PR hacia `develop` con el template completo, `Closes #N` y link a la carpeta de la spec.
- [ ] Checks en verde.

### 4.4 Testing: `verification.md`

Verifica que lo construido cumple la spec.

| | |
|---|---|
| **Entrada** | PR listo para revisión con el contrato 4.3 cumplido |
| **Artefacto** | `specs/NNN-description/verification.md` a partir de [`_templates/verification.md`](../specs/_templates/verification.md) |
| **Formato** | Entorno de prueba, un caso por cada `AC` con pasos, resultado esperado, resultado obtenido y estado (✅ / ❌), pruebas en celular y navegadores, defectos encontrados, veredicto |
| **Validación** | Ver checklist abajo |

Checklist de validación:

- [ ] Hay un caso de prueba por cada `AC` de la spec.
- [ ] Todos los casos en ✅.
- [ ] Probado en celular y en al menos dos navegadores.
- [ ] Defectos encontrados resueltos o pasados a issues nuevas (si no bloquean).
- [ ] Veredicto **Aprobado**.

Con el veredicto aprobado se hace squash merge del PR a `develop`.

### 4.5 Deploy: `releases/vX.Y.Z.md`

Publica un conjunto de cambios en producción.

| | |
|---|---|
| **Entrada** | Uno o más cambios en `develop` con su `verification.md` aprobado |
| **Artefacto** | `releases/vX.Y.Z.md` a partir de [`_templates/release.md`](../specs/_templates/release.md), PR de release `develop` → `master` y GitHub Release |
| **Formato** | Versión, fecha, lista de specs e issues incluidas, cambios por tipo (nuevas, correcciones, otros), verificación en producción, notas para el rollback |
| **Validación** | Ver checklist abajo |

Checklist de validación:

- [ ] Todas las specs incluidas tienen `verification.md` aprobado.
- [ ] Versión calculada según [Semantic Versioning](BRANCHING.md#versionado).
- [ ] PR de release con `Closes #N` de cada issue incluida.
- [ ] Web verificada en producción después del deploy.
- [ ] Tag y GitHub Release creados.

## 5. Resumen

| Etapa | Recibe | Entrega | Pregunta que responde |
|---|---|---|---|
| Backlog | Necesidad | Issue | ¿Qué se necesita? |
| Análisis | Issue | `spec.md` | ¿Qué hay que construir y cómo se sabe que está bien? |
| Diseño | `spec.md` | `scope-design.md` | ¿Cómo se va a construir? |
| Desarrollo | `scope-design.md` | `task.md` + código + PR | ¿Está construido? |
| Testing | PR | `verification.md` | ¿Cumple la spec? |
| Deploy | Cambios en `develop` | `releases/vX.Y.Z.md` + release | ¿Está en producción? |

## 6. Specs livianas

Para no burocratizar cambios chicos:

| Tipo de issue | Artefactos obligatorios |
|---|---|
| Feature | `spec.md`, `scope-design.md` (o `no-design`), `task.md`, `verification.md` |
| Bug | `spec.md` reducida (problema, comportamiento esperado como `AC`, fuera de alcance) y `verification.md` |
| Tarea técnica, docs o configuración | Ninguno: la issue con criterios de aceptación alcanza. Label `no-design` |
| Hotfix | `spec.md` reducida y `verification.md`, se pueden completar después del deploy en el mismo día |

## 7. Validación de los contratos

Estos contratos son una **base inicial**. Para decidir si se mantienen o se cambian:

1. Se usan sin cambios en las primeras **3 features** completas.
2. En cada etapa se anotan las fricciones en un comentario de la issue con el prefijo `SDD:`
   (por ejemplo: "SDD: la sección de usuarios no aportó nada en esta spec").
3. En la retrospectiva mensual se revisan esas notas y se decide, sección por sección, si se mantiene,
   se cambia o se elimina.
4. Los cambios a los contratos se hacen con un PR `docs(sdd): ...` que actualiza este documento, las
   plantillas y la versión de los contratos (v0.1 → v0.2...).

Preguntas a responder en la validación:

- ¿Alguna sección de las plantillas se deja siempre vacía o con "N/A"?
- ¿Los identificadores (`FR`, `AC`, `T`) ayudan a rastrear o solo agregan trabajo?
- ¿Los artefactos se mantienen actualizados cuando cambia el código?
- ¿El tiempo de Análisis y Diseño es proporcional al tamaño del cambio?
