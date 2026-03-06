Análisis de Predicción de Churn - Telecom X 2 📡
Este repositorio contiene un análisis de datos exhaustivo para predecir la tasa de cancelación de clientes (Churn)
utilizando técnicas de ciencia de datos y aprendizaje automático.

📋 Resumen del Proyecto
El objetivo principal es identificar qué factores impulsan a los clientes a abandonar el servicio y construir
un modelo predictivo capaz de alertar sobre usuarios en riesgo.

El análisis abarca desde la extracción de datos crudos hasta la evaluación de modelos de clasificación.


🛠️ Estructura del Pipeline
El notebook TelecomX2.ipynb sigue el siguiente flujo de trabajo:

Extracción de Datos: Carga del conjunto de datos datos_tratados.csv.

Pre-procesamiento:

Eliminación de identificadores irrelevantes (CustomerID).

Limpieza de etiquetas inconsistentes (ej. normalización de servicios de internet).

Manejo de valores nulos y codificación de variables categóricas.


Análisis Exploratorio (EDA):

Generación de matrices de correlación para variables numéricas (Tenure, ChargesMonthly, etc.).

Visualización de la distribución del Churn mediante mapas de calor y gráficos de barras.

Modelado y Evaluación: Comparativa de algoritmos de clasificación para determinar el modelo con mejor
capacidad de detección (Recall).


📊 Variables Clave Identificadas
A través del análisis, se determinó que las variables con mayor impacto en la cancelación son:

Contrato: Los contratos mensuales presentan el mayor riesgo.

Tenure (Antigüedad): A menor tiempo con la empresa, mayor probabilidad de abandono.

Servicio de Internet: Los usuarios de Fibra Óptica muestran un comportamiento de cancelación distinto al de DSL.

Cargos Mensuales: El costo del servicio es un predictor financiero directo.

🚀 Requisitos
Para ejecutar este notebook, necesitarás las siguientes librerías de Python:

pandas

seaborn

matplotlib

scikit-learn (implícito en el modelado)

📈 Conclusiones
El proyecto concluye con la selección del modelo ideal, y propone estrategias de retención enfocadas en incentivar contratos
a largo plazo y optimizar el soporte técnico.

Nota: Este análisis fue diseñado para ser utilizado como base en la toma de decisiones estratégicas de marketing y fidelización.

