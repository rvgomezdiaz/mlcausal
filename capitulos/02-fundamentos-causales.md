---
title: Fundamentos causales
---

# Fundamentos causales

Antes de aplicar algoritmos de aprendizaje automático, necesitamos definir con precisión **qué es un efecto causal** y bajo qué supuestos podemos identificarlo a partir de datos {cite}`hernan2020causal,pearl2009causality`.

## El marco de resultados potenciales

Para cada unidad $i$ con tratamiento binario $T_i \in \{0, 1\}$, postulamos dos **resultados potenciales**:

- $Y_i(1)$: resultado que se observaría si la unidad recibe el tratamiento ($T_i = 1$).
- $Y_i(0)$: resultado que se observaría si la unidad **no** recibe el tratamiento ($T_i = 0$).

El efecto causal individual es:

$$\tau_i = Y_i(1) - Y_i(0)$$

El **problema fundamental de la inferencia causal** es que para cada unidad solo observamos uno de los dos resultados:

$$Y_i = T_i Y_i(1) + (1 - T_i) Y_i(0)$$

## Principales estimandos

Dado que no observamos $\tau_i$ directamente, nos enfocamos en promedios poblacionales o condicionales:

- **ATE** (*Average Treatment Effect*):
  $$\text{ATE} = \mathbb{E}[Y(1) - Y(0)]$$
- **ATT** (*Average Treatment Effect on the Treated*):
  $$\text{ATT} = \mathbb{E}[Y(1) - Y(0) \mid T = 1]$$
- **CATE** (*Conditional Average Treatment Effect*):
  $$\tau(x) = \mathbb{E}[Y(1) - Y(0) \mid X = x]$$

## Supuestos de identificación

Para identificar efectos causales a partir de datos observacionales suelen requerirse tres supuestos clave:

1. **Consistencia y ausencia de interferencia (SUTVA)**: el resultado potencial de una unidad no depende de las asignaciones de otras unidades y coincide con el resultado observado bajo el tratamiento recibido.
2. **Ignorabilidad condicional (sin confusión no observada)**:
   $$(Y(1), Y(0)) \perp\!\!\!\perp T \mid X$$
   Una vez condicionamos en $X$, el tratamiento se asigna como si fuera aleatorio.
3. **Positividad (solapamiento / *overlap*)**:
   $$0 < P(T = 1 \mid X = x) < 1$$
   Para cada perfil de covariables $x$ existe probabilidad positiva tanto de ser tratado como de pertenecer al grupo control.

## Diagramas causales (DAGs)

Los **grafos acíclicos dirigidos** (DAGs) permiten visualizar supuestos cualitativos sobre el proceso generador de datos {cite}`pearl2009causality`. Por ejemplo, un escenario clásico con una variable de confusión $X$:

```{mermaid}
flowchart LR
    X["Covariables / Confusor (X)"] --> T["Tratamiento (T)"]
    X --> Y["Resultado (Y)"]
    T --> Y
```

En este grafo existe un **camino de puerta trasera** (*backdoor path*) $T \leftarrow X \rightarrow Y$. Si no ajustamos por $X$, la asociación observada entre $T$ e $Y$ mezcla el efecto causal directo ($T \rightarrow Y$) con la correlación espuria inducida por $X$.
