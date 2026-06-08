
# 🚢 Tarea: Investigación de Análisis Exploratorio de Datos (EDA)

========================================================================================

### 1. ¿Qué es el EDA y cuál es su propósito en el análisis de datos?
El Análisis Exploratorio de Datos (EDA) es la etapa inicial e indispensable donde el analista examina, limpia y resume un conjunto de datos antes de aplicar cualquier modelo matemático o de Machine Learning.

Su propósito principal es:
* Entender la estructura y distribución de los datos.
* Identificar las variables clave para el problema a resolver.
* Detectar anomalías, errores o datos faltantes.
* Comprobar suposiciones iniciales y descubrir patrones ocultas.

========================================================================================

### 2. ¿Qué tipos de datos existen en un EDA?
En un análisis exploratorio, las variables se clasifican en dos grandes familias:

A) Cualitativos (Categóricos): Representan etiquetas o cualidades.
   - Nominal: Sin orden implícito. Ej: Sexo (male, female) o Puerto (C, Q, S).
   - Ordinal: Siguen un orden lógico. Ej: Pclass (1ra, 2da, 3ra clase).

B) Cuantitativos (Numéricos): Representan cantidades medibles.
   - Discreto: Valores enteros contables. Ej: SibSp (número de hermanos/cónyuges).
   - Continuo: Valores decimales medibles. Ej: Age (22.5 años) o Fare (precio del ticket).

========================================================================================

### 3. ¿Cuál es la diferencia entre análisis univariado, bivariado y multivariado?
La diferencia radica estrictamente en el número de variables analizadas a la vez:

* Análisis Univariado: Se enfoca en una sola variable de forma aislada para conocer su distribución (ej. el recuento total de sobrevivientes o un histograma de edades).
* Análisis Bivariado: Examina la relación entre dos variables para ver cómo interactúan (ej. cruzar la supervivencia con el género para ver si las mujeres sobrevivieron más).
* Análisis Multivariado: Estudia la interacción simultánea entre tres o más variables para descubrir patrones complejos (ej. analizar la supervivencia cruzando edad, sexo y clase social al mismo tiempo).

========================================================================================

### 4. ¿Qué es la estadística descriptiva?
Es la rama de la estadística que se encarga de recopilar, organizar, resumir y presentar un conjunto de datos de manera informativa. Nos describe exactamente lo que hay en la muestra utilizando:
* Medidas de tendencia central: Media (promedio), mediana (dato del centro) y moda (el más repetido).
* Medidas de dispersión: Desviación estándar (qué tan alejados están los datos del promedio), varianza, mínimos y máximos.

========================================================================================

### 5. ¿Qué es la limpieza de datos y qué tareas suelen incluirse?
Es el proceso de detectar, corregir o eliminar registros corruptos, incorrectos, duplicados o irrelevantes de un dataset.

Las tareas principales incluyen:
* Manejo de valores nulos: Decidir si eliminar los registros vacíos o rellenarlos con la mediana o moda (imputación).
* Eliminación de duplicados: Borrar filas repetidas por error.
* Tratamiento de outliers (valores atípicos): Detectar datos extremos que distorsionan las estadísticas.
* Normalización: Asegurar que los formatos de texto sean consistentes (ej. unificar "M" y "Masculino").

========================================================================================

### 6. ¿Qué papel juegan las librerías pandas, matplotlib y seaborn en un EDA?
* pandas: Es el motor de manipulación. Permite estructurar datos en tablas (DataFrames), limpiar filas, filtrar variables y calcular estadísticas básicas.
* matplotlib: Es la librería madre de gráficos. Ofrece control total sobre títulos, etiquetas, ejes, leyendas y colores.
* seaborn: Está construida sobre Matplotlib y optimizada para gráficos estadísticos avanzados (como heatmaps) con un diseño visualmente atractivo de forma automática.

========================================================================================

### 7. ¿Qué es una matriz de correlación y para qué sirve en el EDA?
Es una tabla que muestra la fuerza y dirección de la relación lineal entre todas las variables numéricas, en una escala de -1.00 a 1.00.
* ¿Para qué sirve? Permite identificar rápidamente qué variables se mueven juntas (correlación positiva) o de forma inversa (correlación negativa). Por ejemplo, ver si pagar un ticket más alto (Fare) se relaciona con sobrevivir.

========================================================================================

### 8. ¿Qué son los outliers y qué métodos existen para detectarlos y tratarlos?
Un outlier es un dato que se aleja drásticamente del patrón general del resto de las observaciones (ej. un ticket de 500 USD cuando el promedio era de 15 USD).

* Métodos de detección: Visuales (usando diagramas de caja / Boxplots) o matemáticos (usando el Rango Intercuartílico - IQR o el Z-Score).
* Métodos de tratamiento: Eliminar el dato (si es un error de sistema), transformarlo matemáticamente (usando logaritmos) o conservarlo si representa un caso real importante (como pasajeros ricos de primera clase).

========================================================================================

### 9. ¿Qué es hypothesis testing y para qué sirve en el EDA?
El Testeo de Hipótesis es un procedimiento matemático formal para evaluar si un patrón que vemos en nuestros gráficos es una regla real y representativa de la población, o si simplemente ocurrió por pura casualidad estadística.
* ¿Para qué sirve? Valida científicamente nuestras sospechas visuales (ej. demostrar estadísticamente si la regla de "mujeres y niños primero" fue real o un evento aleatorio).
