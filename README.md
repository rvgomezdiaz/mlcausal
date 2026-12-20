# Machine Learning Causal. Una visión para Finanzas.

**Autor:** Dr. Raúl Vladimir Gómez Díaz — Universidad de Guadalajara (`raul.gomez@academicos.udg.mx`)

Libro interactivo en español sobre **Machine Learning Causal** con enfoque en **Finanzas**, construido con [Jupyter Book v2](https://jupyterbook.org) (motor MyST).

## Declaración de asistencia de IA

Este repositorio y su estructura editorial son desarrollados con **asistencia de inteligencia artificial**, bajo la dirección académica, autoría, revisión y responsabilidad del Dr. Raúl Vladimir Gómez Díaz.

## Estructura del proyecto

```text
mlcausal/
├── .github/workflows/deploy.yml   # Compilación y despliegue en GitHub Pages
├── myst.yml                       # Configuración principal y tabla de contenidos
├── requirements.txt               # Dependencias de Python y Jupyter Book v2
├── references.bib                 # Bibliografía en formato BibTeX
├── index.md                       # Portada del libro
├── preliminar/                    # Prefacio, cómo usar el libro, datos y software
├── introduccion.md                # Introducción. Predecir no es intervenir
├── parte-1/                       # Caps. 1–5 (Fundamentos de probabilidad y estadística)
├── parte-2/                       # Caps. 6–17 (Inferencia causal clásica)
├── parte-3/                       # Caps. 18–24 (Machine Learning causal)
├── parte-4/                       # Cap. 25 (Práctica)
└── apendices/                     # Apéndices A–F
```

## Uso local

1. Crea y activa un entorno virtual (Python 3.10+ recomendado; Jupyter Book v2 requiere Node.js):

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

2. Inicia el servidor de vista previa local:

```bash
jupyter book start
```

3. Compila el sitio HTML ejecutando los notebooks:

```bash
jupyter book build --html --execute
```

## Publicación en GitHub Pages

1. En GitHub, ve a **Settings → Pages**.
2. En **Build and deployment → Source**, selecciona **GitHub Actions**.
3. Cada `push` a `main` compilará el libro y lo publicará en `https://rvgomezdiaz.github.io/mlcausal/`.
