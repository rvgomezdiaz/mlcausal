---
title: "Cómo usar este libro"
---

# Cómo usar este libro

Este libro enseña a plantear, identificar y estimar efectos causales en finanzas. Se puede recorrer de dos maneras: como texto principal de un **curso de 20 semanas** o por **autoestudio**. Este capítulo explica para quién está escrito, cómo está organizado y cuál es el itinerario de lectura para cada caso. El software y los datos se describen en el capítulo siguiente, [Datos y software](datos-y-software.md), y conviene leerlos antes de abrir el primer cuaderno.

## Para quién es este libro

El libro está pensado para estudiantes y profesionales de finanzas, economía, negocios y ciencia de datos. Se recomienda llegar con tres conocimientos básicos:

- álgebra elemental,
- regresión lineal,
- nociones de programación en Python.

No se necesita cálculo avanzado ni experiencia previa en inferencia causal. La Parte I repasa la probabilidad y la estadística que hacen falta, de modo que el resto del libro no dependa de conocimientos previos.

Tampoco se necesita instalar nada: **todo el código se ejecuta en Google Colab**, así que basta con un navegador y una cuenta de Google.

Es un libro **introductorio**: cubre lo básico de cada tema con intuición, pocas ecuaciones y práctica con código. Por esa razón deja fuera, deliberadamente, los puntajes de propensión, la ponderación, el control sintético, el descubrimiento causal, el aprendizaje profundo, el análisis de texto y las series de tiempo. El apéndice G indica por dónde seguir en esos temas.

## Cómo está organizado el libro

| Parte | Capítulos | Qué se aprende | Cierre |
|---|---|---|---|
| Introducción | — | Por qué predecir no es intervenir | — |
| **I. Repaso de probabilidad y estadística** | 1 a 4 | Probabilidad, teorema de Bayes, distribución normal, intervalos de confianza y pruebas de hipótesis | Aplicación Financiera I (cap. 4) |
| **II. Inferencia causal con econometría** | 5 a 15 | Correlación y causalidad, experimentos, grafos causales, regresión, variables instrumentales, regresión discontinua y diferencias en diferencias | Aplicación Financiera II (cap. 15) |
| **III. Introducción al ML causal** | 16 a 21 | Predicción y causalidad, proceso en cuatro pasos, efectos heterogéneos, doble aprendizaje automático y bosques causales | Aplicación Financiera III (cap. 21) |
| **Apéndices** | A a G | Guía del trabajo final, notación, entorno de Python, datos, glosario, soluciones y lecturas para ir más allá | — |

El orden de las partes es deliberado. La Parte II enseña a **identificar** un efecto causal: qué comparación es válida y por qué. La Parte III muestra qué agrega el aprendizaje automático a esa tarea. La tesis del libro es que el ML mejora la estimación, pero no sustituye al diseño de identificación, y por eso nunca se lee antes que la Parte II.

## Cómo está escrito un capítulo

Los capítulos de las Partes I a III comparten una misma estructura:

1. **Una pregunta financiera** que motiva el tema.
2. **La intuición**, antes que el formalismo.
3. **La formalización mínima**, con pocas ecuaciones.
4. **Ejemplos** en contextos financieros.
5. **Un recuadro «Cuándo no usar este método»** en los capítulos de las Partes II y III.
6. **Un resumen** de las ideas principales.
7. **Ejercicios** y **lecturas recomendadas**.

El código no vive en esos capítulos. Se concentra en los **cuadernos de cierre**: las tres *Aplicaciones Financieras* (capítulos 4, 15 y 21), que son cuadernos de Jupyter donde el código se muestra junto con sus resultados. Cada capítulo teórico indica en qué sección del cuaderno de su parte se practica el tema.

## Ruta 1: curso de 20 semanas

El curso dura 80 horas: 40 sesiones de 2 horas, dos por semana. De ellas, 20 son de teoría, 15 de práctica, 3 de examen y 2 de presentación de trabajos finales. En el curso, este libro es el texto principal; los libros base del programa (Walpole et al., 2012; Angrist y Pischke, 2016; Molak, 2023, y Cunningham, 2021, para los grafos causales) se mencionan al final de cada capítulo como lecturas complementarias.

Cada parte corresponde a una unidad del curso: la Parte I a la Unidad I (semanas 1 a 2), la Parte II a la Unidad II (semanas 3 a 14) y la Parte III a la Unidad III (semanas 15 a 20).

| Sem. | Sesiones | Se lee | Se practica o se entrega |
|---|---|---|---|
| 1 | 1–2 | Caps. 1, 2 y 3 | — |
| 2 | 3–4 | Cap. 4 (Aplicación Financiera I) | Cuaderno en clase (ses. 3). **Examen de la Unidad I** (ses. 4) |
| 3 | 5–6 | Caps. 5 y 6 | — |
| 4 | 7–8 | Cap. 6 (prueba A/B) y cap. 7 | Cuaderno de prueba A/B (ses. 7) |
| 5 | 9–10 | Cap. 8 y la sección del grafo del proyecto (cap. 7) | **Avance 1: pregunta y grafo** (ses. 10) |
| 6 | 11–12 | Cap. 9 | Cuaderno de regresión (ses. 12) |
| 7 | 13–14 | Cap. 10 | Cuaderno de variable omitida (ses. 14) |
| 8 | 15–16 | Cap. 11 | — |
| 9 | 17–18 | Cap. 11 (práctica) y cap. 12 | Cuaderno de variables instrumentales (ses. 17) |
| 10 | 19–20 | Cap. 12 | Cuaderno de regresión discontinua (ses. 20) |
| 11 | 21–22 | Cap. 13 | Cuaderno de comparación de medias y tendencias (ses. 22) |
| 12 | 23–24 | Cap. 13 | Cuaderno de diferencias en diferencias con regresión (ses. 24) |
| 13 | 25–26 | Cap. 14 | **Avance 2: identificación** (ses. 26) |
| 14 | 27–28 | Cap. 15 (Aplicación Financiera II) | Cuaderno en clase (ses. 27). **Examen de la Unidad II** (ses. 28) |
| 15 | 29–30 | Cap. 16 | Cuaderno de árboles, bosques y validación cruzada (ses. 30) |
| 16 | 31–32 | Cap. 17 | Cuaderno de DoWhy (ses. 32) |
| 17 | 33–34 | Cap. 18 | Cuaderno de aprendices S y T (ses. 34) |
| 18 | 35–36 | Caps. 19 y 20 | — |
| 19 | 37–38 | Cap. 21 (Aplicación Financiera III) | Cuaderno de DML y bosque causal con los datos del proyecto (ses. 37). **Examen de la Unidad III** (ses. 38) |
| 20 | 39–40 | Apéndice A (guía del trabajo final) | **Presentación de trabajos finales**: informe y código |

El ritmo que sugiere el calendario es sencillo. En una sesión de **teoría**, se llega habiendo leído el capítulo correspondiente. En una sesión de **práctica**, se abre en Colab el cuaderno de cierre de la parte, y se ejecuta y completa la sección correspondiente, con los datos que ya conoces de prácticas anteriores.

## Ruta 2: autoestudio

Quien estudia por su cuenta puede seguir el mismo orden del curso, a su propio ritmo. Como referencia, el curso presencial dedica 80 horas entre clase y práctica. El libro se puede recorrer de cuatro maneras, según el punto de partida y el objetivo:

| Si… | Entonces… |
|---|---|
| Quieres una formación completa | Lee en orden: Introducción, Partes I, II y III, y haz los cuadernos de cierre y el trabajo final. |
| Ya dominas probabilidad e inferencia | Empieza en la Introducción y el capítulo 5. Usa la Parte I como material de consulta y ejecuta el cuaderno del capítulo 4 como autoevaluación rápida. |
| Quieres llegar al ML causal | Lee los capítulos 5 a 10 y después la Parte III completa. Los capítulos 11 a 14 se pueden dejar para después, aunque la Parte III hará referencia a ellos. |
| Necesitas un método en particular | Ve directo a su capítulo (6, 9 y 10, 11, 12 o 13) después de leer los capítulos 5 y 7 a 8. El capítulo 14 te ayuda a decidir cuál conviene. |

Estas son las lecturas previas de cada capítulo, para armar tu propio itinerario:

| Capítulo | Conviene haber leído antes |
|---|---|
| 1 a 3 | Nada; la Parte I es independiente |
| 5 y 6 | Capítulos 1 a 3 (o equivalentes) |
| 7 y 8 | Capítulo 5 |
| 9 y 10 | Capítulos 5, 7 y 8 |
| 11, 12 y 13 | Capítulos 9 y 10 |
| 14 | Capítulos 5 a 13 |
| 16 | Capítulos 1 a 3 y 9 |
| 17 | Capítulos 7 y 8 |
| 18 | Capítulos 16 y 17 |
| 19 y 20 | Capítulos 10, 16 y 18 |
| Cuadernos de cierre | El capítulo teórico correspondiente; cada sección del cuaderno se puede ejecutar apenas leído su tema |

## El proyecto integrador

Tanto el curso como el autoestudio se pueden organizar alrededor de un **único proyecto** que avanza con el libro. Comienza en la Parte II y se extiende con ML en la Parte III:

1. **Pregunta causal en finanzas** y su **grafo** (sección del grafo del proyecto, cap. 7). Es el avance 1 del curso.
2. **Diseño de la identificación**: qué método responde la pregunta (cap. 14). Es el avance 2 del curso.
3. **Estimación con ML y decisión**: a qué clientes ofrecer un producto, o a qué grupos dirigir una medida, según el efecto estimado (cap. 21).
4. **Informe y código**, con ayuda de la guía y la lista de verificación del apéndice A.

## Cómo practicar

Las tres *Aplicaciones Financieras* son el lugar donde se practica todo lo demás. Para sacarles provecho, conviene seguir este orden:

1. Lee primero el capítulo teórico del tema.
2. Abre en Colab el cuaderno de cierre de la parte, guarda tu propia copia en Drive y ejecuta la sección correspondiente, de principio a fin.
3. Cambia algo: un parámetro, una variable de control, el tamaño de la muestra. Observa qué ocurre con el resultado.
4. Resuelve los ejercicios del capítulo y compáralos con las soluciones del apéndice F.

Los mismos datos financieros reaparecen en varias prácticas, de modo que cada método se compara con los anteriores sobre un problema conocido. Cómo trabajar en Colab, qué bibliotecas se usan y de dónde salen los datos se explica en [Datos y software](datos-y-software.md).

## Convenciones del libro

- **Notación.** Se resume en el apéndice B. En el código, la convención de las variables es la misma que en este libro y en las bibliotecas que usa (véase [Datos y software](datos-y-software.md)).
- **Términos en inglés.** Se usa el término en español y, en el primer uso, el término en inglés en cursiva, por ejemplo *cross-fitting*. El apéndice E reúne el glosario español–inglés.
- **Citas.** Aparecen en el texto como (Autor, Año), con las referencias al final de cada capítulo.
- **Recuadros.** Los recuadros de *nota* aclaran un punto. Los recuadros *«Cuándo no usar este método»* indican las condiciones en que un método deja de ser confiable.
- **Código.** Se concentra en los cuadernos de cierre y sigue las convenciones descritas en [Datos y software](datos-y-software.md).

## Referencias

Angrist, J. D. y Pischke, J.-S. (2016). *Dominar la econometría: el camino que va de la causa al efecto*. Antoni Bosch.

Cunningham, S. (2021). *Causal Inference: The Mixtape*. Yale University Press.

Molak, A. (2023). *Causal Inference and Discovery in Python*. Packt.

Walpole, R. E., Myers, R. H., Myers, S. L. y Ye, K. (2012). *Probabilidad y estadística para ingeniería y ciencias* (9.ª ed.). Pearson.

```{admonition} Declaración de asistencia de IA
:class: note
Este libro y su repositorio son elaborados con **asistencia de inteligencia artificial**, bajo la autoría, dirección académica, revisión y responsabilidad del Dr. Raúl Vladimir Gómez Díaz (Universidad de Guadalajara).
```
