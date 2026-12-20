<!-- Ruta en el repositorio: prefacio.md -->

(prefacio)=
# Prefacio

## ¿Qué es el *machine learning*?

El *machine learning* (ML), o aprendizaje automático, es la rama de la computación y la estadística que estudia algoritmos capaces de mejorar su desempeño en una tarea a partir de datos, sin que alguien tenga que escribir de antemano cada regla de decisión. El término se remonta a Samuel (1959), quien lo usó para describir un programa que aprendía a jugar damas mediante la práctica. Una definición que sigue siendo útil es la de Mitchell (1997): un programa aprende de la experiencia respecto de una clase de tareas cuando su desempeño en ellas, medido con un criterio explícito, mejora conforme acumula esa experiencia.

La diferencia con la práctica econométrica tradicional es de énfasis más que de fondo. Breiman (2001a) la describió como el contraste entre dos culturas. En la primera se postula un modelo del proceso que generó los datos y se interpretan sus parámetros; en la segunda se trata el proceso como una caja negra y se busca el algoritmo que mejor predice. La economía se formó en la primera cultura, mientras que el ML nació en la segunda. Por eso el ML evalúa a los modelos con datos que no se usaron para estimarlos (la división de muestra y la validación cruzada) y controla la complejidad con regularización: un modelo que se ajusta de manera perfecta a la muestra suele predecir mal fuera de ella, y la tarea central es lograr que *generalice*.

Los problemas de ML suelen agruparse en tres paradigmas:

- **Aprendizaje supervisado.** Se dispone de una variable objetivo observada y se aprende a predecirla a partir de otras variables. Si la variable es continua (el rendimiento de un activo) se habla de regre sión; si es una categoría (incumplimiento o no) se habla de clasificación.
- **Aprendizaje no supervisado.** No hay variable objetivo; se busca estructura en los datos, como grupos de clientes parecidos o pocos factores que resumen muchas series.
- **Aprendizaje por refuerzo.** Un agente aprende una política de decisiones mediante la interacción con un entorno, maximizando una recompensa acumulada.

Conviene fijar desde ahora una idea que recorrerá todo el libro: predecir bien lo que ocurre no es lo mismo que saber qué ocurriría si se interviene. El ML fue diseñado, en lo esencial, para lo primero.

## ¿Cuáles son los modelos más utilizados en ML?

No existe un modelo que sea el mejor en todos los problemas. La elección depende de la cantidad y la estructura de los datos, de la interpretabilidad que se necesite y del costo de equivocarse. La siguiente tabla resume las familias que el lector encontrará con más frecuencia, tanto en la literatura como en la práctica financiera.

| Familia | Modelos representativos | Idea central | Ejemplo en finanzas |
|---|---|---|---|
| Modelos lineales regularizados | Regresión lineal y logística, Ridge, Lasso, red elástica | Regresión con una penalización que limita la complejidad (Hoerl y Kennard, 1970; Tibshirani, 1996) | Predecir morosidad con muchas variables del solicitante |
| Árboles y ensambles | Árboles de decisión, bosques aleatorios, boosting de gradiente | Particiones sucesivas del espacio de variables; se promedian o suman muchos árboles (Breiman, 2001b; Friedman, 2001) | Calificación crediticia, detección de fraude |
| Máquinas de vectores de soporte | SVM | Frontera de decisión con margen máximo (Cortes y Vapnik, 1995) | Clasificación de quiebras empresariales |
| Redes neuronales y aprendizaje profundo | Perceptrón multicapa, redes recurrentes, convolucionales, *transformers* | Composición de transformaciones no lineales aprendidas de los datos (Rumelhart et al., 1986; LeCun et al., 2015) | Pronóstico de rendimientos, lectura de texto financiero |
| Métodos no supervisados | *k*-medias, agrupamiento jerárquico, componentes principales, modelos de tópicos | Descubrir estructura sin variable objetivo (Blei et al., 2003) | Segmentación de clientes, factores de riesgo, temas en reportes |
| Aprendizaje por refuerzo | *Q-learning*, métodos de política | Aprender una política que maximiza la recompensa acumulada (Sutton y Barto, 2018) | Ejecución óptima de órdenes, asignación dinámica de cartera |
| Modelos de lenguaje de gran escala | LLM | Redes profundas preentrenadas con grandes volúmenes de texto | Lectura de reportes, comunicados y noticias |

Dos observaciones ayudan a no perderse. La primera es que las familias no están tan separadas como parecen: el Lasso es una regresión lineal con penalización, y un bosque aleatorio es un promedio de modelos simples. El ML hereda mucho de la regresión. La segunda es que, en datos tabulares como los que predominan en finanzas (variables de clientes, de empresas, de mercado), los ensambles de árboles suelen competir muy bien con las redes profundas (Grinsztajn et al., 2022), que destacan sobre todo en imágenes, audio y lenguaje.

## ¿Cómo se ha ido integrando el ML a las finanzas?

La relación es más antigua de lo que suele pensarse. Mucho antes de que se hablara de aprendizaje automático, el sector financiero ya clasificaba con métodos estadísticos: Altman (1968) empleó análisis discriminante para predecir quiebras corporativas, y la calificación estadística del crédito se extendió en la banca durante la segunda mitad del siglo XX.

En los años noventa llegaron las redes neuronales. Hutchinson et al. (1994) mostraron que una red podía aprender a valuar y cubrir derivados sin que se le impusiera la fórmula de valuación, y Altman et al. (1994) compararon redes neuronales con el análisis discriminante para diagnosticar dificultades financieras de las empresas. El entusiasmo fue real, pero limitado por la escasez de datos y de capacidad de cómputo.

La década de 2010 cambió ese panorama: más datos, cómputo más barato y algoritmos eficaces como los bosques y el boosting. Los economistas lo notaron pronto, como muestran las revisiones de Varian (2014), Mullainathan y Spiess (2017) y Athey e Imbens (2019). En finanzas, Gu et al. (2020) compararon de manera sistemática métodos de ML para predecir los rendimientos de las acciones y encontraron que los que capturan no linealidades e interacciones, como los árboles y las redes neuronales, superaron a los métodos lineales. En el crédito, Fuster et al. (2022) documentaron que el ML mejora la predicción del incumplimiento, pero con efectos distributivos desiguales entre grupos de acreditados, y Bartlett et al. (2022) estudiaron la discriminación en el crédito de las empresas *fintech*.

Otras líneas se desarrollaron en paralelo. El texto se volvió un dato: desde los diccionarios de lenguaje financiero de Loughran y McDonald (2011) hasta los métodos que revisan Gentzkow et al. (2019), y hoy hasta los modelos de lenguaje de gran escala. El aprendizaje por refuerzo llegó al *trading* (Moody y Saffell, 2001) y a la cobertura de derivados con redes profundas (Buehler et al., 2019). Y la práctica profesional produjo sus propios manuales, como el de López de Prado (2018).

La integración ha traído también advertencias. Welch y Goyal (2008) mostraron que muchos predictores del rendimiento de mercado funcionan mal fuera de muestra, y Harvey et al. (2016) advirtieron que la proliferación de factores publicados obliga a exigir un estándar estadístico mucho más alto. Kleinberg et al. (2015) hicieron una distinción que es la semilla de este libro: algunos problemas de decisión son problemas de predicción y otros son problemas de causalidad. El ML se ha integrado a las finanzas casi siempre como una máquina de predicción. Para las preguntas del segundo tipo hace falta otra cosa.

## Las tres olas de la econometría y el lugar del ML

Un artículo reciente permite ubicar este libro en la historia de la econometría. Chen et al. (2026) analizan cerca de 9,000 artículos metodológicos publicados entre 1980 y 2020 en trece revistas de economía. Para ello combinan un modelo de lenguaje de gran escala, que identifica y alinea los conceptos de cada artículo, con un modelo de tópicos que recupera los temas de investigación. El propio método es un ejemplo de ML puesto al servicio de la economía. Su hallazgo central es que la investigación econométrica avanzó en tres olas que se superponen:

| Ola | Qué domina | Cifras principales del artículo |
|---|---|---|
| Primera: regresión lineal | Modelos de regresión y análisis de producción, demanda y eficiencia | La regresión lineal pasa de 18.7 % a 3.4 % del peso temático (1980–1984 vs. 2016–2020); producción, demanda y eficiencia, de 13.2 % a 4.2 % |
| Segunda: series de tiempo | Cointegración y VAR, raíces unitarias y quiebres estructurales, volatilidad condicional y memoria larga | Los tres temas alcanzan su máximo en 1997, 2001 y 2004; raíces unitarias llega a 10.6 % en 2001 |
| Tercera: inferencia causal | Identificación de efectos de tratamiento, inferencia robusta, datos de panel, econometría financiera de alta frecuencia | La identificación de efectos de tratamiento pasa de 3.6 % a 12.6 %, más que triplicando su peso, y es el tema más grande en 2016–2020 |

```{note}
El artículo mide la **investigación metodológica** publicada en revistas, no el uso de los métodos en la práctica. Que la regresión lineal pese menos como tema de investigación no significa que se use menos; significa que su teoría está consolidada y que se ha convertido en el lenguaje común sobre el que se construye lo demás. Tampoco el artículo analiza el ML como una ola propia: la conexión con el ML que se hace a continuación es una lectura de este libro.
```

**La primera ola es el lenguaje de base.** La regresión es la gramática con la que los economistas describen asociaciones entre variables, y es también la puerta de entrada al ML: los modelos lineales regularizados y buena parte de las ideas de validación nacen aquí. Por eso la Parte I de este libro retoma la probabilidad, la inferencia y la regresión antes de pasar a lo demás.

**La segunda ola es el territorio nativo de las finanzas.** La cointegración, las raíces unitarias y, sobre todo, la volatilidad condicional y la memoria larga son herramientas que las finanzas adoptaron como propias. El artículo añade un matiz revelador. El peso agregado del pronóstico de series de tiempo es prácticamente el mismo al inicio y al final de la muestra (8.0 % y 8.6 %), pero por dentro se reorganiza: los modelos de factores de alta dimensión pasan de 0.8 % a 3.8 %. Un tema que parece estable por fuera se transforma desde adentro hacia métodos que manejan muchas variables, que es precisamente el terreno del ML. Las series de tiempo describen y pronostican la dinámica de las variables financieras; la pregunta de qué pasaría si se interviene queda, en lo principal, abierta.

**La tercera ola es la pregunta por los efectos.** A partir de 2000 el centro de gravedad se desplaza hacia la identificación de efectos causales, en lo que suele llamarse la revolución de la credibilidad (Angrist y Pischke, 2010). El artículo documenta además que las revistas más selectivas del campo adoptaron este giro antes: en la serie suavizada, la identificación de efectos de tratamiento fue por primera vez el tema más grande en 1999 en las cinco revistas principales, y hasta 2013 en el conjunto de las trece. Y registra el crecimiento de la econometría de alta dimensión, cuyo problema central es la inferencia válida sobre parámetros causales y estructurales cuando hay muchas covariables o instrumentos (Belloni et al., 2014; Chernozhukov et al., 2015).

Ahí está el punto de encuentro. El ML y la inferencia causal, que durante años avanzaron por caminos separados, convergen en la frontera actual de la econometría: el aprendizaje automático se usa para estimar con más flexibilidad, controlar muchas variables y descubrir efectos heterogéneos, pero el diseño que permite interpretar esas estimaciones como causales sigue viniendo de la tercera ola (Chernozhukov et al., 2018). Esta convergencia es la que organiza el libro.

## Por qué este libro es importante

**Porque las decisiones financieras son, en el fondo, preguntas causales.** ¿Cambiar la tasa de interés reduce la morosidad? ¿Un programa de educación financiera aumenta el ahorro? ¿Una regulación modifica el otorgamiento de crédito? Un modelo que predice bien no contesta ninguna de ellas por sí solo, porque la predicción describe lo que ocurre en los datos tal como se generaron y la decisión exige conocer lo que ocurriría si se interviniera.

**Porque la formación suele dejar esa brecha abierta.** Con frecuencia el ML se aprende como una caja de herramientas de predicción y la econometría como una disciplina aparte. El estudiante domina un algoritmo de clasificación, pero no sabe cuándo su resultado puede leerse como un efecto, ni qué sesgos acechan cuando hay selección, confusión o supervivencia. Este libro integra ambas formaciones en un solo recorrido.

**Porque la propia disciplina se ha movido hacia ahí.** Como muestran Chen et al. (2026), la identificación de efectos causales es hoy el tema metodológico de mayor peso en la investigación econométrica, y su frontera incorpora el aprendizaje automático. Un texto de métodos para finanzas que ignorara esa dirección formaría a sus lectores para el pasado.

**Porque su tesis es una advertencia útil: el ML mejora la estimación, pero no sustituye al diseño de identificación.** Un algoritmo más potente no corrige un grupo de comparación mal elegido ni convierte una correlación en un efecto. El libro avanza por eso en un orden deliberado: primero las bases (Parte I), después el lenguaje y los métodos de la inferencia causal clásica, desde los resultados potenciales hasta las variables instrumentales, la regresión discontinua, las diferencias en diferencias y el control sintético (Parte II), y solo al final el ML causal, con estimación doblemente robusta, efectos heterogéneos y políticas personalizadas (Parte III). Cada parte cierra con una *Aplicación Financiera* construida como un cuaderno de Jupyter en el que el lector ve el código y sus resultados.

**Porque su relevancia práctica es amplia.** Quien otorga crédito necesita saber qué cambia al modificar las condiciones de una oferta; quien regula, si una norma logró su objetivo; quien diseña productos, qué segmentos responden a una intervención; quien investiga, cómo construir evidencia creíble. Hay además una razón de responsabilidad: las decisiones automatizadas tienen efectos distintos sobre distintos grupos (Fuster et al., 2022), y evaluarlos exige pensar en términos causales y no solo predictivos.

**Y porque está escrito en español, con código que se puede ejecutar.** Los textos de referencia de esta área están, en su mayoría, en inglés. Este libro busca que un estudiante o profesional de habla hispana pueda recorrer el camino completo, desde la probabilidad hasta el ML causal, con ejemplos financieros y resultados reproducibles.

## Una necesidad y una pasión

Este libro nació de una necesidad: volver la ciencia algo para todos. Como profesor e investigador, creo que las ideas más poderosas de la econometría y del aprendizaje automático no deberían quedarse en revistas especializadas, en libros escritos en otro idioma ni detrás de la puerta cerrada de un aula. Nació también de una pasión: la de llevar mi conocimiento a todos los espacios posibles, desde el salón de clases hasta la mesa de quien estudia por su cuenta.

Por eso este libro prefiere la intuición al formalismo, y el formalismo solo cuando aclara la idea. Por eso incluye código que corre y resultados a la vista, para que nadie tenga que creer en un método sin haberlo visto funcionar. Y por eso insiste en una pregunta sencilla que cualquier lector puede hacerse al cerrar un modelo: ¿estoy describiendo lo que ocurre, o estoy diciendo lo que pasaría si decidiera algo distinto? Si al terminar estas páginas el lector sabe distinguir una pregunta de la otra y tiene herramientas para contestar la segunda, el libro habrá cumplido su propósito.

*Raúl Vladimir Gómez Díaz*
*Guadalajara, Jalisco, diciembre de 2026*

## Referencias del prefacio

Altman, E. I. (1968). Financial ratios, discriminant analysis and the prediction of corporate bankruptcy. *The Journal of Finance, 23*(4), 589–609.

Altman, E. I., Marco, G. y Varetto, F. (1994). Corporate distress diagnosis: Comparisons using linear discriminant analysis and neural networks (the Italian experience). *Journal of Banking & Finance, 18*(3), 505–529.

Angrist, J. D. y Pischke, J.-S. (2010). The credibility revolution in empirical economics: How better research design is taking the con out of econometrics. *Journal of Economic Perspectives, 24*(2), 3–30.

Athey, S. e Imbens, G. W. (2019). Machine learning methods that economists should know about. *Annual Review of Economics, 11*, 685–725.

Bartlett, R., Morse, A., Stanton, R. y Wallace, N. (2022). Consumer-lending discrimination in the FinTech era. *Journal of Financial Economics, 143*(1), 30–56.

Belloni, A., Chernozhukov, V. y Hansen, C. (2014). High-dimensional methods and inference on structural and treatment effects. *Journal of Economic Perspectives, 28*(2), 29–50.

Blei, D. M., Ng, A. Y. y Jordan, M. I. (2003). Latent Dirichlet allocation. *Journal of Machine Learning Research, 3*, 993–1022.

Breiman, L. (2001a). Statistical modeling: The two cultures. *Statistical Science, 16*(3), 199–231.

Breiman, L. (2001b). Random forests. *Machine Learning, 45*(1), 5–32.

Buehler, H., Gonon, L., Teichmann, J. y Wood, B. (2019). Deep hedging. *Quantitative Finance, 19*(8), 1271–1291.

Chen, M., Li, T., Liu, H., Tang, T., Yang, K., Zhang, H., Zhang, Z. y Zhou, W. (2026). *The evolution of econometric methods: AI-augmented topic modeling*. arXiv:2612.08511 [econ.EM], versión 1.

Chernozhukov, V., Chetverikov, D., Demirer, M., Duflo, E., Hansen, C., Newey, W. y Robins, J. (2018). Double/debiased machine learning for treatment and structural parameters. *The Econometrics Journal, 21*(1), C1–C68.

Chernozhukov, V., Hansen, C. y Spindler, M. (2015). Valid post-selection and post-regularization inference: An elementary, general approach. *Annual Review of Economics, 7*, 649–688.

Cortes, C. y Vapnik, V. (1995). Support-vector networks. *Machine Learning, 20*(3), 273–297.

Friedman, J. H. (2001). Greedy function approximation: A gradient boosting machine. *The Annals of Statistics, 29*(5), 1189–1232.

Fuster, A., Goldsmith-Pinkham, P., Ramadorai, T. y Walther, A. (2022). Predictably unequal? The effects of machine learning on credit markets. *The Journal of Finance, 77*(1), 5–47.

Gentzkow, M., Kelly, B. y Taddy, M. (2019). Text as data. *Journal of Economic Literature, 57*(3), 535–574.

Grinsztajn, L., Oyallon, E. y Varoquaux, G. (2022). Why do tree-based models still outperform deep learning on typical tabular data? *Advances in Neural Information Processing Systems, 35* (Datasets and Benchmarks Track).

Gu, S., Kelly, B. y Xiu, D. (2020). Empirical asset pricing via machine learning. *The Review of Financial Studies, 33*(5), 2223–2273.

Harvey, C. R., Liu, Y. y Zhu, H. (2016). …and the cross-section of expected returns. *The Review of Financial Studies, 29*(1), 5–68.

Hoerl, A. E. y Kennard, R. W. (1970). Ridge regression: Biased estimation for nonorthogonal problems. *Technometrics, 12*(1), 55–67.

Hutchinson, J. M., Lo, A. W. y Poggio, T. (1994). A nonparametric approach to pricing and hedging derivative securities via learning networks. *The Journal of Finance, 49*(3), 851–889.

Kleinberg, J., Ludwig, J., Mullainathan, S. y Obermeyer, Z. (2015). Prediction policy problems. *American Economic Review: Papers & Proceedings, 105*(5), 491–495.

LeCun, Y., Bengio, Y. y Hinton, G. (2015). Deep learning. *Nature, 521*, 436–444.

López de Prado, M. (2018). *Advances in Financial Machine Learning*. Wiley.

Loughran, T. y McDonald, B. (2011). When is a liability not a liability? Textual analysis, dictionaries, and 10-Ks. *The Journal of Finance, 66*(1), 35–65.

Mitchell, T. M. (1997). *Machine Learning*. McGraw-Hill.

Moody, J. y Saffell, M. (2001). Learning to trade via direct reinforcement. *IEEE Transactions on Neural Networks, 12*(4), 875–889.

Mullainathan, S. y Spiess, J. (2017). Machine learning: An applied econometric approach. *Journal of Economic Perspectives, 31*(2), 87–106.

Rumelhart, D. E., Hinton, G. E. y Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature, 323*, 533–536.

Samuel, A. L. (1959). Some studies in machine learning using the game of checkers. *IBM Journal of Research and Development, 3*(3), 210–229.

Sutton, R. S. y Barto, A. G. (2018). *Reinforcement Learning: An Introduction* (2.ª ed.). MIT Press.

Tibshirani, R. (1996). Regression shrinkage and selection via the lasso. *Journal of the Royal Statistical Society: Series B, 58*(1), 267–288.

Varian, H. R. (2014). Big data: New tricks for econometrics. *Journal of Economic Perspectives, 28*(2), 3–28.

Welch, I. y Goyal, A. (2008). A comprehensive look at the empirical performance of equity premium prediction. *The Review of Financial Studies, 21*(4), 1455–1508.

```{admonition} Declaración de asistencia de IA
:class: note
Este libro y su repositorio son elaborados con **asistencia de inteligencia artificial**, bajo la autoría, dirección académica, revisión y responsabilidad del Dr. Raúl Vladimir Gómez Díaz (Universidad de Guadalajara).
```