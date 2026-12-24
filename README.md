# Facultad

Mi sistema personal para organizar la carrera: materias, correlativas, notas, exámenes y horarios.
Se publica como web estática con **GitHub Pages**.

> **Estado:** configuración y planificación.

## Links

- **Web:** https://maxigonzalez-dev.github.io/facultad/ (cuando Pages esté activado)
- **Plan de features y requerimientos:** [docs/PLAN.md](docs/PLAN.md)
- **Cómo contribuir:** [CONTRIBUTING.md](CONTRIBUTING.md)
- **Flujo de trabajo kanban:** [docs/FLUJO-DE-TRABAJO.md](docs/FLUJO-DE-TRABAJO.md)
- **Ramas y releases:** [docs/RAMAS-Y-RELEASES.md](docs/RAMAS-Y-RELEASES.md)
- **Desarrollo guiado por especificaciones (SDD):** [docs/SDD.md](docs/SDD.md)
- **Configuración del repo:** [docs/CONFIGURACION.md](docs/CONFIGURACION.md)

## Features planificadas

- Plan de estudios y correlativas
- Notas, promedio y progreso de la carrera
- Horario semanal y calendario de exámenes
- Exportar e importar datos
- Apuntes por materia y seguimiento de TPs
- PWA y sincronización entre dispositivos

El detalle está en el [plan](docs/PLAN.md).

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
├── docs/             # Plan y documentación del proceso
├── releases/         # Notas de cada release
├── specs/            # Specs SDD y plantillas
├── index.html        # Página principal (GitHub Pages)
└── README.md
```
