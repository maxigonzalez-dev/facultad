# Cómo trabajar en este repo

## Flujo de trabajo

1. Crear (o elegir) un **issue** con el template que corresponda.
2. Crear una rama desde `main` con el formato `tipo/descripcion-corta`:
   - `feat/` nueva funcionalidad
   - `fix/` corrección de bug
   - `docs/` documentación
   - `chore/` configuración y mantenimiento
   - `refactor/` cambios internos sin cambiar comportamiento
3. Hacer commits siguiendo [Conventional Commits](https://www.conventionalcommits.org/es/):
   `feat: agregar listado de materias`, `fix: corregir cálculo de promedio`.
4. Abrir un **Pull Request** hacia `main` completando el template y enlazando el issue (`Closes #N`).
5. Hacer merge con **squash** una vez revisado. La rama se borra automáticamente.

## Reglas de la rama `main`

- No se hace push directo: todo entra por PR.
- La rama `main` es la que publica GitHub Pages, así que siempre tiene que estar funcionando.
