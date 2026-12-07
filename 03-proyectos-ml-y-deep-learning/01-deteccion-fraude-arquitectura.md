# 01. Proyecto Aplicado: Arquitectura de Detección de Fraude

> **Dudas clave que resuelve:**
> - ¿Qué algoritmos, features y stack se usan en un sistema real de detección de fraude?
> - ¿Sirven modelos preentrenados de Hugging Face para fraude?
> - ¿Cómo se pasa del entrenamiento a la predicción en `<100 ms`?

---

## 1. Enfoque y Modelos en Producción

Un sistema real de fraude (tarjetas, pagos, seguros, e-commerce) casi nunca usa un solo modelo; combina capas:

1. **Motor de reglas rápidas:** Bloquea lo obvio al instante (listas negras, 10 intentos fallidos en 1 minuto).
2. **Clasificador tabular (núcleo principal):** **LightGBM**, **XGBoost** o **CatBoost**. Son el estándar de oro para datos tabulares: capturan combinaciones no lineales (monto alto + 3:00 a.m. + dispositivo nuevo + 4 intentos), toleran nulos y predicen en milisegundos.
3. **Detección de anomalías (no supervisado):** **Isolation Forest** o **Autoencoders** para detectar patrones de fraude *totalmente nuevos* que nunca aparecieron en los datos históricos (su score entra como alerta o como *feature* extra al modelo principal).
4. **Grafos (GNNs o features de red):** Detectan anillos de fraude (múltiples cuentas compartiendo IP, dispositivo, teléfono o dirección).
5. **Capa de decisión:** Convierte la probabilidad (`0` a `1`) en acción de negocio:
   - `score < 0.25` → **Aprobar**
   - `0.25 – 0.75` → **Pedir 2FA / OTP** o revisión manual
   - `score > 0.75` → **Bloquear**

### ¿Sirven modelos de Hugging Face para fraude?
- **Fraude en texto** (phishing, SMS/correos de estafa, reseñas falsas): **Sí**, Transformers como BERT, RoBERTa, DeBERTa o DistilBERT funcionan muy bien.
- **Fraude transaccional (tabular):** **No directamente.** Cada negocio tiene columnas y reglas propias (los datasets públicos de Kaggle incluso ocultan variables con PCA `V1..V28`). Aquí el estándar es entrenar tu propio **LightGBM / XGBoost / CatBoost**.

---

## 2. Feature Engineering (el 80% de la mejora)

En fraude, las *features* pesan más que cambiar de algoritmo:
- **Variables de velocidad (ventanas de tiempo):** cantidad de transacciones y monto acumulado en los últimos `5 min`, `1 hora` y `24 horas` por usuario/tarjeta/IP.
- **Desviación del historial del usuario:** monto actual vs. gasto promedio habitual, horario inusual, país distinto o cambio repentino de dispositivo.
- **Relaciones entre entidades:** cuántas tarjetas distintas se usaron desde el mismo dispositivo o IP.

> **Clave de arquitectura:** Como los árboles evalúan una fila a la vez (no tienen memoria), estas *features* de velocidad se precalculan y se leen en milisegundos desde un **Feature Store rápido (ej. Redis)** al momento de inferir.

---

## 3. Desbalanceo Extremo y Validación

El fraude suele ser `< 0.1% – 1%` del volumen total:
- Usa pesos por clase (`scale_pos_weight` / `class_weight`) durante el entrenamiento.
- Si aplicas submuestreo o SMOTE, hazlo **solo en train**, nunca en validación ni en test.
- **Split temporal obligatorio:** entrena con meses pasados y valida/prueba con el mes más reciente (nunca split aleatorio en producción) para evitar *data leakage*.
- **Etiquetas tardías y Concept Drift:** los contracargos (*chargebacks*) pueden tardar semanas en confirmarse y los atacantes cambian de táctica rápido → monitoreo continuo y reentrenamiento frecuente.

---

## 4. Stack Tecnológico Completo (Entrenamiento + Inferencia)

- **Datos y features:** Python (`pandas` / `polars`), SQL / `PySpark` para millones de registros.
- **Pipeline y baseline:** `scikit-learn` (`LogisticRegression` o `RandomForest` como baseline).
- **Modelo principal:** `LightGBM`, `XGBoost` o `CatBoost`.
- **Optimización, explicabilidad y tracking:** `Optuna` (hiperparámetros), **SHAP** (explicar al analista las 3 razones principales del bloqueo), **MLflow** / Vertex AI / SageMaker (versionado).
- **Inferencia en producción:**
  - Exportar modelo en formato nativo o **ONNX** (latencia en milisegundos).
  - **Tiempo real:** API con **FastAPI**, BentoML, Triton, Vertex AI Endpoints o SageMaker Endpoints.
  - **Batch:** jobs programados (auditorías/seguros).

---

## Orden recomendado para construirlo

1. **Baseline simple:** `LogisticRegression` o `LightGBM` con split temporal para tener una métrica real (`PR-AUC`).
2. **Iteración fuerte en features + LightGBM/XGBoost.**
3. **Calibración de probabilidades y ajuste de umbrales de negocio.**
4. **Explicabilidad (SHAP)** y, solo si el volumen lo justifica, sumar **Isolation Forest** o grafos.

Siguiente paso (manos al código): [02-deteccion-fraude-codigo-lightgbm.md](./02-deteccion-fraude-codigo-lightgbm.md).
