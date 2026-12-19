---
title: Introducción
---

# Introducción: predicción vs. causalidad

El aprendizaje automático tradicional sobresale en problemas de **predicción**: dada una matriz de características $X$, estimar la esperanza condicional $\mathbb{E}[Y \mid X]$. Sin embargo, muchas decisiones en economía, medicina, política pública y producto requieren responder preguntas **causales**: *¿cuánto cambiaría el resultado $Y$ si intervenimos sobre un tratamiento $T$?*

## Dos preguntas distintas

| Enfoque | Pregunta típica | Objetivo matemático | Ejemplo |
| :--- | :--- | :--- | :--- |
| **Predicción** | ¿Qué clientes probablemente cancelarán su suscripción? | Estimar $\mathbb{E}[Y \mid X]$ | Modelo de *churn* |
| **Inferencia causal** | ¿Qué clientes *dejarán de cancelar* si les enviamos un descuento? | Estimar $\mathbb{E}[Y(1) - Y(0) \mid X]$ | Campaña de retención óptima |

:::{warning}
Un modelo con excelente desempeño predictivo (alto $R^2$ o AUC) puede entregar estimaciones completamente sesgadas de un efecto causal si existen **variables de confusión** (*confounders*) o si se ajusta por variables incorrectas (como un **colisionador**).
:::

## ¿Qué aporta el Machine Learning a la inferencia causal?

Los enfoques clásicos suelen depender de supuestos paramétricos fuertes (por ejemplo, linealidad). El ML causal permite:

1. **Estimar funciones de molestia (*nuisance functions*) de forma flexible**: tanto el *propensity score* $e(X) = P(T=1 \mid X)$ como la regresión de resultados $\mu_t(X) = \mathbb{E}[Y \mid T=t, X]$.
2. **Descubrir heterogeneidad en los efectos del tratamiento**: estimar el efecto condicional promedio (`CATE`) en espacios de características de alta dimensión.
3. **Mantener validez estadística**: técnicas como la ortogonalización de Neyman y el *cross-fitting* en *Double/Debiased Machine Learning* {cite}`chernozhukov2018double` reducen el sesgo de regularización.

## Cómo leer este libro

- En el capítulo de **Fundamentos causales** fijamos la notación formal y los supuestos necesarios para identificar efectos a partir de datos observacionales.
- En **Métodos de ML causal** revisamos los estimadores más utilizados en la práctica.
- En el **Ejemplo práctico** ponemos todo en acción con una simulación controlada donde conocemos el efecto causal verdadero.
