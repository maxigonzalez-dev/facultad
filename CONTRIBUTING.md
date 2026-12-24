# Cómo trabajar en este repo

## Flujo de trabajo

1. Crear (o elegir) un **issue** con el template que corresponda.
2. Crear una rama desde `master` con el formato `tipo/descripcion-corta` (ver [Ramas](#ramas)).
3. Hacer commits siguiendo [Conventional Commits](#commits-conventional-commits).
4. Abrir un **Pull Request** hacia `master` con un [título representativo](#pull-requests), completar el template y enlazar el issue (`Closes #N`).
5. Hacer merge con **squash** una vez revisado. La rama se borra automáticamente.

## Ramas

Formato: `tipo/descripcion-corta`, en minúsculas y con guiones. El `tipo` es el mismo que en los commits.

| Correcto | Incorrecto |
|---|---|
| `feat/listado-materias` | `nueva-rama` |
| `fix/calculo-promedio` | `Fix_Promedio` |
| `docs/guia-configuracion` | `maxi/cambios` |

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

`materias`, `correlativas`, `notas`, `horarios`, `examenes`, `ui`, `datos`, `repo`.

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

El título del PR sigue **el mismo formato que un commit** (Conventional Commits), porque con squash merge **el título del PR se convierte en el commit final de `master`**.

- Tiene que ser **representativo**: alguien que lee solo el historial de `master` entiende qué cambió.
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

### Merge

- Solo **squash merge**. El mensaje final es el título y la descripción del PR.
- Antes de mergear: check del título en verde y conversaciones resueltas.

## Reglas de la rama `master`

- No se hace push directo: todo entra por PR.
- La rama `master` es la que publica GitHub Pages, así que siempre tiene que estar funcionando.
