---
title: Glosario
---

# Glosario

**ATE (*Average Treatment Effect*)**
: Efecto causal promedio en toda la población: $\mathbb{E}[Y(1) - Y(0)]$.

**ATT (*Average Treatment Effect on the Treated*)**
: Efecto causal promedio entre las unidades que recibieron el tratamiento: $\mathbb{E}[Y(1) - Y(0) \mid T = 1]$.

**CATE (*Conditional Average Treatment Effect*)**
: Efecto causal promedio condicional a las covariables $X = x$: $\tau(x) = \mathbb{E}[Y(1) - Y(0) \mid X = x]$.

**Confusor (*confounder*)**
: Variable $X$ que afecta simultáneamente al tratamiento $T$ y al resultado $Y$, generando una correlación espuria si no se controla.

**Cross-fitting**
: Esquema de partición de datos (*K-fold*) en el que las funciones de molestia se ajustan en un subconjunto de pliegues y los residuos se evalúan fuera de muestra para evitar sesgos de sobreajuste.

**DAG (*Directed Acyclic Graph*)**
: Grafo dirigido sin ciclos utilizado para codificar supuestos causales sobre las relaciones entre variables.

**Propensity score**
: Probabilidad condicional de recibir el tratamiento dadas las covariables: $e(x) = P(T = 1 \mid X = x)$.

**SUTVA (*Stable Unit Treatment Value Assumption*)**
: Supuesto que establece la ausencia de interferencia entre unidades y la consistencia del tratamiento (no existen versiones ocultas).
