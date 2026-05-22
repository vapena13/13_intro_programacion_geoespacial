# Tarea - Introducción a Programación Geoespacial

Este repositorio contiene la entrega de la tarea sobre introducción a programación geoespacial.

## Contenido

- `tarea_programacion_geoespacial.qmd`: documento fuente en Quarto.
- `index.html`: versión HTML del informe.
- `tarea_programacion_geoespacial.pdf`: versión PDF del informe.
- `mapa_interactivo_unal.html`: mapa web centrado en la Universidad Nacional de Colombia, Sede Bogotá.
- `assets/`: imágenes de apoyo del informe.
- `requirements.txt`: dependencias sugeridas para ejecutar el código en Python.

## Ejecución en Python

```bash
python -m venv .venv
source .venv/bin/activate  # Linux/macOS
# .venv\Scripts\Activate.ps1  # Windows PowerShell
pip install -r requirements.txt
```

## Renderizado con Quarto

```bash
quarto render tarea_programacion_geoespacial.qmd --to html
quarto render tarea_programacion_geoespacial.qmd --to pdf
```

## Entrega

Subir la carpeta completa a un repositorio público de GitHub y remitir la URL del repositorio.
