# Configuración manual del repositorio

Estos ajustes se hacen desde la web de GitHub (no se pueden versionar en archivos).

> **Importante:** En una cuenta **gratuita**, la protección de ramas y GitHub Pages solo funcionan si el repo es **público**.
> Si el repo es privado necesitás GitHub Pro.

## 1. General (Settings → General)

- **Features:** desactivar *Wikis* (la documentación vive en `docs/`). Dejar *Issues* y *Projects* activos.
- **Pull Requests:**
  - ✅ Allow squash merging → *Default commit message: Pull request title and description*
  - ❌ Allow merge commits
  - ❌ Allow rebase merging
  - ✅ Always suggest updating pull request branches
  - ✅ Allow auto-merge
  - ✅ Automatically delete head branches
- **About** (engranaje en la portada del repo): agregar la URL de Pages y los topics `github-pages`, `facultad`, `universidad`.

## 2. Protección de `master` (Settings → Rules → Rulesets → New branch ruleset)

- **Name:** `master`
- **Enforcement status:** Active
- **Target branches:** Add target → *Include default branch*
- **Rules:**
  - ✅ Restrict deletions
  - ✅ Require linear history
  - ✅ Require a pull request before merging
    - Required approvals: **0** (sos el único colaborador; GitHub no deja aprobar tus propios PRs)
    - ✅ Require conversation resolution before merging
    - Allowed merge methods: **Squash**
  - ✅ Require status checks to pass → agregar `Validar Conventional Commits`
  - ✅ Block force pushes
- **Bypass list:** vacío (o agregarte como *Repository admin* si querés poder hacer push directo en una emergencia).

## 3. GitHub Pages (Settings → Pages)

- **Source:** Deploy from a branch
- **Branch:** `master` / `/ (root)`
- La web queda en `https://maxigonzalez-dev.github.io/facultad/`.

## 4. Seguridad (Settings → Code security)

- ✅ Dependabot alerts
- ✅ Dependabot security updates
- ✅ Secret scanning / Push protection (si está disponible)

## Ya configurado desde archivos

| Archivo | Qué hace |
|---|---|
| `.github/CODEOWNERS` | Pide tu revisión automáticamente en cada PR |
| `.github/PULL_REQUEST_TEMPLATE.md` | Template de PRs |
| `.github/ISSUE_TEMPLATE/` | Templates de bug, feature y tarea (sin issues en blanco) |
| `.github/dependabot.yml` | Actualiza GitHub Actions semanalmente |
| `.github/workflows/pr-title.yml` | Valida que el título de cada PR siga Conventional Commits |
| `.editorconfig`, `.gitattributes` | Formato consistente (UTF-8, LF, 2 espacios) |
| Labels | `bug`, `enhancement`, `task`, `dependencies`, `mvp`, `fase-2`, `fase-3`, `prioridad: alta/media/baja` |
