# Plan de features y requerimientos

> Borrador inicial. Las secciones marcadas con **(a definir)** dependen de las preguntas abiertas del final.

## 1. Objetivo

Tener un sistema propio, accesible desde cualquier dispositivo vía GitHub Pages, para organizar
la carrera: materias, cursadas, notas, exámenes, horarios y apuntes.

## 2. Restricciones técnicas

- **GitHub Pages solo sirve archivos estáticos** (HTML, CSS, JS). No hay servidor ni base de datos propia.
- Opciones para guardar datos:
  1. **Archivos JSON en el repo** (`data/*.json`): los editás y hacés commit. Simple, versionado, público si el repo es público.
  2. **localStorage del navegador**: se edita desde la web, pero los datos quedan solo en ese dispositivo (con exportar/importar JSON como respaldo).
  3. **Servicio externo gratuito** (Firebase / Supabase): login y sincronización entre dispositivos. Más complejo.
- Recomendación para arrancar: **opción 1 + 2** (datos base en JSON, edición local con exportar).
- **GitHub Pages en repos privados requiere GitHub Pro.** Si la cuenta es gratuita, el repo tiene que ser público para publicar la web.

## 3. Stack propuesto

| Capa | Opción simple (recomendada para empezar) | Opción más completa |
|---|---|---|
| Frontend | HTML + CSS + JavaScript sin framework | Vite + React/Vue |
| Estilos | CSS propio o Pico.css | Tailwind |
| Datos | JSON + localStorage | Supabase / Firebase |
| Deploy | Pages desde la rama `master` | GitHub Actions que compila y publica |

## 4. Features (backlog inicial)

### MVP (fase 1)
- [ ] **Plan de estudios**: listado de materias por año/cuatrimestre con estado (pendiente, cursando, regular, aprobada).
- [ ] **Correlativas**: ver qué materias puedo cursar/rendir según las aprobadas.
- [ ] **Notas y promedio**: cargar notas finales, calcular promedio general y con/sin aplazos.
- [ ] **Progreso de la carrera**: porcentaje de materias aprobadas.

### Fase 2
- [ ] **Horario semanal** de la cursada actual.
- [ ] **Calendario de exámenes**: parciales, finales, entregas, con fechas próximas destacadas.
- [ ] **Exportar/importar** datos (JSON) como respaldo.

### Fase 3
- [ ] **Apuntes y recursos** por materia (links a Drive, PDFs, videos).
- [ ] **Seguimiento de TPs** y entregas.
- [ ] **Modo oscuro** y diseño mobile-first / instalable (PWA).
- [ ] **Login y sincronización** entre dispositivos (si se elige servicio externo).

## 5. Requerimientos no funcionales

- Funciona bien en celular (mobile-first).
- Carga rápida, sin dependencias pesadas.
- Datos respaldables (export JSON) y versionados en el repo.
- Código simple de mantener por una sola persona.

## 6. Hoja de ruta

| Fase | Entregable |
|---|---|
| 0 | Repo creado, Pages activado, plan acordado |
| 1 | MVP: plan de estudios, correlativas, notas, progreso |
| 2 | Horarios, calendario de exámenes, exportar/importar |
| 3 | Apuntes, TPs, PWA, sincronización |

## 7. Preguntas abiertas

1. ¿Qué carrera y facultad? ¿Tenés el plan de estudios (materias y correlativas) en algún link o PDF?
2. ¿La web es solo para vos, o la querés compartir (por ejemplo con compañeros)?
3. ¿Querés editar los datos desde la web, o te alcanza con editar archivos en el repo?
4. ¿Repo público o privado? (afecta a GitHub Pages, ver sección 2)
5. ¿Preferís JavaScript simple o te interesa aprender un framework (React/Vue) con este proyecto?
6. ¿Alguna feature que falte o que quieras priorizar?
