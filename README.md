# Machine Learning Causal. Una visión para Finanzas.

Libro interactivo en español sobre **Machine Learning Causal** con enfoque en **Finanzas**, construido con [Jupyter Book v2](https://jupyterbook.org) (motor MyST).

## Estructura del proyecto

```text
mlcausal/
├── .github/workflows/deploy.yml   # Compilación y despliegue en GitHub Pages
├── myst.yml                       # Configuración principal y tabla de contenidos
├── requirements.txt               # Dependencias de Python y Jupyter Book v2
├── references.bib                 # Bibliografía en formato BibTeX
├── index.md                       # Portada del libro
├── capitulos/
│   ├── 00-fundamentos-ml-finanzas.md
│   ├── 01-introduccion.md
│   ├── 02-fundamentos-causales.md
│   ├── 03-metodos-ml-causal.md
│   └── 04-ejemplo-practico.ipynb
└── apendices/
    └── glosario.md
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

3. Compila el sitio HTML ejecutando el notebook:

```bash
jupyter book build --html --execute
```

## Publicación en GitHub Pages

1. En GitHub, ve a **Settings → Pages**.
2. En **Build and deployment → Source**, selecciona **GitHub Actions**.
3. Cada `push` a `main` compilará el libro y lo publicará en `https://rvgomezdiaz.github.io/mlcausal/`.
