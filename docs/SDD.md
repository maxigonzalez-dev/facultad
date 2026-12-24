# Desarrollo guiado por especificaciones (SDD)

> **Estado de los contratos:** v0.1, borrador base. Se van a validar con el uso y se ajustarán o
> mantendrán según los resultados (ver [Validación de los contratos](#7-validación-de-los-contratos)).

## 1. Qué es y por qué

En SDD (*Spec Driven Development*) la **especificación es la fuente de verdad**: primero se escribe qué
hay que construir y cómo se va a verificar, y recién después se escribe el código. El código, las
pruebas y la documentación se derivan de la spec y se pueden rastrear hasta ella.

En este proyecto cada etapa del [flujo kanban](FLUJO-DE-TRABAJO.md) tiene un **contrato**: qué recibe,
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
├── _plantillas/
│   ├── spec.md          # Análisis
│   ├── diseno.md        # Diseño
│   ├── tareas.md        # Desarrollo
│   ├── testing.md       # Testing
│   └── release.md       # Deploy
└── 012-listado-materias/     # NNN = número de issue, con ceros a la izquierda
    ├── spec.md
    ├── diseno.md
    ├── tareas.md
    └── testing.md
```

- La carpeta se llama `NNN-descripcion`, con el mismo número y descripción que la issue y la rama
  (`feat/12-listado-materias` → `specs/012-listado-materias/`).
- Las notas de cada release van en `releases/vX.Y.Z.md`, creadas a partir de `specs/_plantillas/release.md`.
- Cada artefacto empieza con un encabezado YAML (*front matter*) con `issue`, `estado` y `version`.

### Estados de un artefacto

| Estado | Significado |
|---|---|
| `borrador` | En elaboración. La tarjeta está en la columna de trabajo de esa etapa |
| `aprobado` | Cumple el checklist de validación. La tarjeta puede pasar a la columna de acumulación |
| `obsoleto` | Reemplazado por otro artefacto (se indica cuál) |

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
| **Artefacto** | `specs/NNN-descripcion/spec.md` a partir de [`_plantillas/spec.md`](../specs/_plantillas/spec.md) |
| **Formato** | Resumen, problema, usuarios, historias de usuario (`HU-NN`), requisitos funcionales (`RF-NN`), requisitos no funcionales (`RNF-NN`), criterios de aceptación (`CA-NN`, *Dado/Cuando/Entonces*), fuera de alcance, dependencias, preguntas abiertas |
| **Validación** | Ver checklist abajo |

Checklist de validación:

- [ ] Cada `RF` tiene al menos un `CA` que lo verifica.
- [ ] Todos los `CA` usan *Dado / Cuando / Entonces* y son verificables.
- [ ] No menciona tecnologías, archivos ni código (eso va en Diseño).
- [ ] Fuera de alcance explícito.
- [ ] Sin preguntas abiertas sin respuesta.
- [ ] Tamaño estimado S o M (si es L, se divide en varias issues/specs).
- [ ] `estado: aprobado` en el encabezado.

### 4.2 Diseño: `diseno.md`

Define **cómo** se va a construir, respetando la spec.

| | |
|---|---|
| **Entrada** | `spec.md` aprobada |
| **Artefacto** | `specs/NNN-descripcion/diseno.md` a partir de [`_plantillas/diseno.md`](../specs/_plantillas/diseno.md) |
| **Formato** | Enfoque, interfaz (boceto o wireframe), modelo de datos (estructura JSON), componentes y archivos afectados, decisiones con alternativas descartadas, riesgos, matriz de trazabilidad `RF` → componente |
| **Validación** | Ver checklist abajo |

Checklist de validación:

- [ ] Todos los `RF` y `RNF` de la spec están cubiertos en la matriz de trazabilidad.
- [ ] Si hay UI: boceto pensado primero para celular.
- [ ] Si hay datos: estructura y ejemplo del JSON.
- [ ] Cada decisión importante tiene su motivo y alternativas descartadas.
- [ ] No contradice la spec (si hace falta cambiarla, se vuelve a Análisis).
- [ ] `estado: aprobado` en el encabezado.

Si la issue tiene el label `sin-diseño`, este artefacto no se crea y la tarjeta pasa directo a Desarrollo.

### 4.3 Desarrollo: `tareas.md` y código

Divide el diseño en tareas chicas y las implementa.

| | |
|---|---|
| **Entrada** | `diseno.md` aprobado (o label `sin-diseño` con `spec.md` aprobada) |
| **Artefacto** | `specs/NNN-descripcion/tareas.md` a partir de [`_plantillas/tareas.md`](../specs/_plantillas/tareas.md), el código y el PR |
| **Formato** | Lista de tareas `T-NN` en orden, cada una con los `RF`/`CA` que cubre y los archivos que toca. Commits con Conventional Commits que mencionan la tarea (`feat(materias): agregar tabla de materias (T-02)`) |
| **Validación** | Ver checklist abajo |

Checklist de validación:

- [ ] `tareas.md` escrito **antes** de empezar el código.
- [ ] Todas las tareas marcadas como hechas.
- [ ] Cada `CA` de la spec está cubierto por al menos una tarea.
- [ ] El código no agrega comportamiento que no esté en la spec.
- [ ] PR hacia `develop` con el template completo, `Closes #N` y link a la carpeta de la spec.
- [ ] Checks en verde.

### 4.4 Testing: `testing.md`

Verifica que lo construido cumple la spec.

| | |
|---|---|
| **Entrada** | PR listo para revisión con el contrato 4.3 cumplido |
| **Artefacto** | `specs/NNN-descripcion/testing.md` a partir de [`_plantillas/testing.md`](../specs/_plantillas/testing.md) |
| **Formato** | Entorno de prueba, un caso por cada `CA` con pasos, resultado esperado, resultado obtenido y estado (✅ / ❌), pruebas en celular y navegadores, defectos encontrados, veredicto |
| **Validación** | Ver checklist abajo |

Checklist de validación:

- [ ] Hay un caso de prueba por cada `CA` de la spec.
- [ ] Todos los casos en ✅.
- [ ] Probado en celular y en al menos dos navegadores.
- [ ] Defectos encontrados resueltos o pasados a issues nuevas (si no bloquean).
- [ ] Veredicto **Aprobado**.

Con el veredicto aprobado se hace squash merge del PR a `develop`.

### 4.5 Deploy: `releases/vX.Y.Z.md`

Publica un conjunto de cambios en producción.

| | |
|---|---|
| **Entrada** | Uno o más cambios en `develop` con su `testing.md` aprobado |
| **Artefacto** | `releases/vX.Y.Z.md` a partir de [`_plantillas/release.md`](../specs/_plantillas/release.md), PR de release `develop` → `master` y GitHub Release |
| **Formato** | Versión, fecha, lista de specs e issues incluidas, cambios por tipo (nuevas, correcciones, otros), verificación en producción, notas para el rollback |
| **Validación** | Ver checklist abajo |

Checklist de validación:

- [ ] Todas las specs incluidas tienen `testing.md` aprobado.
- [ ] Versión calculada según [Semantic Versioning](RAMAS-Y-RELEASES.md#versionado).
- [ ] PR de release con `Closes #N` de cada issue incluida.
- [ ] Web verificada en producción después del deploy.
- [ ] Tag y GitHub Release creados.

## 5. Resumen

| Etapa | Recibe | Entrega | Pregunta que responde |
|---|---|---|---|
| Backlog | Necesidad | Issue | ¿Qué se necesita? |
| Análisis | Issue | `spec.md` | ¿Qué hay que construir y cómo se sabe que está bien? |
| Diseño | `spec.md` | `diseno.md` | ¿Cómo se va a construir? |
| Desarrollo | `diseno.md` | `tareas.md` + código + PR | ¿Está construido? |
| Testing | PR | `testing.md` | ¿Cumple la spec? |
| Deploy | Cambios en `develop` | `releases/vX.Y.Z.md` + release | ¿Está en producción? |

## 6. Specs livianas

Para no burocratizar cambios chicos:

| Tipo de issue | Artefactos obligatorios |
|---|---|
| Feature | `spec.md`, `diseno.md` (o `sin-diseño`), `tareas.md`, `testing.md` |
| Bug | `spec.md` reducida (problema, comportamiento esperado como `CA`, fuera de alcance) y `testing.md` |
| Tarea técnica, docs o configuración | Ninguno: la issue con criterios de aceptación alcanza. Label `sin-diseño` |
| Hotfix | `spec.md` reducida y `testing.md`, se pueden completar después del deploy en el mismo día |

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
- ¿Los identificadores (`RF`, `CA`, `T`) ayudan a rastrear o solo agregan trabajo?
- ¿Los artefactos se mantienen actualizados cuando cambia el código?
- ¿El tiempo de Análisis y Diseño es proporcional al tamaño del cambio?
