---
title: "Introducción. Predecir no es intervenir"
---

# Introducción. Predecir no es intervenir

Un banco revisa su cartera de tarjetas de crédito y encuentra algo llamativo: los clientes con límites de crédito más altos incumplen mucho menos que los demás. La relación es clara, estable y útil, y con ella el banco puede anticipar bien quién tiene más probabilidad de caer en mora.

Entonces el director de riesgos hace otra pregunta: *si subimos el límite a los clientes que hoy tienen uno bajo, ¿bajará la morosidad?* La primera pregunta pide mirar los datos tal como están. La segunda pide saber qué pasaría si el banco **cambiara** algo. Los mismos datos pueden contestar bien la primera y muy mal la segunda, porque los límites altos no se reparten al azar: el banco los otorga a quienes ya considera confiables. La diferencia de morosidad que se observa mezcla el efecto del límite con el hecho de que lo recibieron clientes distintos.

Este libro trata de esa diferencia. Su propósito es enseñar a plantear preguntas del segundo tipo, a identificar qué comparación las contesta de manera válida y a estimar el efecto con las herramientas de la econometría y del aprendizaje automático.

## Preguntas financieras que son causales

Muchas de las decisiones que se toman en finanzas y en los negocios son, en el fondo, preguntas del tipo «¿qué pasaría si…?». La siguiente tabla reúne algunas de ellas. Son los mismos escenarios que recorren las *Aplicaciones Financieras* del libro.

| Decisión | Intervención (tratamiento) | Resultado | Por qué no basta con comparar |
|---|---|---|---|
| ¿Subir el límite de crédito reduce la morosidad? | Aumento del límite | Incumplimiento | Los límites altos se dan a clientes que ya parecen más confiables |
| ¿Un programa de educación financiera aumenta el ahorro? | Participar en el programa | Ahorro | Quienes se inscriben suelen ser, de entrada, más ahorradores o estar más motivados |
| ¿Una nueva regulación cambió el otorgamiento de crédito? | Entrada en vigor de la norma | Crédito otorgado | Muchas otras cosas cambiaron al mismo tiempo: la economía, la demanda, la competencia |
| ¿Una oferta aumenta la contratación de un producto? | Recibir la oferta | Contratación | Las ofertas suelen dirigirse a quienes ya iban a contratar |
| ¿A quiénes conviene ofrecerles el producto? | Recibir la oferta | Cambio en la contratación de cada cliente | El efecto de la oferta no es igual para todos los clientes |

Una pregunta causal tiene tres rasgos:

1. **Hay una intervención** que alguien puede decidir o evaluar: un límite, un programa, una norma, una oferta.
2. **Se compara con lo que habría ocurrido sin ella.** Lo que interesa no es el resultado observado, sino la diferencia respecto del resultado que se habría observado sin la intervención.
3. **La respuesta guía una decisión.** Si nadie va a actuar según la respuesta, probablemente basta con describir o predecir.

Con frecuencia las preguntas causales llegan disfrazadas de preguntas descriptivas. «¿Qué factores explican la morosidad?» suena a descripción, pero quien la formula suele querer saber en cuáles de esos factores puede actuar. Reconocer cuándo una pregunta es causal es el primer paso del libro, porque de eso depende el método que se elige.

## Predicción, asociación y causalidad

Tres ideas se confunden con facilidad y conviene separarlas.

- **Predecir** es anticipar un resultado a partir de lo que se observa. Un modelo predictivo funciona bien si acierta con datos nuevos, y no necesita explicar *por qué* ocurre lo que predice.
- **Asociar** es describir cómo se mueven juntas dos variables: una correlación, un coeficiente de regresión, una diferencia de promedios entre dos grupos. Es un resumen de los datos tal como están.
- **Causar** es afirmar qué le ocurriría al resultado si se cambiara el tratamiento y todo lo demás se mantuviera igual. Exige comparar dos mundos, uno con la intervención y otro sin ella, y de ellos solo se observa uno.

Un mismo escenario ilustra las tres. Supóngase un programa de educación financiera:

- *Predicción:* ¿quién tendrá un ahorro bajo el próximo año? Se puede responder con edad, ingreso e historial, sin saber si el programa sirve de algo.
- *Asociación:* ¿ahorran más quienes participaron? Es una diferencia de promedios entre participantes y no participantes.
- *Causalidad:* ¿cuánto ahorrarían los participantes si no hubieran participado? Es una cantidad que nunca se observa, porque ya participaron.

Pearl y Mackenzie (2018) ordenan estas preguntas en una escalera de tres peldaños, cada uno más exigente que el anterior:

| Peldaño | Pregunta típica | Ejemplo | Dónde se trabaja |
|---|---|---|---|
| **Ver** (asociación) | ¿Qué relación hay entre estas variables? | Los participantes ahorran más | Parte I y capítulos 4 y 9 |
| **Hacer** (intervención) | ¿Qué pasa si hacemos X? | ¿Aumentaría el ahorro si se incorporara a más gente al programa? | Parte II |
| **Imaginar** (contrafactual) | ¿Qué habría pasado si no…? | ¿Cuánto habría ahorrado este cliente sin el programa? | Capítulo 5 y capítulos 18 a 20 |

La escalera deja una advertencia: **no se puede subir de peldaño solo con más datos**. Con los mismos datos se puede responder el primer peldaño con gran precisión y quedar igual de lejos del segundo. Para pasar de la asociación a la causalidad hacen falta *supuestos* sobre cómo se generaron los datos, y justificarlos es la tarea central del libro.

Hay tres razones por las que una relación que predice bien puede fallar cuando se usa para intervenir:

1. **Selección.** La relación observada refleja *quién* recibe el tratamiento. Los límites altos van a clientes confiables, y los programas de ahorro atraen a quienes ya ahorran. Si se actúa sobre el tratamiento, la selección no se mueve con él.
2. **Cambio de reglas.** Una relación estimada bajo una política puede dejar de valer cuando la política cambia. Este es el núcleo de la crítica de Lucas (1976): las decisiones de las personas dependen de las reglas vigentes, y si las reglas cambian, las relaciones que se estimaron con las reglas anteriores dejan de servir.
3. **Reacción de las personas.** Cuando una variable se usa para tomar decisiones, quienes se ven afectados pueden modificar su conducta para influir en ella, como cuando alguien ajusta su comportamiento para mejorar un puntaje.

Kleinberg et al. (2015) lo resumen en una distinción útil para la política económica: algunos problemas de decisión son problemas de predicción y otros son problemas de causalidad. Confundirlos es costoso, porque un excelente modelo predictivo puede dar un consejo equivocado sobre qué hacer.

## La tesis del libro

La tesis del libro se enuncia en una línea:

> **El aprendizaje automático mejora la estimación, pero no sustituye al diseño de identificación.**

Dos términos requieren precisión. La **estimación** es el cálculo de una cantidad con los datos disponibles: qué tan bien, con cuánto error y con qué flexibilidad se obtiene un número. La **identificación** es el argumento de diseño que permite interpretar ese número como un efecto causal: qué comparación se hace, contra quién y por qué esa comparación es válida.

La estimación es un problema de datos y de algoritmos; la identificación es un problema de supuestos y de diseño. Un algoritmo más potente es una mejor calculadora, pero no corrige una pregunta mal planteada. Si los clientes que reciben una oferta difieren de los que no la reciben por razones que no se observan, ningún modelo, por flexible que sea y por muchos datos que tenga, convertirá esa diferencia en un efecto causal.

Esto no resta valor al aprendizaje automático. La frontera actual de la econometría combina ambas cosas (Athey e Imbens, 2019; Chernozhukov et al., 2018), y el libro dedica su tercera parte a mostrar dónde aporta el ML:

- **Controles flexibles y en gran número.** Cuando hay muchas variables que ajustar y la relación con ellas no es lineal, el ML permite controlar sin imponer una forma funcional.
- **Efectos distintos entre clientes.** El efecto de una oferta casi nunca es igual para todos, y los métodos de ML permiten estimarlo por cliente o por grupo.
- **Mejores predicciones dentro del propio método causal.** Los modelos predictivos se usan como piezas de un procedimiento causal, como ocurre en el doble aprendizaje automático.

Y también dónde **no** ayuda: no resuelve una variable relevante que no se observa, no distingue entre un buen control y un colisionador (una variable que, al controlarla, abre un sesgo en lugar de cerrarlo), y no dice qué hubiera pasado si las reglas fueran otras. Un algoritmo que selecciona controles por su poder predictivo puede incluir justo el que no debía.

### Dónde interviene el ML

El proceso de análisis causal se puede ordenar en cuatro pasos, que el capítulo 17 desarrolla con DoWhy. La tabla muestra qué parte del trabajo puede asumir el aprendizaje automático:

| Paso | Pregunta | ¿Qué aporta el ML? |
|---|---|---|
| **Modelar** | ¿Cuál es el tratamiento, el resultado y cómo se relacionan las variables? | Nada: es conocimiento del problema y supuestos, que se plasman en un grafo |
| **Identificar** | ¿Qué comparación permite interpretar la diferencia como efecto causal? | Nada: es un argumento de diseño |
| **Estimar** | ¿Cuánto vale el efecto y con qué incertidumbre? | **Mucho**: flexibilidad, alta dimensión y efectos por cliente |
| **Refutar** | ¿Resiste el resultado a pruebas que intentan derribarlo? | Algo: facilita las pruebas, pero juzgar su resultado sigue siendo un problema de diseño |

El aprendizaje automático actúa sobre todo en el tercer paso. Los otros tres dependen de entender el problema financiero, y por eso la Parte II, que enseña a identificar, precede a la Parte III.

### Un ejemplo: a quién ofrecerle un producto

Imagínese un banco que quiere ofrecer un producto de inversión a sus clientes y puede dirigirlo solo a una parte de ellos. La tentación es construir un modelo que prediga **quiénes lo contratarían** y ofrecérselo a los de mayor probabilidad. Pero esa predicción mezcla cuatro tipos de cliente que la decisión necesita separar:

| Tipo de cliente | Qué ocurre | ¿Conviene ofrecerle? |
|---|---|---|
| **Persuadibles** | Contratan solo si reciben la oferta | Sí: aquí está el efecto |
| **Convencidos de antemano** | Contratan con o sin oferta | No aporta: se gasta en vano |
| **Causas perdidas** | No contratan con ni sin oferta | No aporta |
| **Contraproducentes** | Contratan menos si reciben la oferta | No: la oferta perjudica |

Un modelo de predicción asigna alta probabilidad a los convencidos de antemano, que son justo a quienes la oferta no cambia nada. Lo que la decisión necesita es el **efecto de la oferta en cada cliente**, que es una cantidad causal. Estimarlo es el tema de los capítulos 18 a 21 y la decisión con la que cierra el proyecto del libro.

### Dos errores que conviene evitar

1. **«El modelo predice muy bien, así que su efecto es causal».** El desempeño predictivo y la validez causal son cosas independientes: un modelo puede predecir de maravilla y dar un efecto sesgado.
2. **«La variable más importante del modelo es la que más efecto tiene».** La importancia de una variable en un bosque o en una regresión mide cuánto ayuda a predecir, no cuánto cambiaría el resultado al modificarla.

## Mapa del libro y del proyecto

El libro sigue un hilo único: **de una pregunta a una decisión**. Cada parte contesta una pregunta guía y deja una habilidad concreta.

| Parte | Pregunta guía | Capítulos | Al terminar sabrás… |
|---|---|---|---|
| **I. Repaso de probabilidad y estadística** | ¿Cómo se razona con incertidumbre? | 1 a 4 | Calcular y revertir probabilidades condicionales con el teorema de Bayes e interpretar intervalos de confianza y pruebas de hipótesis |
| **II. Inferencia causal con econometría** | ¿Qué comparación es válida? | 5 a 15 | Distinguir correlación de causalidad, leer y diseñar un experimento, dibujar un grafo causal y elegir entre regresión, variables instrumentales, regresión discontinua y diferencias en diferencias |
| **III. Introducción al ML causal** | ¿Qué agrega el ML y dónde se detiene? | 16 a 21 | Seguir el proceso en cuatro pasos, estimar efectos distintos entre clientes y decidir a quiénes dirigir una medida |

Cada parte cierra con una *Aplicación Financiera*, un cuaderno de Jupyter donde se practica todo lo aprendido con código y con resultados a la vista. El apartado [Cómo usar este libro](preliminar/como-usar-este-libro.md) detalla las rutas de lectura, tanto para el curso de 20 semanas como para el autoestudio, y [Datos y software](preliminar/datos-y-software.md) explica cómo trabajar en Google Colab.

### El proyecto

A lo largo del libro se desarrolla un **único proyecto** propio. Empieza con una pregunta y termina con una decisión:

1. **Pregunta causal:** qué intervención interesa y qué resultado debería cambiar.
2. **Grafo:** qué variables intervienen y cómo se relacionan (capítulo 7).
3. **Identificación:** qué método justifica la comparación (capítulo 14).
4. **Estimación con ML:** cuánto vale el efecto y cómo varía entre clientes (capítulo 21).
5. **Decisión e informe:** a quiénes dirigir la medida, con la guía y la lista de verificación del apéndice A.

```{admonition} Antes de pasar al capítulo 1
:class: tip
Escribe en una sola frase una **pregunta causal** de finanzas que te interese. Debe tener una intervención que alguien pueda decidir, un resultado que se pueda medir y una decisión que dependa de la respuesta. Por ejemplo: «¿Una recomendación automática de ahorro aumenta el ahorro mensual de los clientes jóvenes?».

No te preocupes por que sea perfecta: la irás afinando con cada capítulo y será la base de tu proyecto.
```

## Referencias

Athey, S. e Imbens, G. W. (2019). Machine learning methods that economists should know about. *Annual Review of Economics, 11*, 685–725.

Chernozhukov, V., Chetverikov, D., Demirer, M., Duflo, E., Hansen, C., Newey, W. y Robins, J. (2018). Double/debiased machine learning for treatment and structural parameters. *The Econometrics Journal, 21*(1), C1–C68.

Kleinberg, J., Ludwig, J., Mullainathan, S. y Obermeyer, Z. (2015). Prediction policy problems. *American Economic Review: Papers & Proceedings, 105*(5), 491–495.

Lucas, R. E. (1976). Econometric policy evaluation: A critique. *Carnegie-Rochester Conference Series on Public Policy, 1*, 19–46.

Pearl, J. y Mackenzie, D. (2018). *The Book of Why: The New Science of Cause and Effect*. Basic Books.

```{admonition} Declaración de asistencia de IA
:class: note
Este libro y su repositorio son elaborados con **asistencia de inteligencia artificial**, bajo la autoría, dirección académica, revisión y responsabilidad del Dr. Raúl Vladimir Gómez Díaz (Universidad de Guadalajara).
```
