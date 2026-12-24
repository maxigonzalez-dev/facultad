# Facultad

Mi sistema personal para organizar la carrera: materias, correlativas, notas, exámenes y horarios.
Se publica como web estática con **GitHub Pages**.

> **Estado:** fase 0, configuración y planificación.

## Links

- **Web:** https://maxigonzalez-dev.github.io/facultad/ (cuando Pages esté activado)
- **Plan de features y requerimientos:** [docs/PLAN.md](docs/PLAN.md)
- **Cómo contribuir:** [CONTRIBUTING.md](CONTRIBUTING.md)
- **Flujo de trabajo kanban:** [docs/FLUJO-DE-TRABAJO.md](docs/FLUJO-DE-TRABAJO.md)
- **Ramas y releases:** [docs/RAMAS-Y-RELEASES.md](docs/RAMAS-Y-RELEASES.md)
- **Configuración del repo:** [docs/CONFIGURACION.md](docs/CONFIGURACION.md)

## Features planificadas

| Fase | Features |
|---|---|
| MVP | Plan de estudios, correlativas, notas y promedio, progreso de la carrera |
| 2 | Horario semanal, calendario de exámenes, exportar/importar datos |
| 3 | Apuntes por materia, seguimiento de TPs, PWA, sincronización |

## Stack

HTML, CSS y JavaScript estáticos servidos por GitHub Pages (a confirmar en el plan).

## Correr localmente

```bash
git clone https://github.com/maxigonzalez-dev/facultad.git
cd facultad
python3 -m http.server 8000
# abrir http://localhost:8000
```

## Estructura

```
.
├── .github/          # Templates, CODEOWNERS, dependabot y workflows
├── docs/             # Plan y documentación
├── index.html        # Página principal (GitHub Pages)
└── README.md
```
