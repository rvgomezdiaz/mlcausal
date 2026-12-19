---
title: Métodos de ML causal
---

# Métodos de ML causal

Cuando los supuestos de identificación se cumplen, podemos combinar modelos flexibles de *machine learning* con estimadores causales diseñados para estimar tanto el `ATE` como el `CATE`.

## Meta-learners para efectos heterogéneos

Los *meta-learners* permiten reutilizar casi cualquier algoritmo de aprendizaje supervisado (bosques aleatorios, *gradient boosting*, redes neuronales, etc.) para estimar $\tau(x) = \mathbb{E}[Y(1) - Y(0) \mid X = x]$ {cite}`kunzel2019metalearners`.

### S-learner (*Single learner*)
Ajusta un único modelo $\hat{\mu}(x, t) \approx \mathbb{E}[Y \mid X=x, T=t]$ incluyendo el tratamiento como una característica más:

$$\hat{\tau}_S(x) = \hat{\mu}(x, 1) - \hat{\mu}(x, 0)$$

- **Ventaja**: simple y aprovecha toda la muestra en un solo ajuste.
- **Limitación**: con regularización fuerte o muchos predictores, el modelo puede ignorar la variable $T$ y sesgar $\hat{\tau}(x)$ hacia cero.

### T-learner (*Two learners*)
Ajusta dos modelos separados: $\hat{\mu}_1(x)$ en los tratados y $\hat{\mu}_0(x)$ en los controles:

$$\hat{\tau}_T(x) = \hat{\mu}_1(x) - \hat{\mu}_0(x)$$

- **Ventaja**: evita que el efecto del tratamiento quede absorbido por la regularización de un solo modelo.
- **Limitación**: cuando un grupo es mucho más pequeño que el otro, el modelo de ese grupo tiene mayor varianza.

### X-learner
Extiende al *T-learner* imputando efectos individuales por grupo y combinando las dos estimaciones ponderadas por el *propensity score* $\hat{e}(x)$. Suele funcionar muy bien cuando hay **desbalance fuerte** entre tratados y controles {cite}`kunzel2019metalearners`.

## Double / Debiased Machine Learning (DML)

El marco DML {cite}`chernozhukov2018double` está diseñado para obtener estimaciones insesgadas e intervalos de confianza válidos del efecto promedio $\theta$ en modelos parcialmente lineales:

$$Y = \theta T + g(X) + \varepsilon, \qquad T = m(X) + \eta$$

El procedimiento clásico (*partialling-out* / Robinson) consta de tres pasos usando **cross-fitting** (*K-fold*) para evitar sesgo por sobreajuste:

1. Predecir $\hat{m}(X_i) = \mathbb{E}[T_i \mid X_i]$ fuera de muestra y obtener el residuo $\tilde{T}_i = T_i - \hat{m}(X_i)$.
2. Predecir $\hat{\ell}(X_i) = \mathbb{E}[Y_i \mid X_i]$ fuera de muestra y obtener el residuo $\tilde{Y}_i = Y_i - \hat{\ell}(X_i)$.
3. Estimar $\hat{\theta}$ mediante regresión lineal sin intercepto de $\tilde{Y}$ sobre $\tilde{T}$:

$$\hat{\theta}_{\text{DML}} = \frac{\sum_{i=1}^{n} \tilde{T}_i \tilde{Y}_i}{\sum_{i=1}^{n} \tilde{T}_i^2}$$

## Comparativa rápida

| Método | Objetivo principal | Fortalezas | Cuándo tener cuidado |
| :--- | :--- | :--- | :--- |
| **S-learner** | `CATE` | Muy simple de implementar | Puede subestimar el efecto con regularización |
| **T-learner** | `CATE` | Flexible para formas distintas entre grupos | Sufre con grupos desbalanceados |
| **X-learner** | `CATE` | Robusto ante desbalance entre $T=1$ y $T=0$ | Requiere estimar el *propensity score* |
| **DML** | `ATE` / efecto estructural | Reduce sesgo de regularización; inferencia válida | Sensible a violaciones de ignorabilidad o solapamiento |

:::{note}
Para proyectos en producción o investigación aplicada, además de implementaciones propias con `scikit-learn` (como en el siguiente capítulo), conviene explorar librerías especializadas como `econml`, `causalml` y `DoWhy`.
:::
