# Flujo de trabajo kanban

Este documento define cómo se planifica y se avanza el trabajo en el proyecto. Cualquier persona que
trabaje en el repo tiene que seguirlo. El modelo de ramas y releases está en
[RAMAS-Y-RELEASES.md](RAMAS-Y-RELEASES.md).

## 1. Principios

1. **Todo trabajo es una issue.** No se escribe código, diseño ni documentación sin una issue en el tablero.
2. **El tablero refleja la realidad.** Si una issue cambia de estado, la tarjeta se mueve en ese momento.
3. **Sistema pull.** Una tarjeta avanza solo cuando la columna siguiente tiene lugar (ver límites WIP). Nadie "empuja" trabajo a una etapa llena.
4. **Terminar antes de empezar.** Antes de tomar una tarjeta nueva, ayudar a destrabar o terminar lo que ya está en curso.
5. **Las tarjetas solo avanzan hacia la derecha.** Si una etapa encuentra un problema, la tarjeta vuelve a la etapa que tiene que resolverlo (ver [Retrocesos](#6-retrocesos)).

## 2. El tablero

El tablero es el GitHub Project **Facultad**, vinculado a este repo.

```
Backlog | Análisis | Listo para diseño | Diseño | Listo para desarrollo | Desarrollo | Listo para testing | Testing | Listo para deploy | Deploy | Hecho
        |  (WIP 2) |   acumulación     | (WIP 2)|     acumulación       |  (WIP 2)   |    acumulación     | (WIP 2) |    acumulación    |        |
```

### Columnas de trabajo y de acumulación

- **Columnas de trabajo** (Análisis, Diseño, Desarrollo, Testing, Deploy): alguien está trabajando activamente en la tarjeta.
- **Columnas de acumulación** ("Listo para..."): la etapa anterior terminó y la tarjeta espera que la siguiente etapa la tome. Sirven para:
  - Separar "terminado acá" de "empezado allá", así se ve dónde se acumula el trabajo.
  - Detectar cuellos de botella: si una columna de acumulación crece, la etapa siguiente es el cuello de botella y hay que ayudar ahí antes de empezar trabajo nuevo.

### Límites WIP (trabajo en curso)

| Columna | Límite | Motivo |
|---|---|---|
| Análisis | 2 | Evita analizar más de lo que se puede construir |
| Diseño | 2 | |
| Desarrollo | 2 | Una rama activa por tarjeta |
| Testing | 2 | |
| Listo para desarrollo + Listo para testing | 5 en total | Si se llena, frenar etapas anteriores |
| Deploy | sin límite | Las tarjetas salen juntas en un release |

Cuando una columna llega a su límite, **no se toma trabajo nuevo** en la etapa anterior: se ayuda a vaciar la columna llena.

## 3. Políticas por columna

Cada columna tiene una **definición de entrada** (qué tiene que cumplir la tarjeta para entrar) y una
**definición de salida** (qué tiene que estar hecho para pasar a la siguiente).

### Backlog

Ideas, pedidos y bugs reportados, todavía sin analizar.

- **Entrada:** issue creada con alguno de los templates (feature, bug, tarea) y asignada a un milestone de fase, o sin milestone si todavía no se sabe.
- **Salida:** priorizada en la revisión semanal (campo *Prioridad*) y elegida para analizar.

### Análisis

Se entiende el problema y se define **qué** hay que hacer.

- **Entrada:** issue priorizada y con lugar en la columna (WIP 2).
- **Trabajo:**
  - Escribir o completar el **problema** y la **propuesta**.
  - Escribir **criterios de aceptación** verificables (checklist en la issue).
  - Definir qué queda **fuera de alcance**.
  - Estimar el **Tamaño** (S, M, L). Si es L, dividirla en issues más chicas y vincularlas.
  - Marcar dependencias con otras issues.
- **Salida → Listo para diseño:** criterios de aceptación escritos, tamaño S o M y sin dudas abiertas.
- **Atajo:** si la issue no necesita diseño (por ejemplo, una tarea de configuración o un bug sin cambio visual), se le agrega el label `sin-diseño` y pasa directo a **Listo para desarrollo**.

### Listo para diseño

Acumulación. La tarjeta espera a que haya lugar en Diseño.

### Diseño

Se define **cómo** se va a resolver.

- **Entrada:** análisis completo.
- **Trabajo** (según el tipo de issue):
  - **UI:** boceto o wireframe (imagen, Figma o descripción con estructura de la pantalla) adjunto en la issue, pensado primero para celular.
  - **Datos:** estructura de los archivos JSON o del almacenamiento que se agregan o cambian.
  - **Técnico:** archivos o componentes que se van a tocar y enfoque elegido.
- **Salida → Listo para desarrollo:** diseño adjunto o comentado en la issue y coherente con los criterios de aceptación.

### Listo para desarrollo

Acumulación. Es la "cola de trabajo listo". Se toma siempre la tarjeta de mayor prioridad.

### Desarrollo

Se construye la solución.

- **Entrada:** diseño listo (o label `sin-diseño`) y lugar en la columna.
- **Trabajo:**
  - Asignarse la issue.
  - Crear la rama desde `develop`: `tipo/numero-descripcion` (por ejemplo `feat/12-listado-materias`).
  - Abrir un **PR en borrador (draft)** hacia `develop` apenas haya un primer commit, con `Closes #N` en la descripción.
  - Commits con [Conventional Commits](../CONTRIBUTING.md#commits-conventional-commits).
- **Salida → Listo para testing:** todos los criterios de aceptación implementados, PR marcado como *Ready for review*, checks en verde y probado por quien lo desarrolló.

### Listo para testing

Acumulación. El PR está listo y espera que alguien lo pruebe.

### Testing

Se verifica que la solución cumple lo pedido.

- **Entrada:** PR listo para revisión, checks en verde.
- **Trabajo:**
  - Revisar el código del PR.
  - Correr la web localmente desde la rama del PR (`python3 -m http.server 8000`).
  - Verificar **cada criterio de aceptación** y marcarlo en la issue.
  - Probar en celular (o vista móvil del navegador) y en al menos dos navegadores.
  - Si es un bug: confirmar que ya no se reproduce con los pasos del reporte.
- **Salida → Listo para deploy:** todos los criterios verificados, conversaciones del PR resueltas y **PR mergeado a `develop`** (squash).
- **Si falla:** ver [Retrocesos](#6-retrocesos).

### Listo para deploy

Acumulación. El cambio ya está en `develop` y espera el próximo release a producción.

### Deploy

El cambio se publica en producción.

- **Entrada:** cambio mergeado en `develop`.
- **Trabajo:** se abre el **PR de release** `develop` → `master` con todas las tarjetas de *Listo para deploy* (ver [RAMAS-Y-RELEASES.md](RAMAS-Y-RELEASES.md#3-release-a-producción)).
- **Salida → Hecho:** PR de release mergeado, GitHub Pages publicado y verificado en `https://maxigonzalez-dev.github.io/facultad/`.

### Hecho

El cambio está en producción. Al mergear el release a `master`, las issues con `Closes #N` se cierran
solas y el tablero las mueve a esta columna. Se archivan automáticamente a los 14 días.

## 4. Ciclo de vida de una issue

| Columna | Estado de la issue | Rama | PR |
|---|---|---|---|
| Backlog, Análisis, Diseño | Abierta | - | - |
| Desarrollo | Abierta, asignada | `tipo/N-descripcion` | Draft hacia `develop` |
| Listo para testing, Testing | Abierta | `tipo/N-descripcion` | Ready for review |
| Listo para deploy, Deploy | Abierta | mergeada en `develop` | Mergeado |
| Hecho | **Cerrada** | en `master` | Release mergeado |

## 5. Bloqueos

- Si una tarjeta no puede avanzar por algo externo, se le agrega el label **`bloqueado`** y un comentario explicando qué la bloquea y qué se necesita.
- Una tarjeta bloqueada **sigue ocupando lugar** en el límite WIP de su columna. Eso obliga a resolver el bloqueo en vez de ignorarlo.
- Al resolverse, se quita el label y se comenta cómo se resolvió.

## 6. Retrocesos

Cuando una etapa encuentra un problema, la tarjeta vuelve a la columna de **trabajo** que tiene que resolverlo, con un comentario que explique el motivo:

| Se detecta en | Problema | Vuelve a |
|---|---|---|
| Diseño | Faltan datos o los criterios no alcanzan | Análisis |
| Desarrollo | El diseño no es viable o falta definir algo | Diseño |
| Testing | Un criterio de aceptación no se cumple | Desarrollo |
| Testing | El criterio estaba mal definido | Análisis |
| Deploy | Falla en producción | Ver hotfix en [RAMAS-Y-RELEASES.md](RAMAS-Y-RELEASES.md#4-hotfix) |

## 7. Bugs urgentes (carril rápido)

Un bug que rompe la web en producción:

1. Se crea la issue con el template de bug y los labels `bug`, `prioridad: alta` y `hotfix`.
2. **Salta el límite WIP** y pasa directo a **Desarrollo** (análisis y diseño mínimos en la issue).
3. Se resuelve con una rama `hotfix/` desde `master` (ver [RAMAS-Y-RELEASES.md](RAMAS-Y-RELEASES.md#4-hotfix)).
4. Solo puede haber **un** hotfix en curso a la vez.

## 8. Rituales

| Cuándo | Qué | Resultado |
|---|---|---|
| Semanal | **Revisión del backlog** | Issues nuevas priorizadas, milestone asignado, las más importantes pasan a Análisis |
| Semanal | **Revisión del tablero** (de derecha a izquierda) | Bloqueos atendidos, tarjetas estancadas identificadas, columnas llenas destrabadas |
| Cada 1 o 2 semanas, o cuando *Listo para deploy* tiene valor para publicar | **Release** | PR `develop` → `master` mergeado y web verificada |
| Al cerrar un milestone | **Retrospectiva** | Qué funcionó, qué no, y ajustes a este documento |

## 9. Métricas

Se revisan en la vista **Insights** del Project:

- **Lead time:** desde que la issue entra a Análisis hasta que llega a Hecho.
- **Throughput:** issues que llegan a Hecho por semana.
- **Tarjetas estancadas:** cualquier tarjeta que lleve más de 7 días en la misma columna se revisa en la reunión semanal.

## 10. Configuración del Project

Ver [CONFIGURACION.md](CONFIGURACION.md#5-github-project-tablero-kanban) para crear las columnas, los campos, las vistas y los workflows automáticos.
