# Ramas y releases

Modelo de ramas del proyecto, basado en una versión simplificada de Git Flow.
El flujo kanban que lo usa está en [FLUJO-DE-TRABAJO.md](FLUJO-DE-TRABAJO.md).

## 1. Ramas

| Rama | Propósito | Se crea desde | Se mergea en | Cómo | Vida |
|---|---|---|---|---|---|
| `master` | **Producción.** GitHub Pages publica esta rama. | - | - | - | Permanente |
| `develop` | **Desarrollo.** Integra las features terminadas y probadas. | `master` | `master` (release) | PR con **merge commit** | Permanente |
| `feat/`, `fix/`, `docs/`, `refactor/`, `chore/`, `ci/`, `test/` | Trabajo de una issue | `develop` | `develop` | PR con **squash** | Se borra al mergear |
| `hotfix/` | Corrección urgente en producción | `master` | `master` y luego `develop` | PR con **squash** a `master` | Se borra al mergear |

```
master   ──●────────────────────●────────●──────────►  producción (Pages)
            \                  / \      /  \
develop      ●──●────●────●───●   \    /    ●──────────►  desarrollo
                 \  /    /         hotfix/   (back-merge)
feat/12-...       ●●    /
fix/15-...             ●
```

### Reglas

- **Nunca** se hace push directo a `master` ni a `develop`. Todo entra por PR.
- `master` solo recibe PRs desde `develop` (release) o desde `hotfix/*`.
- `develop` tiene que estar siempre en condiciones de publicarse.
- Una rama de trabajo = una issue. El nombre incluye el número de issue: `tipo/N-descripcion-corta`.
  - `feat/12-listado-materias`
  - `fix/15-redondeo-promedio`
  - `hotfix/21-pagina-en-blanco`
- Las ramas de trabajo se mantienen cortas (idealmente menos de 3 días). Si se desactualizan, se trae `develop` con *Update branch* desde el PR.

## 2. Trabajo diario (feature o fix)

```bash
git checkout develop
git pull
git checkout -b feat/12-listado-materias

# ... commits con Conventional Commits ...
git push -u origin feat/12-listado-materias
```

1. Abrir un **PR en borrador** con base **`develop`** (no `master`) y `Closes #12` en la descripción.
2. Al terminar, marcarlo *Ready for review*. La tarjeta pasa a **Listo para testing**.
3. Después del testing, **Squash and merge**. La tarjeta pasa a **Listo para deploy**.

> La issue **no** se cierra al mergear a `develop`: GitHub solo cierra issues con `Closes #N` cuando el
> cambio llega a la rama por defecto (`master`). Se cierra sola en el release, que es cuando el cambio
> está realmente en producción.

## 3. Release a producción

Se hace cuando la columna **Listo para deploy** tiene cambios que vale la pena publicar, o como mínimo
cada dos semanas si hay algo pendiente.

1. Verificar que `develop` funciona localmente (`python3 -m http.server 8000`).
2. Abrir un PR **`develop` → `master`**:
   - **Título:** `chore(release): vX.Y.Z`
   - **Descripción:** lista de los PRs e issues incluidos (`Closes #12`, `Closes #15`, ...) para que se cierren al mergear.
3. Mover a **Deploy** todas las tarjetas incluidas.
4. Mergear con **Create a merge commit** (no squash, para que `master` y `develop` compartan historia).
5. Esperar que termine el workflow *pages build and deployment* y verificar la web en producción.
6. Crear el **tag y el GitHub Release** `vX.Y.Z` sobre `master` (Releases → Draft a new release → *Generate release notes*).
7. Las issues se cierran solas y el tablero las mueve a **Hecho**.

### Versionado

Se usa [Semantic Versioning](https://semver.org/lang/es/): `MAYOR.MENOR.PARCHE`.

| Cambio | Ejemplo | Versión |
|---|---|---|
| Antes de la primera versión estable | cualquier release | `0.x.y` |
| Primera versión estable | la web ya se puede usar en el día a día | `1.0.0` |
| Nueva funcionalidad (`feat`) | horario semanal | sube MENOR: `1.1.0` |
| Solo correcciones (`fix`) | redondeo de promedio | sube PARCHE: `1.1.1` |
| Cambio incompatible (`feat!`) | nuevo formato de datos | sube MAYOR: `2.0.0` |

## 4. Hotfix

Para un bug que rompe producción y no puede esperar al próximo release.

```bash
git checkout master
git pull
git checkout -b hotfix/21-pagina-en-blanco
```

1. Abrir un PR **`hotfix/21-...` → `master`** con título `fix: ...` y `Closes #21`.
2. Probarlo (Testing) y mergear con **squash**.
3. Verificar la web y crear el tag con la versión de parche (`vX.Y.Z+1`).
4. **Back-merge:** abrir un PR **`master` → `develop`** con título `chore(release): back-merge vX.Y.Z` y mergear con **merge commit**, para que el arreglo no se pierda en el próximo release.

## 5. Resumen de métodos de merge

| PR | Método |
|---|---|
| Rama de trabajo → `develop` | Squash and merge |
| `develop` → `master` (release) | Create a merge commit |
| `hotfix/*` → `master` | Squash and merge |
| `master` → `develop` (back-merge) | Create a merge commit |
