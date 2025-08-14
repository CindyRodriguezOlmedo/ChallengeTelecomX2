# 📊 Telecom X – Parte 2: Predicción de Cancelación de Clientes (Churn)

## 🎯 Propósito del Proyecto
El objetivo principal de este proyecto es construir modelos predictivos que permitan anticipar qué clientes tienen mayor probabilidad de cancelar sus servicios (churn) en Telecom X. Esto ayuda a la empresa a implementar estrategias de retención focalizadas y reducir pérdidas por cancelaciones.

---

## 🗂️ Estructura del Proyecto
- `TelecomX_Parte2_Analisis.ipynb`: Cuaderno principal de análisis y modelado.
- `TelecomX_data_tratado.csv`: Archivo CSV con los datos tratados y limpios de la Parte 1 del desafío.
- `Predicciones_TelecomX_Parte2.csv`: Resultados de predicciones realizadas por los modelos.
- Carpeta `visualizaciones/` (opcional): Contiene gráficos generados durante el análisis exploratorio y de importancia de variables.

Enlace al cuaderno en Colab: [Telecom X Parte 2](https://colab.research.google.com/drive/1yqbb-yMoDGroETU2ap-tYV2zsI6CrR4m?usp=sharing)

---

## 🧹 Preparación de Datos
1. **Clasificación de variables**:
   - Variables categóricas: `gender`, `partner`, `dependents`, `phoneservice`, `multiplelines`, `internetservice`, `onlinesecurity`, `onlinebackup`, `deviceprotection`, `techsupport`, `streamingtv`, `streamingmovies`, `contract`, `paperlessbilling`, `paymentmethod`.
   - Variables numéricas: `seniorcitizen`, `tenure`, `charges.monthly`, `charges.total`, `charges_daily_est`, `charges_total_daily_est`, `n_services`.

2. **Tratamiento de datos**:
   - Eliminación de columnas irrelevantes (`customerid`).
   - Codificación de variables categóricas mediante one-hot encoding.
   - Separación de los datos en conjuntos de entrenamiento (80%) y prueba (20%) con estratificación según la variable `churn`.

3. **Normalización/Estandarización**:
   - Para Regresión Logística, se aplicó escalado estándar a variables numéricas.
   - Random Forest no requiere normalización, por lo que se utiliza directamente.

---

## 📊 Análisis Exploratorio (EDA)
- Se visualizaron distribuciones de las variables categóricas y numéricas.
- Se analizaron relaciones importantes con la cancelación (`churn`) mediante boxplots y gráficos de barras.
- Ejemplo de insights:
  - Clientes con contratos de menor duración presentan mayor probabilidad de churn.
  - El número de servicios contratados y el total de cargos diarios estimados influyen en la cancelación.

---

## 🤖 Modelado Predictivo
Se entrenaron dos modelos principales:

1. **Random Forest**
   - Sin normalización.
   - Parámetros: `n_estimators=150`, `max_depth=8`.
   - Métricas:
     - Accuracy: ~0.79
     - Mejor desempeño general en F1-score y AUC.
   - Variables más importantes: duración del contrato, cargos totales, número de servicios.

2. **Regresión Logística**
   - Con normalización de variables.
   - Parámetro: `max_iter=1000` para asegurar convergencia.
   - Accuracy similar a Random Forest, pero menor capacidad de capturar la clase minoritaria (`churn=1`).

**Evaluación de modelos**:
- Se utilizaron métricas: Accuracy, Precision, Recall, F1-score y matriz de confusión.
- Curvas ROC y Precision-Recall para evaluar discriminación y desempeño ante clase desbalanceada.
- Conclusión: Random Forest es más robusto para predecir churn en este conjunto de datos.

---

## 📈 Visualizaciones
- Matriz de confusión para cada modelo.
- Gráficos de importancia de variables (Random Forest y coeficientes en Regresión Logística).
- Curvas ROC y Precision-Recall.
- Insights de EDA representados mediante boxplots y barras.

---

## ⚙️ Instrucciones para Ejecutar
1. Clonar el repositorio o abrir el cuaderno en Colab.
2. Asegurarse de tener las librerías necesarias instaladas:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
3. Cargar el archivo de datos tratados (TelecomX_data_tratado.csv) en el entorno de Colab o desde GitHub.

4. Ejecutar todas las celdas del cuaderno en orden para reproducir los resultados y gráficos.

## 📝 Conclusiones y Recomendaciones

El modelo de Random Forest identificó los principales factores que influyen en la cancelación: duración del contrato, cargos totales y número de servicios contratados.

La empresa debería priorizar acciones de retención en clientes con mayor riesgo de churn según las variables más influyentes.

Para mejorar la predicción futura, se recomienda mantener actualizados los datos y explorar técnicas de balanceo de clases más avanzadas si cambia la proporción de cancelaciones.

Validación temporal por cohortes si se dispone de información de fechas de alta de clientes.
