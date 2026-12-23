---
title: "Datos y software"
---

# Datos y software

Este capítulo explica con qué se trabaja en el libro: dónde se ejecuta el código, qué bibliotecas de Python se usan, cómo comprobar que todo funciona y de dónde provienen los datos. Es el complemento práctico de [Cómo usar este libro](como-usar-este-libro.md), que describe el orden de lectura.

**Todo el código del libro se ejecuta en Google Colab.** No hay que instalar Python, bibliotecas ni programas en tu computadora.

## Qué necesitas

- **Un navegador web** y **una cuenta de Google**.
- **Conexión a internet** mientras trabajas en los cuadernos.

Nada más. No se requiere una computadora potente, porque el cálculo se hace en los servidores de Google, ni tarjeta gráfica: el libro no usa aprendizaje profundo y funciona con el tipo de sesión estándar de Colab.

## Qué es Google Colab

Google Colab es un servicio gratuito que permite escribir y ejecutar código de Python en un **cuaderno** dentro del navegador. Un cuaderno alterna celdas de texto y celdas de código; al ejecutar una celda de código, su resultado aparece justo debajo. El libro entero está pensado para ese formato: las tres *Aplicaciones Financieras* (capítulos 4, 15 y 21) son cuadernos donde el código se muestra junto con sus resultados.

## Las bibliotecas de Python del libro

El libro usa un conjunto reducido de bibliotecas. Las cinco principales coinciden con las del programa del curso: pandas, statsmodels, scikit-learn, DoWhy y EconML. Las demás las acompañan.

| Biblioteca | Para qué se usa en el libro | Dónde aparece |
|---|---|---|
| **pandas** (McKinney, 2010) | Cargar, limpiar y resumir tablas de datos | Todos los cuadernos |
| **NumPy** (Harris et al., 2020) y **SciPy** (Virtanen et al., 2020) | Simulación, distribuciones de probabilidad y pruebas de hipótesis | Parte I y las simulaciones de las Partes II y III |
| **Matplotlib** (Hunter, 2007) | Gráficas | Todos los cuadernos |
| **statsmodels** (Seabold y Perktold, 2010) | Regresión, errores estándar, mínimos cuadrados en dos etapas y diferencias en diferencias con regresión | Caps. 3, 9 a 13 y sus cuadernos |
| **scikit-learn** (Pedregosa et al., 2011) | Árboles, bosques aleatorios, validación cruzada y modelos de predicción | Caps. 16 a 21 |
| **DoWhy** (Sharma y Kiciman, 2020; Blöbaum et al., 2024) | El proceso causal en cuatro pasos: modelar, identificar, estimar y refutar | Caps. 17 y 21 |
| **EconML** (Battocchi et al., 2019) | Aprendices S y T, doble aprendizaje automático y bosques causales | Caps. 18 a 21 |

Una idea ayuda a ubicarlas. **statsmodels** y los métodos de la Parte II responden *cuánto* cambia un resultado cuando cambia un tratamiento. **scikit-learn** aporta los modelos de predicción de la Parte III. **DoWhy** ordena el razonamiento causal en pasos explícitos, y **EconML** estima los efectos distintos entre clientes usando esos modelos de predicción.

## Cómo abrir y trabajar un cuaderno en Colab

1. **Abre el cuaderno.** Al inicio de cada *Aplicación Financiera* hay un enlace para abrirla en Colab.
2. **Haz tu propia copia.** El cuaderno que abres es el del libro, y los cambios que hagas en él no se guardan. Antes de modificarlo, usa *Archivo → Guardar una copia en Drive*. Trabajarás sobre esa copia, que queda en tu Google Drive.
3. **Ejecuta las celdas en orden.** Se ejecuta una celda con el botón de reproducción o con `Shift + Enter`. Para correr todo el cuaderno de una vez, usa *Entorno de ejecución → Ejecutar todo*.
4. **Ten presente que la sesión es temporal.** Colab te asigna un entorno que se desconecta tras un rato de inactividad. Cuando eso ocurre, las variables y las bibliotecas instaladas se pierden, pero tu cuaderno sigue guardado. Basta con volver a ejecutar las celdas desde el principio.

## Preparar el entorno de cada cuaderno

Colab ya trae instaladas pandas, NumPy, SciPy, Matplotlib, statsmodels y scikit-learn. Por eso los cuadernos de las Partes I y II (capítulos 4 y 15) no requieren instalar nada: se empieza directamente con las importaciones.

Las únicas bibliotecas que hay que instalar son **DoWhy** y **EconML**, y solo en los cuadernos que las usan, como el de la Parte III (capítulo 21). Esos cuadernos comienzan con una celda de instalación:

```bash
!pip install -q dowhy==0.14 econml==0.17.1
```

Las versiones se fijan a propósito, para que todos obtengan los mismos resultados.

```{admonition} Si Colab pide reiniciar la sesión
:class: warning
Al instalar DoWhy y EconML, Colab puede cambiar la versión de otras bibliotecas, como NumPy, SciPy o scikit-learn. Si aparece un aviso que pide **reiniciar la sesión** (*Entorno de ejecución → Reiniciar sesión*), hazlo y vuelve a ejecutar el cuaderno **desde la celda siguiente a la instalación**, sin repetir la instalación.
```

## Verificar que todo funciona

Antes de empezar la Parte III, conviene correr una prueba mínima. El siguiente código importa las bibliotecas, muestra sus versiones y estima el mismo efecto con tres de ellas, sobre datos simulados donde el efecto verdadero es **2.0**. Se ejecuta en una celda nueva de Colab, después de la celda de instalación.

```python
import sys
import numpy as np
import pandas as pd
import scipy
import statsmodels
import statsmodels.formula.api as smf
import sklearn
import dowhy
import econml
from dowhy import CausalModel
from econml.dml import LinearDML
from sklearn.ensemble import RandomForestRegressor, RandomForestClassifier

print("Python:", sys.version.split()[0])
for nombre, modulo in [("NumPy", np), ("pandas", pd), ("SciPy", scipy),
                       ("statsmodels", statsmodels), ("scikit-learn", sklearn),
                       ("DoWhy", dowhy), ("EconML", econml)]:
    print(f"{nombre:<13}{modulo.__version__}")

# Datos simulados: el efecto verdadero del tratamiento es 2.0
rng = np.random.default_rng(2026)
n = 2000
w = rng.normal(size=n)                          # variable de control
t = (w + rng.normal(size=n) > 0).astype(int)    # tratamiento
y = 2.0 * t + 1.5 * w + rng.normal(size=n)      # resultado
datos = pd.DataFrame({"y": y, "t": t, "w": w})

# 1) statsmodels: regresión
ols = smf.ols("y ~ t + w", data=datos).fit()
print("\nstatsmodels:", round(ols.params["t"], 2))

# 2) DoWhy: modelar, identificar y estimar
modelo = CausalModel(data=datos, treatment="t", outcome="y", common_causes=["w"])
identificado = modelo.identify_effect()
estimacion = modelo.estimate_effect(identificado,
                                    method_name="backdoor.linear_regression")
print("DoWhy:      ", round(estimacion.value, 2))

# 3) EconML: doble aprendizaje automático
dml = LinearDML(model_y=RandomForestRegressor(n_estimators=50, random_state=0),
                model_t=RandomForestClassifier(n_estimators=50, random_state=0),
                discrete_treatment=True, random_state=0)
dml.fit(datos["y"], datos["t"], W=datos[["w"]])
print("EconML:     ", round(float(dml.ate()), 2))
print("\nEntorno listo.")
```

Si todo funciona, se imprimen las versiones y las tres estimaciones quedan **cerca de 2** (con las versiones de la tabla siguiente, alrededor de 1.95). Que las tres coincidan aproximadamente con el efecto verdadero indica que el entorno está listo. El código tarda unos segundos en correr.

El libro se verificó en diciembre de 2026, en un entorno equivalente al de Colab, con estas versiones:

| Biblioteca | Versión |
|---|---|
| Python | 3.12 |
| NumPy | 2.4 |
| pandas | 3.1 |
| SciPy | 1.15 |
| statsmodels | 0.15 |
| scikit-learn | 1.9 |
| DoWhy | 0.14 |
| EconML | 0.17 |

Colab actualiza sus bibliotecas con el tiempo. Si las versiones que muestra tu sesión son distintas, los resultados pueden cambiar ligeramente en los últimos decimales.

## Los datos del libro

Los datos siguen cuatro principios:

1. **Los mismos datos reaparecen en varias prácticas.** Un método se entiende mejor aplicado a un problema que ya conoces, de modo que cada técnica se compara con las anteriores sobre el mismo escenario financiero.
2. **Datos simulados con efecto verdadero conocido.** Cuando se conoce el proceso que generó los datos, se puede ver el sesgo de un método ingenuo y comprobar cuánto lo corrige un método bien diseñado. Esto es imposible con datos reales, donde el efecto verdadero se desconoce.
3. **Nada que subir ni descargar a mano.** Los datos simulados se generan dentro del propio cuaderno, con código y una semilla fija, así que todos obtienen los mismos números. Cuando un cuaderno necesite un archivo, lo descarga del repositorio del libro con una sola línea de código.
4. **Sin datos personales.** Los escenarios son simulados, por lo que no se usa información de personas reales. Cuando se emplee un conjunto de datos real, el apéndice C indicará su origen, su licencia y la forma de obtenerlo.

Los escenarios financieros que recorren las tres *Aplicaciones Financieras* son los mismos que usa el curso:

| Aplicación | Escenarios |
|---|---|
| **I** (cap. 4) | Detección de fraude con el teorema de Bayes; intervalo de confianza y prueba de hipótesis sobre un rendimiento medio |
| **II** (cap. 15) | Prueba A/B; regresión y variable omitida; variables instrumentales; regresión discontinua en un puntaje de crédito; diferencias en diferencias; evaluación de una oferta de crédito, un programa de ahorro o un cambio regulatorio |
| **III** (cap. 21) | Árboles, bosques y validación cruzada; proceso causal con DoWhy; efectos distintos entre clientes; doble aprendizaje automático y bosque causal; decisión de a qué clientes ofrecer un producto o a qué grupos dirigir una medida |

El apéndice C describe cada conjunto de datos: sus variables, su proceso de generación y los capítulos donde se usa.

### Cómo se nombran las variables

Las variables siguen la misma convención en los cuadernos y en las bibliotecas que se usan (DoWhy y EconML):

| Nombre | Qué representa |
|---|---|
| `y` | Resultado: lo que se quiere explicar o influir, como la morosidad o el ahorro |
| `t` | Tratamiento: la intervención, como una oferta, un programa o una regulación |
| `w` | Variables de control: confusores que se mantienen constantes |
| `x` | Variables que pueden modificar el efecto, como el perfil del cliente |
| `z` | Instrumento (en los capítulos de variables instrumentales) |

El apéndice B recoge la notación matemática completa.

## Convenciones del código

- Cada cuaderno comienza con las celdas de preparación: la instalación (solo si hace falta), las importaciones y la semilla aleatoria.
- Los comentarios y los nombres de variables están en español, sin acentos en los identificadores. Las funciones de las bibliotecas conservan sus nombres en inglés.
- Cada resultado se acompaña de su interpretación, no solo de la salida del código.
- Todos los cuadernos se pueden ejecutar de principio a fin con *Entorno de ejecución → Ejecutar todo*. Si al hacerlo algo falla, el problema suele estar en el entorno y no en el cuaderno.
- El código se puede modificar libremente en tu copia: está pensado para experimentar con él.

## Problemas frecuentes

| Problema | Causa probable y solución |
|---|---|
| `ModuleNotFoundError: No module named 'dowhy'` (o `econml`) | No se ejecutó la celda de instalación, o la sesión se reinició. Ejecuta de nuevo la celda con `!pip install` |
| Los cálculos dan error después de instalar DoWhy y EconML | Colab necesita reiniciar la sesión. Usa *Entorno de ejecución → Reiniciar sesión* y ejecuta desde la celda posterior a la instalación |
| Las variables «desaparecieron» | La sesión se desconectó por inactividad. Vuelve a ejecutar el cuaderno desde la primera celda |
| Un resultado difiere en los últimos decimales | Es normal si las versiones de las bibliotecas son distintas. Comprueba que usaste la misma semilla |
| El cuaderno de EconML tarda mucho | Los bosques son lentos con muchos árboles. Para explorar, reduce `n_estimators` |
| Cambié el cuaderno y perdí mis cambios | Trabajaste sobre el original en lugar de tu copia. Usa *Archivo → Guardar una copia en Drive* antes de empezar |

## Referencias

Battocchi, K., Dillon, E., Hei, M., Lewis, G., Oka, P., Oprescu, M. y Syrgkanis, V. (2019). *EconML: A Python package for ML-based heterogeneous treatment effects estimation* [Software]. https://github.com/py-why/EconML

Blöbaum, P., Götz, P., Budhathoki, K., Mastakouri, A. A. y Janzing, D. (2024). DoWhy-GCM: An extension of DoWhy for causal inference in graphical causal models. *Journal of Machine Learning Research, 25*(147), 1–7.

Harris, C. R., Millman, K. J., van der Walt, S. J., et al. (2020). Array programming with NumPy. *Nature, 585*, 357–362.

Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering, 9*(3), 90–95.

McKinney, W. (2010). Data structures for statistical computing in Python. *Proceedings of the 9th Python in Science Conference*, 56–61.

Pedregosa, F., Varoquaux, G., Gramfort, A., et al. (2011). Scikit-learn: Machine learning in Python. *Journal of Machine Learning Research, 12*, 2825–2830.

Seabold, S. y Perktold, J. (2010). Statsmodels: Econometric and statistical modeling with Python. *Proceedings of the 9th Python in Science Conference*, 92–96.

Sharma, A. y Kiciman, E. (2020). *DoWhy: An end-to-end library for causal inference*. arXiv:2011.04216.

Virtanen, P., Gommers, R., Oliphant, T. E., et al. (2020). SciPy 1.0: Fundamental algorithms for scientific computing in Python. *Nature Methods, 17*, 261–272.

```{admonition} Declaración de asistencia de IA
:class: note
Este libro y su repositorio son elaborados con **asistencia de inteligencia artificial**, bajo la autoría, dirección académica, revisión y responsabilidad del Dr. Raúl Vladimir Gómez Díaz (Universidad de Guadalajara).
```
