# Conceptos Básicos Importantes de Machine Learning (ML)

Esta guía reúne los conceptos fundamentales de Machine Learning organizados por área para consulta rápida y estudio.

---

## 1. Tipos de Aprendizaje

- **Aprendizaje Supervisado (Supervised Learning):** El modelo aprende a partir de datos etiquetados (entradas con su respuesta correcta). Ejemplos: predicción de precios, detección de fraude.
- **Aprendizaje No Supervisado (Unsupervised Learning):** El modelo encuentra patrones o estructuras en datos sin etiquetas. Ejemplos: segmentación de clientes, detección de anomalías.
- **Aprendizaje Semi-supervisado (Semi-supervised Learning):** Combina una pequeña cantidad de datos etiquetados con una gran cantidad de datos sin etiquetar.
- **Aprendizaje por Refuerzo (Reinforcement Learning):** Un agente aprende a tomar decisiones interactuando con un entorno mediante recompensas y penalizaciones.

---

## 2. Datos y Preprocesamiento

- **Dataset:** Conjunto de datos utilizado para entrenar y evaluar un modelo.
- **Features (Características / Variables de entrada):** Atributos o columnas que describen cada observación (X).
- **Target / Label (Variable objetivo / Etiqueta):** Valor que el modelo intenta predecir (y).
- **División de datos (Train / Validation / Test Split):**
  - **Train (Entrenamiento):** Datos con los que el modelo aprende.
  - **Validation (Validación):** Datos para ajustar hiperparámetros y elegir el mejor modelo.
  - **Test (Prueba):** Datos nunca vistos usados para medir el rendimiento final real.
- **Feature Engineering:** Proceso de crear, transformar o seleccionar variables para mejorar el desempeño del modelo.
- **Normalización y Estandarización (Scaling):** Ajustar la escala de las variables numéricas (por ejemplo, rango `[0, 1]` o media `0` y desviación estándar `1`) para que ninguna domine por su magnitud.
- **Encoding (Codificación):** Convertir variables categóricas en números (ej. *One-Hot Encoding*, *Label Encoding*).
- **Data Leakage (Fuga de datos):** Error grave que ocurre cuando información del conjunto de prueba o del futuro se filtra en el entrenamiento, produciendo métricas artificialmente altas que fallan en producción.

---

## 3. Entrenamiento y Optimización

- **Modelo:** Función matemática que aprende a mapear entradas (`X`) a salidas (`y`).
- **Parámetros:** Valores internos que el modelo aprende automáticamente durante el entrenamiento (ej. pesos en una regresión o red neuronal).
- **Hiperparámetros:** Configuraciones externas definidas antes de entrenar (ej. tasa de aprendizaje, profundidad de un árbol, número de vecinos `k`).
- **Función de Pérdida (Loss / Cost Function):** Mide qué tan equivocadas son las predicciones del modelo respecto a los valores reales. Entrenar consiste en minimizarla.
- **Descenso de Gradiente (Gradient Descent):** Algoritmo de optimización iterativo que ajusta los parámetros en dirección opuesta al gradiente para reducir el error.
- **Learning Rate (Tasa de aprendizaje):** Tamaño del paso que da el optimizador al actualizar los parámetros.
- **Epoch y Batch Size:** En entrenamiento iterativo, una *epoch* es una pasada completa por todo el dataset de entrenamiento y el *batch size* es la cantidad de ejemplos procesados antes de actualizar los pesos.

---

## 4. Generalización y Problemas Comunes

- **Generalización:** Capacidad del modelo de hacer buenas predicciones sobre datos nuevos que nunca vio.
- **Overfitting (Sobreajuste):** El modelo memoriza el ruido de los datos de entrenamiento; tiene muy buen desempeño en *train*, pero malo en *test*.
- **Underfitting (Subajuste):** El modelo es demasiado simple y no logra capturar los patrones de los datos; rinde mal tanto en *train* como en *test*.
- **Trade-off Sesgo-Varianza (Bias-Variance Trade-off):**
  - **Alto sesgo (Bias):** Suposiciones demasiado simples -> *underfitting*.
  - **Alta varianza (Variance):** Demasiada sensibilidad a los datos de entrenamiento -> *overfitting*.
- **Regularización (L1 / Lasso, L2 / Ridge, Dropout):** Técnicas que penalizan la complejidad del modelo para prevenir el *overfitting*.
- **Validación Cruzada (Cross-Validation / K-Fold):** Divide los datos en `K` partes y entrena/evalúa `K` veces para obtener una estimación más robusta del rendimiento.

---

## 5. Tareas Principales y Algoritmos Clásicos

- **Regresión:** Predecir un valor numérico continuo (ej. precio de una casa).
  - *Algoritmos:* Regresión Lineal, Ridge/Lasso, Árboles de Regresión, Random Forest, Gradient Boosting (XGBoost, LightGBM).
- **Clasificación:** Predecir una categoría discreta (ej. spam / no spam).
  - *Algoritmos:* Regresión Logística, k-NN, SVM, Árboles de Decisión, Random Forest, XGBoost, Redes Neuronales.
- **Clustering (Agrupamiento):** Agrupar datos similares sin etiquetas previas.
  - *Algoritmos:* K-Means, DBSCAN, Clustering Jerárquico.
- **Reducción de Dimensionalidad:** Reducir el número de variables conservando la mayor información posible.
  - *Algoritmos:* PCA, t-SNE, UMAP.
- **Ensemble Learning (Ensambles):** Combinar múltiples modelos para mejorar la precisión (ej. *Bagging* como Random Forest y *Boosting* como XGBoost).

---

## 6. Métricas de Evaluación

### Clasificación
- **Matriz de Confusión:** Tabla que muestra Verdaderos Positivos (TP), Falsos Positivos (FP), Verdaderos Negativos (TN) y Falsos Negativos (FN).
- **Accuracy (Exactitud):** Porcentaje total de aciertos. Puede ser engañosa en datasets desbalanceados.
- **Precision (Precisión):** De todos los casos predichos como positivos, cuántos lo son realmente (`TP / (TP + FP)`).
- **Recall (Sensibilidad):** De todos los positivos reales, cuántos detectó el modelo (`TP / (TP + FN)`).
- **F1-Score:** Media armónica entre *Precision* y *Recall*; útil cuando hay clases desbalanceadas.
- **ROC-AUC:** Mide la capacidad del modelo para distinguir entre clases en distintos umbrales de probabilidad.

### Regresión
- **MAE (Mean Absolute Error):** Promedio del error absoluto; fácil de interpretar en las mismas unidades del target.
- **MSE (Mean Squared Error):** Promedio del error al cuadrado; penaliza más los errores grandes.
- **RMSE (Root Mean Squared Error):** Raíz cuadrada del MSE; en las mismas unidades que el target.
- **R² (Coeficiente de Determinación):** Proporción de la varianza de la variable objetivo explicada por el modelo.

---

## 7. Conceptos Clave en Producción (MLOps)

- **Pipeline de ML:** Flujo automatizado y reproducible que abarca ingestión de datos, preprocesamiento, entrenamiento, evaluación y despliegue.
- **Inferencia:** Proceso de usar un modelo ya entrenado para generar predicciones sobre datos nuevos (en tiempo real o por lotes/*batch*).
- **Data Drift:** Cambio en la distribución estadística de los datos de entrada a lo largo del tiempo.
- **Concept Drift:** Cambio en la relación entre las variables de entrada y la variable objetivo (el patrón del mundo real cambió).
