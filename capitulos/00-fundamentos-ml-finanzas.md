---
title: Capítulo 0. Fundamentos de Machine Learning en Finanzas
short_title: "0. Fundamentos de ML en Finanzas"
---

# Capítulo 0. Fundamentos de Machine Learning en Finanzas

## Conocimientos previos

- **Indispensables**: probabilidad, estadística inferencial, regresión lineal y Python básico.
- **Recomendables**: Git y teoría financiera introductoria.
- **Se desarrollan aquí**: flujo de trabajo de *machine learning* (ML) en finanzas y criterios de validación.

---

## Introducción

El objetivo de este capítulo es mostrar **por qué aplicar *machine learning* en finanzas es distinto** de hacerlo en dominios clásicos como visión por computadora, procesamiento de lenguaje natural o predicción de demanda industrial. Los algoritmos pueden ser los mismos, pero las propiedades de los datos financieros, el entorno estratégico y el costo de los errores exigen una disciplina metodológica específica {cite}`lopezdeprado2018advances,dixon2020machine,kelly2023financial`.

### Tipos de preguntas: describir, predecir y causar

Antes de elegir un algoritmo, conviene distinguir qué tipo de pregunta estamos respondiendo:

| Tipo de pregunta | Qué busca responder | Ejemplo en finanzas |
| :--- | :--- | :--- |
| **Describir** | ¿Cómo se comporta o estructura la información histórica? | Agrupar emisoras por perfil de riesgo o identificar regímenes de volatilidad. |
| **Predecir** | ¿Qué valor probable tomará una variable bajo las condiciones actuales? | Estimar la probabilidad de incumplimiento (*default*) o el rendimiento esperado de un activo. |
| **Causar** | ¿Cómo cambiaría el resultado si intervenimos o modificamos una política? | Medir el efecto de subir una tasa de interés o cambiar un umbral de aprobación crediticia. |

Confundir estos niveles es una fuente frecuente de errores: un modelo excelente para **predecir** morosidad no indica por sí solo cuál es el impacto **causal** de modificar un límite de crédito.

### Particularidades de los datos financieros

Los datos financieros difieren de los conjuntos de datos *i.i.d.* (independientes e idénticamente distribuidos) que asume la teoría básica de ML:

- **Baja señal frente a ruido**: en mercados relativamente eficientes, la mayor parte de la variación de los rendimientos de corto plazo es impredecible; un $R^2$ fuera de muestra pequeño (pero estable) puede tener valor económico real.
- **No estacionariedad**: las distribuciones, correlaciones y relaciones entre variables cambian con el tiempo debido a variaciones macroeconómicas, regulatorias y tecnológicas (cambios de régimen).
- **Colas pesadas (*fat tails*)**: los eventos extremos (crisis, *shocks* de liquidez, saltos de precios) ocurren con mucha mayor frecuencia de lo que predice una distribución normal.
- **Desbalance de clases**: eventos críticos como incumplimientos crediticios, fraudes o caídas severas representan una fracción muy pequeña de las observaciones.

### Un ejemplo de resultado engañoso por mala validación

Supongamos que se entrena un clasificador para predecir si el rendimiento semanal de una acción será positivo usando indicadores técnicos y financieros calculados con datos diarios, y se evalúa con validación cruzada aleatoria (*k-fold* estándar) sobre 10 años de historia.

- El modelo reporta una precisión fuera de muestra de **72 %** y una estrategia simulada con razón de Sharpe cercana a **2.5**.
- ¿Por qué es engañoso? Porque la validación aleatoria mezcla observaciones del futuro en el conjunto de entrenamiento y no respeta el **solapamiento** entre etiquetas semanales construidas en días consecutivos. En producción, el modelo no solo falla en mantener ese desempeño: en la práctica suele perder dinero una vez descontados los costos de transacción.

:::{warning}
En series financieras, un desempeño fuera de muestra «demasiado bueno» casi siempre apunta primero a **fuga de información (*data leakage*)**, sesgo de supervivencia o sobreajuste en la selección de estrategias, antes que a un descubrimiento genuino de alfa.
:::

### Mapa del libro

- **Capítulo 0 (este capítulo)**: bases de flujo de trabajo, datos financieros, validación temporal, *backtesting*, gobierno y reproducibilidad.
- **Capítulo 1 — Introducción**: transición formal de la predicción hacia la inferencia causal.
- **Capítulo 2 — Fundamentos causales**: resultados potenciales, estimandos (`ATE`, `ATT`, `CATE`), supuestos de identificación y diagramas causales (DAGs).
- **Capítulo 3 — Métodos de ML causal**: *meta-learners* (`S-`, `T-`, `X-learner`) y *Double/Debiased Machine Learning* (DML).
- **Capítulo 4 — Ejemplo práctico**: simulación reproducible en Python comparando un estimador ingenuo, un *T-learner* y DML.
- **Apéndice — Glosario**: definiciones y notación clave.

---

## Temario

### 1. Ciclo de un proyecto

Un proyecto de ML en finanzas no termina cuando se obtiene una buena métrica en un notebook; debe pensarse como un ciclo continuo:

```{mermaid}
flowchart LR
    A["1. Problema"] --> B["2. Datos"]
    B --> C["3. Modelo"]
    C --> D["4. Evaluación"]
    D --> E["5. Decisión"]
    E --> F["6. Monitoreo"]
    F -.->|"Deriva o cambios de régimen"| A
```

1. **Problema**: traducir el objetivo económico o financiero en una variable objetivo, un horizonte temporal y una métrica alineada con la decisión.
2. **Datos**: recolectar, limpiar, alinear marcas de tiempo y verificar disponibilidad real (*point-in-time*).
3. **Modelo**: iniciar con una referencia simple (*baseline*, p. ej., regresión lineal o regularizada) antes de escalar a modelos más complejos {cite}`kelly2023financial`.
4. **Evaluación**: medir desempeño estadístico y económico fuera de muestra respetando la estructura temporal.
5. **Decisión**: convertir predicciones en acciones (asignación de portafolio, fijación de precios, aprobación o rechazo) considerando restricciones, liquidez y apetito de riesgo.
6. **Monitoreo**: vigilar la estabilidad de las distribuciones de entrada (*data drift*), la degradación del desempeño y posibles cambios estructurales para recalibrar o retirar el modelo.

### 2. Datos financieros

La calidad y el momento exacto en que se conoce cada dato determinan la validez de cualquier modelo financiero:

- **Fuentes**: datos de mercado (precios, volumen, libro de órdenes), estados financieros y fundamentales, indicadores macroeconómicos, registros internos (crédito, transacciones) y datos alternativos (texto, noticias, sentimiento).
- **Frecuencias**: desde milisegundos (alta frecuencia) hasta diaria, semanal, mensual o trimestral; mezclar frecuencias exige cuidado para no introducir anticipación (*look-ahead*).
- **Revisiones y disponibilidad en tiempo real (*point-in-time*)**: muchas cifras macroeconómicas y contables se publican con rezago y se revisan posteriormente. Un modelo entrenado con datos revisados en lugar de los disponibles en la fecha histórica de decisión sobreestimará su desempeño real.
- **Sesgos comunes**:
  - *Sesgo de supervivencia*: excluir empresas quebradas, fusionadas o deslistadas.
  - *Sesgo de selección*: restringir el universo de estudio a activos que ganaron notoriedad posteriormente.
  - *Sesgo de anticipación (look-ahead bias)*: usar en el instante $t$ información que solo se conoció en $t + k$.

### 3. Sesgo y varianza, sobreajuste y función de pérdida

Bajo pérdida cuadrática, el error esperado de predicción fuera de muestra se descompone en tres términos:

$$
\mathbb{E}\left[(y - \hat{f}(x))^2\right] = \underbrace{\operatorname{Sesgo}[\hat{f}(x)]^2}_{\text{subajuste}} + \underbrace{\operatorname{Var}[\hat{f}(x)]}_{\text{sensibilidad a la muestra}} + \underbrace{\sigma^2}_{\text{ruido irreducible}}
$$

- **Sesgo alto (*underfitting*)**: el modelo es demasiado simple para capturar la señal relevante.
- **Varianza alta (*overfitting*)**: el modelo memoriza el ruido de la muestra de entrenamiento —un riesgo especialmente agudo en finanzas por la baja relación señal-ruido.
- **Función de pérdida**: debe reflejar el costo asimétrico de las decisiones financieras. Por ejemplo, el error cuadrático medio (`MSE`) penaliza por igual sobreestimar y subestimar, mientras que en riesgo de crédito un falso negativo (aprobar a quien incumple) suele costar mucho más que un falso positivo (rechazar a un buen pagador).

### 4. Validación

En datos financieros con dependencia temporal, la partición aleatoria clásica no es válida. El diseño de validación debe imitar fielmente cómo operará el modelo en el futuro {cite}`lopezdeprado2018advances`.

- **Entrenamiento, validación y prueba**:
  - *Entrenamiento*: ajusta los parámetros internos del modelo.
  - *Validación*: selecciona hiperparámetros, características y arquitectura.
  - *Prueba (hold-out final)*: se consulta **una sola vez** al final para reportar el desempeño esperado; reutilizarla la convierte en validación.
- **Validación temporal (*walk-forward* / ventanas expansivas o móviles)**: el entrenamiento siempre precede temporalmente a la validación.
- **Purga y embargo** {cite}`lopezdeprado2018advances`:
  - *Purga (purging)*: elimina del entrenamiento aquellas observaciones cuyo horizonte de etiqueta se solapa con el intervalo de prueba.
  - *Embargo*: descarta un margen de observaciones inmediatamente posterior al periodo de prueba para evitar fuga por autocorrelación serial en los predictores.

```{mermaid}
flowchart LR
    T1["Entrenamiento pasado"] --> P1["Purga"]
    P1 --> V["Conjunto de prueba"]
    V --> E["Embargo"]
    E --> T2["Entrenamiento futuro (solo CV purgada)"]
```

- **Fuga de información (*data leakage*)**: ocurre no solo al mezclar fechas, sino también al ajustar transformaciones globales (escalado, imputación, PCA o selección de variables) **antes** de dividir los datos. Todo preprocesamiento debe integrarse dentro de un *pipeline* ajustado únicamente con la muestra de entrenamiento.

### 5. Backtesting y pruebas múltiples

Un *backtest* simula cómo habría funcionado una regla de decisión o estrategia de inversión usando información histórica, pero **un buen *backtest* es una condición necesaria, no suficiente**, para aprobar una estrategia {cite}`lopezdeprado2018advances`.

- **Costos de transacción y fricciones**: comisiones, *bid-ask spread*, deslizamiento (*slippage*), impacto de mercado, costos de financiamiento y restricciones de venta en corto o liquidez pueden anular completamente los rendimientos brutos de modelos con alta rotación.
- **Sobreajuste de estrategias y pruebas múltiples**: si se prueban cientos de combinaciones de variables, hiperparámetros o reglas, es estadísticamente probable encontrar una que luzca excepcional por puro azar (*p-hacking*). Por ello conviene:
  - Registrar cuántas pruebas o variantes se exploraron.
  - Usar métricas ajustadas por selección múltiple (como el *Deflated Sharpe Ratio* o la probabilidad de sobreajuste de *backtest*) {cite}`lopezdeprado2018advances`.
  - Contrastar el desempeño con fundamentos económicos y pruebas de sensibilidad.

### 6. Interpretabilidad, equidad, privacidad y riesgo de modelo

En entornos regulados como banca, seguros y gestión de activos, el desempeño predictivo no basta por sí solo:

- **Interpretabilidad**: comprender qué variables impulsan las decisiones mediante coeficientes, importancia de variables, gráficos de dependencia parcial o valores SHAP permite detectar relaciones espurias y explicar resultados a comités y reguladores.
- **Equidad (*fairness*)**: en otorgamiento de crédito, seguros o cobranza, es necesario evaluar si el modelo reproduce sesgos históricos o genera impactos desproporcionados sobre grupos protegidos.
- **Privacidad**: proteger datos personales y financieros mediante anonimización, minimización de datos, controles de acceso y cumplimiento normativo.
- **Riesgo de modelo**: reconocer la posibilidad de pérdidas financieras, legales o reputacionales derivadas de errores en el diseño, los datos, la implementación o el uso fuera de alcance del modelo. Esto requiere documentación formal, validación independiente, límites operativos y planes de contingencia.

### 7. Reproducibilidad

Un análisis financiero riguroso debe poder reconstruirse exactamente en otra máquina o meses después de haber sido presentado:

- **Entornos controlados**: aislar dependencias con entornos virtuales (`venv`, `conda` o `uv`) y registrar versiones exactas en archivos como `requirements.txt`, `pyproject.toml` o `environment.yml`.
- **Semillas aleatorias**: fijar explícitamente la semilla (`seed` / `random_state`) en simulaciones, particiones de datos y algoritmos estocásticos.
- **Versiones de datos**: conservar identificadores, fechas de extracción y sumas de verificación (*hashes*) para saber con precisión qué corte histórico generó cada resultado.
- **Git y GitHub**: versionar código, notebooks limpios, configuración del libro y flujos de integración continua (como GitHub Actions), documentando cambios mediante *commits* claros y revisiones de código.

---

## Referencias base

- López de Prado, M. (2018). *Advances in Financial Machine Learning*. John Wiley & Sons {cite}`lopezdeprado2018advances`.
- Dixon, M. F., Halperin, I., & Bilokon, P. (2020). *Machine Learning in Finance: From Theory to Practice*. Springer {cite}`dixon2020machine`.
- Kelly, B. T., & Xiu, D. (2023). Financial Machine Learning. *Foundations and Trends in Finance*, 13(3–4), 205–363 {cite}`kelly2023financial`.
