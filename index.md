---
title: Machine Learning Causal
subtitle: Una visión para Finanzas
---

Bienvenido a **Machine Learning Causal. Una visión para Finanzas.**, un libro interactivo en español dedicado a la intersección entre el *aprendizaje automático* (*machine learning*) y la *inferencia causal* aplicados a problemas financieros.

El objetivo de este libro es combinar rigor conceptual con código reproducible en Python para responder preguntas de la forma: **«¿qué pasaría si intervenimos?»** en lugar de limitarnos a predecir qué ocurrirá bajo las condiciones actuales.

## ¿Qué encontrarás aquí?

::::{grid} 1 1 2 2
:gutter: 3

:::{card} Fundamentos
Diferencia entre predicción y causalidad, marco de resultados potenciales, estimandos principales (`ATE`, `ATT`, `CATE`) y diagramas causales (DAGs).
:::

:::{card} Métodos y práctica
*Meta-learners* (`S-`, `T-` y `X-learner`), *Double/Debiased Machine Learning* (DML), bosques causales y un notebook ejecutable de extremo a extremo.
:::
::::

## Estructura del libro

0. **Fundamentos de Machine Learning en Finanzas**: ciclo de proyecto, datos financieros, sesgo-varianza, validación temporal (purga y embargo), *backtesting*, riesgo de modelo y reproducibilidad.
1. **Introducción**: por qué los modelos predictivos estándar fallan ante preguntas causales y cuándo conviene usar ML causal.
2. **Fundamentos causales**: resultados potenciales, supuestos de identificación y grafos acíclicos dirigidos.
3. **Métodos de ML causal**: panorama de estimadores modernos para efectos promedio y heterogéneos.
4. **Ejemplo práctico (notebook)**: simulación en Python con sesgo de confusión donde comparamos un estimador ingenuo frente a un *T-learner* y DML.
5. **Glosario**: definiciones rápidas y notación usada a lo largo del libro.

:::{tip}
Este libro está construido con [Jupyter Book v2](https://jupyterbook.org) (motor MyST). Puedes ejecutar el notebook localmente o adaptarlo con tus propios conjuntos de datos.
:::
