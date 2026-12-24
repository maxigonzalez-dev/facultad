# Configuración manual del repositorio

Estos ajustes se hacen desde la web de GitHub (no se pueden versionar en archivos).

> **Importante:** En una cuenta **gratuita**, la protección de ramas y GitHub Pages solo funcionan si el repo es **público**.
> Si el repo es privado necesitás GitHub Pro.

## 1. General (Settings → General)

- **Default branch:** `master` (producción). Se mantiene `master` como rama por defecto porque GitHub Pages publica desde ahí y porque `Closes #N` solo cierra issues al llegar a la rama por defecto.
- **Features:** desactivar *Wikis* (la documentación vive en `docs/`). Dejar *Issues* y *Projects* activos.
- **Pull Requests:**
  - ✅ Allow merge commits → *Default commit message: Pull request title* (para releases y back-merges)
  - ✅ Allow squash merging → *Default commit message: Pull request title and description* (para ramas de trabajo)
  - ❌ Allow rebase merging
  - ✅ Always suggest updating pull request branches
  - ✅ Allow auto-merge
  - ✅ Automatically delete head branches (no borra `develop` ni `master` porque están protegidas)
- **About** (engranaje en la portada del repo): agregar la URL de Pages y los topics `github-pages`, `facultad`, `universidad`.

## 2. Protección de ramas (Settings → Rules → Rulesets)

Ver el porqué de cada regla en [RAMAS-Y-RELEASES.md](RAMAS-Y-RELEASES.md).

### Ruleset `master` (producción)

- **Enforcement status:** Active
- **Target branches:** *Include default branch*
- **Rules:**
  - ✅ Restrict deletions
  - ✅ Require a pull request before merging
    - Required approvals: **0** (con un solo colaborador GitHub no deja aprobar tus propios PRs; subir a 1 si se suman personas)
    - ✅ Require conversation resolution before merging
    - Allowed merge methods: **Merge** y **Squash** (merge para releases, squash para hotfix)
  - ✅ Require status checks to pass → agregar `Validar Conventional Commits`
  - ✅ Block force pushes
  - ❌ Require linear history (los releases usan merge commit)

### Ruleset `develop` (desarrollo)

- **Enforcement status:** Active
- **Target branches:** *Add target → Include by pattern* → `develop`
- **Rules:**
  - ✅ Restrict deletions
  - ✅ Require a pull request before merging
    - Required approvals: **0**
    - ✅ Require conversation resolution before merging
    - Allowed merge methods: **Squash** y **Merge** (squash para ramas de trabajo, merge solo para back-merge)
  - ✅ Require status checks to pass → agregar `Validar Conventional Commits`
  - ✅ Block force pushes

**Bypass list** (en ambos): vacío, o agregarte como *Repository admin* para emergencias.

## 3. GitHub Pages (Settings → Pages)

- **Source:** Deploy from a branch
- **Branch:** `master` / `/ (root)`
- La web queda en `https://maxigonzalez-dev.github.io/facultad/`.

## 4. Seguridad (Settings → Code security)

- ✅ Dependabot alerts
- ✅ Dependabot security updates
- ✅ Secret scanning / Push protection (si está disponible)

## 5. GitHub Project (tablero kanban)

El proceso que implementa este tablero está en [FLUJO-DE-TRABAJO.md](FLUJO-DE-TRABAJO.md).

### 5.1 Vincular el Project al repo

Pestaña **Projects** del repo → **Link a project** → elegir el Project **Facultad**.

### 5.2 Columnas (campo Status)

Project → **⋯ → Settings → Fields → Status**. Dejar estas opciones, en este orden:

| # | Opción | Tipo | Descripción para poner en la opción |
|---|---|---|---|
| 1 | Backlog | Entrada | Sin analizar |
| 2 | Análisis | Trabajo | Definiendo qué hacer y criterios de aceptación |
| 3 | Listo para diseño | Acumulación | Análisis terminado |
| 4 | Diseño | Trabajo | Definiendo cómo resolverlo |
| 5 | Listo para desarrollo | Acumulación | Diseño terminado |
| 6 | Desarrollo | Trabajo | Rama y PR draft hacia develop |
| 7 | Listo para testing | Acumulación | PR listo para revisión |
| 8 | Testing | Trabajo | Verificando criterios de aceptación |
| 9 | Listo para deploy | Acumulación | Mergeado en develop |
| 10 | Deploy | Trabajo | En PR de release hacia master |
| 11 | Hecho | Salida | En producción |

### 5.3 Límites WIP

En la vista Board, menú de cada columna → **Set limit**:

| Columna | Límite |
|---|---|
| Análisis | 2 |
| Diseño | 2 |
| Desarrollo | 2 |
| Testing | 2 |

GitHub muestra la columna en rojo cuando se pasa el límite (no lo bloquea: la regla la cumplimos nosotros).

### 5.4 Campos personalizados

**⋯ → Settings → Fields → New field**:

| Campo | Tipo | Opciones |
|---|---|---|
| Prioridad | Single select | Alta, Media, Baja |
| Tamaño | Single select | S (menos de 1 h), M (hasta 1 día), L (más de 1 día, hay que dividir) |
| Tipo | Single select | Feature, Bug, Tarea, Docs |

Campos que ya vienen y se usan: **Assignees**, **Labels**, **Milestone** (fase), **Linked pull requests**.
Si la plantilla creó **Iteration** o **Estimate**, borrarlos (son de Scrum).

### 5.5 Vistas

| Vista | Layout | Configuración |
|---|---|---|
| **Kanban** | Board | Column by: Status. Mostrar campos Prioridad, Tamaño, Assignees, Labels, Milestone. Filtro: `-is:archived` |
| **Backlog** | Table | Filtro: `status:Backlog`. Group by: Milestone. Sort by: Prioridad |
| **Por fase** | Table | Group by: Milestone. Sort by: Status. Para ver avance por fase |
| **Mis tareas** | Board | Filtro: `assignee:@me -status:Hecho` |
| **Bloqueadas** | Table | Filtro: `label:bloqueado` |

### 5.6 Workflows automáticos

Project → **⋯ → Workflows**:

| Workflow | Configuración |
|---|---|
| Auto-add to project | Filtro `repo:maxigonzalez-dev/facultad is:issue,pr is:open`. Activo |
| Item added to project | Status: **Backlog** (solo issues) |
| Item reopened | Status: **Análisis** |
| Item closed | Status: **Hecho** |
| Pull request merged | Status: **Hecho** |
| Auto-archive items | `is:closed updated:<@today-14d` |

> Los PRs mergeados a `develop` **no** cierran la issue (solo `master` lo hace), así que la tarjeta de la issue
> se mueve a mano a *Listo para deploy*. Se cierra y pasa a *Hecho* sola con el release.
> Para que el tablero no tenga tarjetas duplicadas, se recomienda **trabajar con las tarjetas de las issues**
> y no con las de los PRs (en la vista Kanban se puede filtrar `is:issue`).

### 5.7 Insights

Project → **Insights** → New chart:

- **Por estado:** Bar chart, X axis: Status (muestra dónde se acumula el trabajo).
- **Flujo acumulado:** Historical chart, Group by: Status.

## Ya configurado desde archivos

| Archivo | Qué hace |
|---|---|
| `.github/CODEOWNERS` | Pide tu revisión automáticamente en cada PR |
| `.github/PULL_REQUEST_TEMPLATE.md` | Template de PRs (rama base, issue, testing) |
| `.github/ISSUE_TEMPLATE/` | Templates de bug, feature y tarea (sin issues en blanco) |
| `.github/dependabot.yml` | Actualiza GitHub Actions semanalmente con PRs hacia `develop` |
| `.github/workflows/pr-title.yml` | Valida que el título de cada PR siga Conventional Commits |
| `.editorconfig`, `.gitattributes` | Formato consistente (UTF-8, LF, 2 espacios) |
| Labels | `bug`, `enhancement`, `task`, `documentation`, `dependencies`, `mvp`, `fase-2`, `fase-3`, `prioridad: alta/media/baja`, `bloqueado`, `hotfix`, `release`, `sin-diseño` |
| Milestones | Fase 0, Fase 1 - MVP, Fase 2, Fase 3 |
