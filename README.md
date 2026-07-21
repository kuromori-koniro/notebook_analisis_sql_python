# ANALISIS DE DATOS AUTOMOVILÍSTICOS

## Descripción del Proyecto
Este proyecto se enfoca en el análisis exploratorio y la limpieza de un conjunto de datos de automóviles, con el objetivo de comprender los factores que influyen en los precios de venta y las características clave de los vehículos.

## Dataset
El dataset utilizado contiene información detallada sobre diversos modelos de automóviles, incluyendo su marca, modelo, año, tipo de combustible, transmisión, tamaño del motor, millaje, caballos de fuerza, torque, número de propietarios, historial de accidentes y servicio, color, tipo de carrocería, tren motriz, eficiencia de combustible, ubicación y precio de venta.

## Objetivo del Análisis
El objetivo principal es explorar y analizar los precios de los automóviles en función de sus diversas características, identificando las variables más correlacionadas con el precio de venta y descubriendo patrones o tendencias en el mercado automotriz. También se busca responder preguntas específicas como la eficiencia de combustible por tipo de combustible y transmisión, y la relación entre el millaje y el precio.

## Fuente del Dataset
El conjunto de datos ha sido obtenido de Kaggle:
[Automobile Market Analytics Dataset](https://www.kaggle.com/datasets/deeplumiere/automobile-market-analytics-dataset)

## Principales Etapas Realizadas

### 1. Carga de Datos
Se cargó el dataset `automobile_dataset.csv` en un DataFrame de pandas para su posterior análisis. Se realizó una inspección inicial de las dimensiones y las primeras/últimas filas.

### 2. Análisis Exploratorio de Datos (EDA)
Se inspeccionó la estructura del dataset utilizando `df.info()` para entender los tipos de datos y la presencia de valores nulos. Se generaron estadísticas descriptivas para variables numéricas (`df.describe()`) y categóricas (`df.describe(include="object")`). Se identificaron valores únicos y se verificó la ausencia de duplicados.

### 3. Tratamiento de Datos Faltantes
Se evaluó la proporción de valores faltantes por columna. Las variables categóricas con valores `NaN` (como `Transmission`, `Service_History`, `Color`, `Location`) se imputaron con la etiqueta 'Unknown'. Para las variables numéricas (`Engine_Size`, `Horsepower`, `Torque`, `Fuel_Efficiency`), los valores faltantes se imputaron utilizando la mediana agrupada por `Year`, `Make`, `Model` y `Fuel_Type` (o subconjuntos de estas columnas) para una aproximación más realista.

### 4. Visualizaciones
Se utilizaron diversas técnicas de visualización con `plotly.express` para explorar la distribución de las variables y sus relaciones:
*   **Boxplots**: Para identificar valores atípicos en `Torque`, `Horsepower` y `Fuel_Efficiency`, así como en `Selling_Price`.
*   **Histogramas**: Para visualizar la distribución de todas las variables numéricas.
*   **Gráficos de Líneas**: Para analizar la evolución de la mediana del precio de venta y la eficiencia de combustible por fabricante a lo largo de los años, y la eficiencia de combustible por tipo de transmisión.
*   **Scatter Plots**: Para explorar la relación dinámica entre `Mileage` y `Selling_Price`, animada por `Year`.

### 5. Consultas SQL con DuckDB
Se integró `duckdb` para realizar consultas SQL directamente sobre el DataFrame de pandas, permitiendo:
*   Inspección de datos (`SELECT`, `LIMIT`).
*   Filtrado de información (`WHERE`).
*   Agregación de datos (`GROUP BY`, `AVG`).
*   Ranking y priorización (`ORDER BY`).
*   Consultas complejas con múltiples condiciones y cálculos.

## Tecnologías Utilizadas
*   **Python**
*   **Pandas**: Para manipulación y análisis de datos.
*   **NumPy**: Para operaciones numéricas.
*   **Plotly Express**: Para la generación de visualizaciones interactivas.
*   **DuckDB**: Para realizar consultas SQL directamente en el DataFrame.

## Instrucciones Básicas
1.  **Abrir el Notebook**: Este notebook puede ser abierto y ejecutado en Google Colab.
2.  **Ejecutar Celdas**: Ejecute las celdas de código de forma secuencial para cargar los datos, realizar el análisis exploratorio, limpiar los datos, generar las visualizaciones y ejecutar las consultas SQL.
3.  **Visualizar Resultados**: Las salidas de las celdas, incluyendo gráficos interactivos, se mostrarán directamente en el notebook.
