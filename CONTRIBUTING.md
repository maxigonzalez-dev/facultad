# Cómo trabajar en este repo

## Antes de empezar

Leé estos documentos. Son de cumplimiento obligatorio para cualquier persona que trabaje en el repo:

- [Flujo de trabajo kanban](docs/FLUJO-DE-TRABAJO.md): columnas del tablero, políticas de entrada y salida, límites WIP, bloqueos y rituales.
- [Ramas y releases](docs/RAMAS-Y-RELEASES.md): `master` (producción), `develop` (desarrollo), ramas de trabajo, releases y hotfix.
- [Desarrollo guiado por especificaciones (SDD)](docs/SDD.md): contrato de cada etapa, artefactos y plantillas en `specs/`.

## Flujo de trabajo resumido

1. Toda tarea empieza como una **issue** creada con un template. Entra al tablero en **Backlog**.
2. En **Análisis** se crea una rama **desde `develop`** con el formato `tipo/N-descripcion` (ver [Ramas](#ramas)), se escribe `specs/NNN-descripcion/spec.md` y se abre un PR en borrador hacia `develop` con `Closes #N`.
3. En **Diseño** se agrega `diseno.md`, y en **Desarrollo** `tareas.md` y el código, con commits [Conventional Commits](#commits-conventional-commits).
4. El PR pasa a *Ready for review* con un [título representativo](#pull-requests) y el template completo.
5. En **Testing** se agrega `testing.md`. Con el veredicto aprobado se hace **squash merge** a `develop`.
6. El cambio llega a producción con el **release** `develop` → `master` (`releases/vX.Y.Z.md`), y la issue se cierra sola.

## Ramas

Formato: `tipo/N-descripcion-corta`, en minúsculas y con guiones, donde `N` es el número de issue. El `tipo` es el mismo que en los commits.

| Correcto | Incorrecto |
|---|---|
| `feat/12-listado-materias` | `nueva-rama` |
| `fix/15-calculo-promedio` | `Fix_Promedio` |
| `docs/18-guia-configuracion` | `maxi/cambios` |
| `hotfix/21-pagina-en-blanco` (desde `master`) | `feat/listado` (sin número de issue) |

Ver el detalle de cada rama y los métodos de merge en [RAMAS-Y-RELEASES.md](docs/RAMAS-Y-RELEASES.md).

## Commits (Conventional Commits)

Se sigue la especificación [Conventional Commits 1.0.0](https://www.conventionalcommits.org/es/v1.0.0/).

### Formato

```
<tipo>(<alcance opcional>): <descripción>

[cuerpo opcional]

[footer opcional]
```

### Tipos permitidos

| Tipo | Cuándo usarlo |
|---|---|
| `feat` | Nueva funcionalidad |
| `fix` | Corrección de un bug |
| `docs` | Solo documentación |
| `style` | Formato, espacios, punto y coma (sin cambios de lógica) |
| `refactor` | Cambio de código que no agrega features ni corrige bugs |
| `perf` | Mejora de rendimiento |
| `test` | Agregar o corregir tests |
| `build` | Sistema de build o dependencias |
| `ci` | Configuración de CI (GitHub Actions) |
| `chore` | Mantenimiento y configuración que no toca el código de la app |
| `revert` | Revierte un commit anterior |

### Alcances sugeridos

`materias`, `correlativas`, `notas`, `horarios`, `examenes`, `ui`, `datos`, `repo`, `spec`, `sdd`, `release`.

### Reglas

- La descripción va en **minúscula**, en **modo imperativo** y **sin punto final**: `agregar`, `corregir`, `quitar` (no `agregado` ni `agrega`).
- Máximo **72 caracteres** en la primera línea.
- El cuerpo explica **qué** y **por qué**, no **cómo**. Se separa de la primera línea con una línea en blanco.
- Un commit = un cambio lógico. Evitar commits como `cambios varios`.
- Cambios incompatibles: agregar `!` después del tipo (`feat!: ...`) y un footer `BREAKING CHANGE: <detalle>`.
- Referenciar issues en el footer: `Refs: #12` o `Closes #12`.

### Ejemplos

| Correcto | Incorrecto |
|---|---|
| `feat(materias): agregar listado por cuatrimestre` | `agregué materias` |
| `fix(notas): corregir redondeo del promedio` | `Fix: Arreglo promedio.` |
| `docs: documentar estructura de data/materias.json` | `update readme` |
| `chore(repo): agregar template de issues` | `cambios` |

## Pull Requests

### Título

El título del PR sigue **el mismo formato que un commit** (Conventional Commits), porque con squash merge **el título del PR se convierte en el commit que queda en `develop`**.

- Tiene que ser **representativo**: alguien que lee solo el historial entiende qué cambió.
- Describe el **resultado** del cambio, no el proceso (`feat(notas): calcular promedio con aplazos`, no `trabajando en notas`).
- Si el PR hace varias cosas que no se pueden describir en un título, probablemente deban ser varios PRs.
- Un check automático valida el formato del título en cada PR.

| Correcto | Incorrecto |
|---|---|
| `feat(correlativas): mostrar materias habilitadas para cursar` | `Correlativas` |
| `fix(ui): corregir desborde de la tabla en celular` | `fix` |
| `chore(repo): configurar templates y CODEOWNERS` | `Cambios del repo` |

### Descripción

- Completar el template: qué cambia y por qué, issue relacionado, tipo de cambio y cómo probarlo.
- Agregar capturas si cambia algo visual.
- PRs chicos y enfocados: más fáciles de revisar y de revertir.

### Base del PR

- Ramas de trabajo: base **`develop`**. GitHub propone `master` por defecto, hay que cambiarlo al abrir el PR.
- Releases (`develop` → `master`) y hotfix (`hotfix/*` → `master`): ver [RAMAS-Y-RELEASES.md](docs/RAMAS-Y-RELEASES.md).

### Merge

- Ramas de trabajo y hotfix: **squash merge**. El mensaje final es el título y la descripción del PR.
- Releases y back-merges: **merge commit**.
- Antes de mergear: check del título en verde, testing completo y conversaciones resueltas.

## Reglas de las ramas `master` y `develop`

- No se hace push directo: todo entra por PR.
- `master` es producción: GitHub Pages la publica, así que siempre tiene que estar funcionando.
- `develop` es desarrollo: tiene que estar siempre en condiciones de publicarse.
