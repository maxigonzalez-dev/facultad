# Specs

Especificaciones de cada issue, siguiendo el proceso [SDD](../docs/SDD.md).

## Crear una spec nueva

Al pasar una issue a **Análisis**:

```bash
git checkout develop && git pull
git checkout -b feat/12-listado-materias
mkdir specs/012-listado-materias
cp specs/_plantillas/spec.md specs/012-listado-materias/spec.md
```

1. Completar `spec.md` y hacer commit: `docs(spec): especificar listado de materias`.
2. Abrir un **PR en borrador** hacia `develop` con `Closes #12`. El mismo PR acompaña la issue en todas las etapas.
3. En cada etapa se agrega el artefacto que corresponde copiando su plantilla:

| Etapa | Plantilla | Commit sugerido |
|---|---|---|
| Análisis | `spec.md` | `docs(spec): especificar ...` |
| Diseño | `diseno.md` | `docs(spec): diseñar ...` |
| Desarrollo | `tareas.md` | `docs(spec): planificar tareas de ...` y luego `feat: ...` |
| Testing | `testing.md` | `test(spec): registrar pruebas de ...` |
| Deploy | `release.md` → `releases/vX.Y.Z.md` | `chore(release): vX.Y.Z` |

## Índice

| Spec | Issue | Estado |
|---|---|---|
| _Todavía no hay specs._ | | |
