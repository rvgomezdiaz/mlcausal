---
title: Capítulo 0. Fundamentos de Machine Learning en Finanzas
short_title: "0. Fundamentos de ML en Finanzas"
---

# Capítulo 0. Fundamentos de Machine Learning en Finanzas

## ¿Qué es el Machine Learning?

El **Machine Learning** (ML, o aprendizaje automático) es una rama de la inteligencia artificial dedicada al desarrollo de algoritmos capaces de **aprender patrones directamente a partir de los datos**, sin necesidad de programar manualmente cada regla de decisión {cite}`hastie2009elements`. En lugar de especificar de antemano una fórmula rígida para resolver un problema, un modelo de ML analiza ejemplos históricos, identifica relaciones subyacentes y utiliza ese conocimiento para realizar estimaciones, clasificaciones o decisiones ante información nueva.

En contraste con la programación tradicional —donde el analista define reglas y obtiene resultados a partir de los datos—, en el aprendizaje automático se proporcionan datos y ejemplos de resultados (o estructura) para que el algoritmo descubra el modelo matemático que mejor los vincula.

De manera general, el ML suele organizarse en tres grandes paradigmas {cite}`hastie2009elements,sutton2018reinforcement`:

| Paradigma | Cómo aprende | Objetivo principal |
| :--- | :--- | :--- |
| **Aprendizaje supervisado** | A partir de ejemplos etiquetados (entradas y resultados conocidos). | Predecir valores continuos (regresión) o asignar categorías (clasificación). |
| **Aprendizaje no supervisado** | A partir de datos sin etiquetas previas. | Descubrir estructuras ocultas, agrupaciones, factores comunes o anomalías. |
| **Aprendizaje por refuerzo** | Mediante interacción secuencial con un entorno y señales de recompensa o penalización. | Aprender políticas óptimas de decisión a lo largo del tiempo. |

```{mermaid}
flowchart LR
    D["Datos financieros"] --> M["Algoritmo de Machine Learning"]
    M --> P["Patrones aprendidos"]
    P --> R["Predicciones, clasificaciones y decisiones"]
```

---

## ¿Cómo se usa el Machine Learning en las finanzas?

Las finanzas generan y consumen volúmenes masivos de información: precios de mercado, libros de órdenes, estados financieros, historiales de pagos, transacciones electrónicas, reportes regulatorios, noticias e indicadores macroeconómicos. El ML se utiliza en el sector financiero aprovechando esa riqueza de datos de distintas formas {cite}`lopezdeprado2018advances,dixon2020machine,kelly2023financial`:

1. **Captura de relaciones no lineales y de alta dimensión**: los mercados y el comportamiento de clientes e instituciones rara vez responden a ecuaciones lineales simples. Métodos como bosques aleatorios, *gradient boosting* y redes neuronales modelan interacciones complejas entre decenas o cientos de variables simultáneamente {cite}`gu2020empirical`.
2. **Integración de datos estructurados y no estructurados**: además de tablas numéricas y series de tiempo, el ML procesa texto (noticias, informes anuales, llamadas de resultados, comunicados de bancos centrales), redes de relaciones y patrones transaccionales {cite}`loughran2011liability,gentzkow2019text`.
3. **Automatización y operación a gran escala**: permite evaluar miles de activos, solicitudes de crédito o millones de operaciones de pago en milisegundos, algo imposible con análisis exclusivamente manual {cite}`khandani2010consumer,ngai2011application`.
4. **Estimación de riesgos y probabilidades**: transforma datos históricos en estimaciones dinámicas de volatilidad, probabilidad de incumplimiento, severidad de pérdida y riesgo de fraude {cite}`khandani2010consumer,wuthrich2023statistical`.
5. **Toma de decisiones secuenciales**: mediante aprendizaje por refuerzo y optimización basada en datos, apoya decisiones dinámicas como ejecución de órdenes, rebalanceo de carteras o cobertura de posiciones {cite}`sutton2018reinforcement,dixon2020machine,buehler2019deep`.

---

## ¿Por qué es importante revolucionar las finanzas con Machine Learning?

Durante décadas, buena parte de la teoría y la práctica financiera se ha apoyado en modelos lineales, supuestos de normalidad y relaciones estables entre pocas variables. Aunque estos modelos aportaron bases fundamentales y siguen siendo útiles como referencia, **la complejidad real de los sistemas financieros contemporáneos los ha rebasado**.

Revolucionar las finanzas mediante Machine Learning resulta clave por varias razones:

- **Superar los supuestos simplistas**: los mercados reales exhiben cambios de régimen, interdependencias no lineales, asimetrías y eventos extremos. El ML permite descubrir relaciones que los enfoques clásicos pasan por alto, ampliando la frontera de lo que es posible modelar {cite}`gu2020empirical,kelly2023financial`.
- **Mejor asignación del capital y del riesgo**: pronósticos más precisos y modelos de riesgo más sensibles permiten asignar créditos, fijar precios y construir portafolios de forma más eficiente, reduciendo pérdidas inesperadas y mejorando el rendimiento ajustado por riesgo {cite}`khandani2010consumer,lopezdeprado2016building`.
- **Resiliencia frente a fraude y crisis**: la capacidad de detectar patrones inusuales en tiempo real fortalece la estabilidad operativa de bancos, aseguradoras, fondos y plataformas de pago {cite}`ngai2011application`.
- **Mayor inclusión financiera**: al incorporar fuentes alternativas de información y detectar patrones más finos de capacidad de pago, el ML facilita evaluar a personas y pequeñas empresas que carecen de historial crediticio tradicional {cite}`berg2020rise`.
- **Transformación de la investigación y la práctica profesional**: incorporar ML cambia la manera en que se formulan hipótesis, se prueban teorías económicas y se toman decisiones institucionales, impulsando un salto desde el análisis descriptivo y estático hacia sistemas adaptativos basados en evidencia {cite}`lopezdeprado2018advances,kelly2023financial`.

En síntesis, el ML no busca únicamente «automatizar lo que ya se hacía más rápido», sino **replantear las herramientas con las que comprendemos, medimos y gestionamos el riesgo y el valor en las finanzas**.

---

## Ejemplos de aplicaciones de Machine Learning en finanzas

El uso de Machine Learning en finanzas ha pasado de la exploración académica a aplicaciones operativas en bancos, fondos de inversión, aseguradoras, fintechs y organismos reguladores. A continuación se describen con mayor detalle algunas de las áreas donde esta transformación es más visible.

### Valuación empírica de activos y predicción de rendimientos

En la investigación y en la gestión cuantitativa de inversiones, el ML se utiliza para estimar rendimientos esperados y primas de riesgo combinando decenas o cientos de características de empresas (tamaño, valoración, rentabilidad, impulso, liquidez) con variables macroeconómicas. Mientras que los modelos factoriales tradicionales suelen imponer relaciones lineales entre unas cuantas variables, algoritmos como la regresión penalizada (*LASSO*, *Ridge*, *Elastic Net*), los árboles de decisión, *gradient boosting* y las redes neuronales permiten capturar efectos no lineales e interacciones complejas entre características de las firmas y condiciones agregadas de la economía. En la práctica, estos modelos producen pronósticos más precisos que las especificaciones lineales clásicas y ayudan a identificar qué factores y regímenes explican realmente la variación de los rendimientos entre activos {cite}`gu2020empirical,kelly2023financial`.

### Riesgo de crédito y *credit scoring*

Las instituciones bancarias y las fintechs emplean modelos supervisados —principalmente árboles potenciados (*gradient boosting*), bosques aleatorios y redes neuronales— para estimar probabilidades de incumplimiento, anticipar deterioros en carteras y fijar límites de crédito o tasas de interés ajustadas al riesgo. En lugar de depender únicamente de reglas rígidas o puntuaciones estáticas de buró, estos sistemas integran historiales de pago, saldos, frecuencia y tipo de consumo, estacionalidad de ingresos y cambios recientes en el comportamiento financiero del solicitante {cite}`khandani2010consumer`. En segmentos con poca o nula historia crediticia formal, también se han incorporado variables alternativas y huellas digitales simples (por ejemplo, patrones de uso de dispositivos o canales digitales), lo que permite ampliar la evaluación de solvencia y mejorar la inclusión financiera sin sacrificar disciplina de riesgo {cite}`berg2020rise`.

### Detección de fraude y prevención de lavado de dinero (PLD/AML)

En pagos con tarjeta, banca digital y transferencias internacionales, millones de operaciones deben verificarse en fracciones de segundo. Los enfoques basados en reglas manuales generan demasiadas falsas alarmas y suelen quedarse atrás frente a esquemas nuevos de fraude. Actualmente se combinan clasificadores supervisados entrenados con fraudes confirmados, modelos no supervisados de detección de anomalías (capaces de señalar comportamientos atípicos respecto al perfil habitual de cada usuario) y análisis sobre grafos que revelan redes de cuentas vinculadas, transferencias circulares o fraccionamiento de montos (*structuring*). Esta combinación permite bloquear operaciones sospechosas en tiempo real y priorizar con mayor eficacia las alertas que revisan los equipos de cumplimiento {cite}`ngai2011application`.

### Gestión de portafolios y *trading* algorítmico

En la construcción y ejecución de carteras, el ML se aplica en varias etapas del proceso de inversión. Para la generación de señales, combina información de precios, volúmenes, libro de órdenes y datos fundamentales con el fin de detectar patrones de oferta, demanda y liquidez. Para la asignación de activos, técnicas de aprendizaje no supervisado y agrupamiento jerárquico —como *Hierarchical Risk Parity*— permiten organizar los activos según su estructura de correlación y construir portafolios diversificados menos sensibles a errores de estimación e inversión de matrices de covarianza {cite}`lopezdeprado2016building,lopezdeprado2018advances`. En la etapa de ejecución, algoritmos de aprendizaje por refuerzo aprenden cómo dividir y programar órdenes grandes en el mercado para minimizar costos de transacción y el impacto sobre el precio {cite}`dixon2020machine`.

### Procesamiento de lenguaje natural (NLP) financiero

Una parte sustancial de la información relevante para los mercados no viene en tablas numéricas, sino en texto: reportes anuales y trimestrales (*10-K* y *10-Q*), comunicados de prensa, transcripciones de conferencias de resultados, minutas de bancos centrales y notas regulatorias. Mediante diccionarios especializados para lenguaje financiero, representaciones vectoriales y modelos de lenguaje, hoy es posible transformar grandes volúmenes de documentos en indicadores cuantitativos de sentimiento, tono directivo, incertidumbre económica, menciones de riesgos específicos (liquidez, litigios, cadenas de suministro) y orientación de la política monetaria {cite}`loughran2011liability,gentzkow2019text`. Estas señales textuales alimentan tanto estrategias de inversión como sistemas de monitoreo de riesgo crediticio y reputacional.

### Derivados y gestión de riesgo de mercado

En mesas de derivados y áreas de tesorería, el ML apoya tanto la valuación computacional como la cobertura dinámica. Cuando los modelos clásicos de valoración resultan lentos o exigen simulaciones numéricas costosas, las redes neuronales se entrenan como aproximadores rápidos para recalibrar precios y sensibilidades (*griegas*) o reconstruir superficies de volatilidad implícita. Más allá de la valuación, el enfoque de *deep hedging* utiliza redes neuronales y optimización estocástica para aprender directamente estrategias de cobertura en mercados incompletos con costos de transacción, restricciones de liquidez y dinámicas reales de precios, superando el marco idealizado sin fricciones de Black-Scholes {cite}`buehler2019deep,dixon2020machine`.

### Seguros (*InsurTech*) y personalización de servicios financieros

En el sector asegurador, el aprendizaje estadístico y el ML se utilizan para modelar con mayor granularidad la frecuencia y severidad de siniestros, fijar primas diferenciadas, estimar reservas técnicas y detectar reclamaciones fraudulentas combinando datos de pólizas con información contextual o telemática {cite}`wuthrich2023statistical,ngai2011application`. De forma paralela, bancos, administradoras de activos y aseguradoras emplean modelos predictivos para estimar la probabilidad de abandono de clientes (*churn*), predecir necesidades futuras de liquidez o inversión y personalizar la oferta de productos, canales de atención y alertas financieras para cada perfil individual.

---

## Referencias

### Fundamentos de Machine Learning

- Hastie, T., Tibshirani, R., & Friedman, J. (2009). *The Elements of Statistical Learning: Data Mining, Inference, and Prediction* (2nd ed.). Springer. <https://doi.org/10.1007/978-0-387-84858-7> {cite}`hastie2009elements`
- Sutton, R. S., & Barto, A. G. (2018). *Reinforcement Learning: An Introduction* (2nd ed.). The MIT Press. {cite}`sutton2018reinforcement`

### Machine Learning en finanzas

- Dixon, M. F., Halperin, I., & Bilokon, P. (2020). *Machine Learning in Finance: From Theory to Practice*. Springer. {cite}`dixon2020machine`
- Kelly, B. T., & Xiu, D. (2023). Financial Machine Learning. *Foundations and Trends in Finance*, 13(3–4), 205–363. {cite}`kelly2023financial`
- López de Prado, M. (2018). *Advances in Financial Machine Learning*. John Wiley & Sons. {cite}`lopezdeprado2018advances`

### Aplicaciones financieras

- Berg, T., Burg, V., Gombović, A., & Puri, M. (2020). On the Rise of FinTechs: Credit Scoring Using Digital Footprints. *The Review of Financial Studies*, 33(7), 2845–2897. <https://doi.org/10.1093/rfs/hhz099> {cite}`berg2020rise`
- Buehler, H., Gonon, L., Teichmann, J., & Wood, B. (2019). Deep hedging. *Quantitative Finance*, 19(8), 1271–1291. <https://doi.org/10.1080/14697688.2019.1571683> {cite}`buehler2019deep`
- Gentzkow, M., Kelly, B., & Taddy, M. (2019). Text as Data. *Journal of Economic Literature*, 57(3), 535–574. <https://doi.org/10.1257/jel.20181020> {cite}`gentzkow2019text`
- Gu, S., Kelly, B., & Xiu, D. (2020). Empirical Asset Pricing via Machine Learning. *The Review of Financial Studies*, 33(5), 2223–2273. <https://doi.org/10.1093/rfs/hhaa009> {cite}`gu2020empirical`
- Khandani, A. E., Kim, A. J., & Lo, A. W. (2010). Consumer credit-risk models via machine-learning algorithms. *Journal of Banking & Finance*, 34(11), 2767–2787. <https://doi.org/10.1016/j.jbankfin.2010.06.001> {cite}`khandani2010consumer`
- López de Prado, M. (2016). Building Diversified Portfolios that Outperform Out-of-Sample. *The Journal of Portfolio Management*, 42(4), 59–69. <https://doi.org/10.3905/jpm.2016.42.4.059> {cite}`lopezdeprado2016building`
- Loughran, T., & McDonald, B. (2011). When Is a Liability Not a Liability? Textual Analysis, Dictionaries, and 10-Ks. *The Journal of Finance*, 66(1), 35–65. <https://doi.org/10.1111/j.1540-6261.2010.01625.x> {cite}`loughran2011liability`
- Ngai, E. W. T., Hu, Y., Wong, Y. H., Chen, Y., & Sun, X. (2011). The application of data mining techniques in financial fraud detection: A classification framework and an academic review of literature. *Decision Support Systems*, 50(3), 559–569. <https://doi.org/10.1016/j.dss.2010.08.006> {cite}`ngai2011application`
- Wüthrich, M. V., & Merz, M. (2023). *Statistical Foundations of Actuarial Learning and its Applications*. Springer. <https://doi.org/10.1007/978-3-031-12409-9> {cite}`wuthrich2023statistical`
