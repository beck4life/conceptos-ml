# 01. Conceptos Esenciales de Machine Learning

> **Objetivo:** Dominar el vocabulario base de Machine Learning para entender cualquier arquitectura, código o conversación técnica sin perderte en la jerga.

---

## 1. Tipos de Aprendizaje

- **Aprendizaje Supervisado (Supervised Learning):** El modelo aprende a partir de datos etiquetados (entradas `X` con su respuesta correcta `y`).
  - *Ejemplos:* detección de fraude, predicción de precios, diagnóstico en radiografías.
- **Aprendizaje No Supervisado (Unsupervised Learning):** El modelo descubre patrones o anomalías en datos sin etiquetas.
  - *Ejemplos:* segmentación de clientes, detección de fraudes nuevos (anomalías).
- **Aprendizaje Semi-supervisado:** Combina pocos datos etiquetados con muchos sin etiquetar.
- **Aprendizaje por Refuerzo (Reinforcement Learning):** Un agente aprende tomando decisiones en un entorno mediante recompensas y penalizaciones.

---

## 2. Datos y Preprocesamiento

| Concepto | Qué es | Por qué importa |
|---|---|---|
| **Dataset** | Conjunto de datos para entrenar y evaluar | Sin datos con señal, ningún algoritmo funciona |
| **Features (`X`)** | Variables o columnas de entrada | Suelen pesar más que el algoritmo elegido |
| **Target / Label (`y`)** | Lo que el modelo intenta predecir | Define el tipo de tarea (clasificación o regresión) |
| **Feature Engineering** | Crear, transformar o seleccionar variables | Es donde suele estar el ~80% de la mejora en datos tabulares |
| **Scaling (Normalización/Estandarización)** | Poner variables numéricas en escalas similares (`[0,1]` o media `0`) | Crítico en Regresión Logística, k-NN y redes neuronales; no obligatorio en árboles |
| **Encoding** | Convertir categorías de texto a números (*One-Hot*, *Label Encoding*) | Los algoritmos solo operan con números |
| **Data Leakage (Fuga de datos)** | Información del test o del futuro se cuela en el entrenamiento | Error grave: produce métricas falsamente altas que fallan en producción |

### División de datos (Train / Validation / Test)
- **Train (~70–80%):** Datos con los que el modelo aprende.
- **Validation (~10–15%):** Datos para ajustar hiperparámetros, elegir el mejor modelo y detectar *overfitting*.
- **Test (~10–15%):** Datos **nunca vistos** para medir el rendimiento final real.

> **Regla de oro anti-leakage:** Si los datos dependen del tiempo (fraude, finanzas), haz **split temporal** (pasado = train, futuro = test). Si hay varios registros del mismo paciente/usuario (radiografías), divide **por paciente/usuario**, nunca al azar.

---

## 3. Entrenamiento y Optimización

- **Modelo:** Función matemática que mapea entradas (`X`) a salidas (`y`).
- **Parámetros:** Valores internos que el modelo aprende solo (ej. pesos de una regresión o red neuronal).
- **Hiperparámetros:** Configuraciones externas que tú defines antes de entrenar (ej. `learning_rate`, profundidad de árboles, número de épocas).
- **Función de Pérdida (Loss Function):** Mide qué tan equivocado está el modelo. Entrenar = minimizarla.
- **Descenso de Gradiente (Gradient Descent):** Algoritmo iterativo que ajusta parámetros para reducir el error.
- **Learning Rate:** Tamaño del paso en cada ajuste de parámetros.
- **Epoch y Batch Size:** Una *epoch* es una pasada completa por el dataset de entrenamiento; el *batch size* es cuántos ejemplos procesa antes de actualizar pesos.

---

## 4. Generalización y Problemas Comunes

- **Generalización:** Capacidad de predecir bien sobre datos nuevos.
- **Overfitting (Sobreajuste):** El modelo memoriza el ruido de *train* (rinde genial en *train*, mal en *test*).
- **Underfitting (Subajuste):** El modelo es demasiado simple y no captura el patrón (rinde mal en *train* y en *test*).
- **Bias-Variance Trade-off:**
  - *Alto sesgo (Bias)* → *underfitting*.
  - *Alta varianza (Variance)* → *overfitting*.
- **Regularización (L1/Lasso, L2/Ridge, Dropout):** Penaliza la complejidad para evitar *overfitting*.
- **Validación Cruzada (K-Fold Cross-Validation):** Divide los datos en `K` partes y entrena/evalúa `K` veces para obtener una estimación más confiable.

---

## 5. Tareas y Algoritmos Clásicos

- **Regresión (número continuo):** Regresión Lineal, Ridge/Lasso, Random Forest, XGBoost, LightGBM.
- **Clasificación (categoría/probabilidad):** Regresión Logística, k-NN, SVM, Árboles de Decisión, Random Forest, LightGBM/XGBoost/CatBoost, Redes Neuronales.
- **Clustering (agrupamiento sin etiquetas):** K-Means, DBSCAN, Clustering Jerárquico.
- **Reducción de Dimensionalidad:** PCA, t-SNE, UMAP.
- **Ensemble Learning:** Combinar múltiples modelos (*Bagging* como Random Forest; *Boosting* como XGBoost/LightGBM).

---

## 6. Conceptos Clave en Producción (MLOps)

- **Pipeline de ML:** Flujo automatizado y reproducible (ingesta → preprocesamiento → entrenamiento → evaluación → despliegue).
- **Inferencia:** Usar el modelo entrenado para predecir sobre datos nuevos (en tiempo real o *batch*).
- **Data Drift:** Cambia la distribución estadística de los datos de entrada con el tiempo.
- **Concept Drift:** Cambia la relación entre las entradas y el objetivo (ej. los defraudadores cambian de táctica).

---

## Ponlo en práctica (Checklist rápido)

1. Elige un problema real (ej. fraude bancario o diagnóstico médico) y responde mentalmente:
   - ¿Es supervisado o no supervisado?
   - ¿Cuáles serían tus `X` (features) y tu `y` (target)?
   - ¿Cómo evitarías *data leakage* al dividir train/val/test?
2. Continúa con [02-ciclo-de-vida-ml-vs-sdlc.md](./02-ciclo-de-vida-ml-vs-sdlc.md).
