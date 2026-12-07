# 02. Ciclo de Vida de Machine Learning (ML Lifecycle) vs. SDLC

> **Duda clave que resuelve:** En ingeniería de software existe el SDLC (que empieza con levantamiento de requerimientos). ¿Cuál es el equivalente en Machine Learning y dónde encaja cada paso?

---

## 1. ¿Cómo se llama el equivalente al SDLC en ML?

En la industria se le conoce de tres formas:
- **ML Lifecycle (o MLLC):** El equivalente más directo al SDLC.
- **MLOps Lifecycle:** Cuando incluye automatización, despliegue, CI/CD/CT y monitoreo en producción (equivalente a DevOps).
- **CRISP-DM / CRISP-ML(Q):** El estándar metodológico clásico para proyectos de Ciencia de Datos y ML.

### Diferencia fundamental con el software tradicional
- En **software tradicional**, el comportamiento lo define tu **código**. Si el código no cambia, el sistema funciona igual hoy que en un año.
- En **Machine Learning**, el comportamiento lo definen el **código + los datos**. Aunque no toques el código, el mundo real cambia (*Data Drift* y *Concept Drift*), por lo que el ciclo es **experimental, iterativo y continuo**.

---

## 2. Las 7–8 Etapas del Ciclo de Vida de ML

```text
[1. Negocio / Problema]
          │
          ▼
[2. Recolección y EDA] ◄────────────────────────┐
          │                                     │
          ▼                                     │ (Si no cumple métricas
[3. Limpieza y Feature Engineering]             │  o hay drift en prod,
          │                                     │  el ciclo vuelve atrás)
          ▼                                     │
[4. Entrenamiento / Fine-Tuning]                │
          │                                     │
          ▼                                     │
[5. Evaluación del Modelo (Evals)] ─────────────┤
          │ (Pasa el Quality Gate)              │
          ▼                                     │
[6. Despliegue / Serving (MLOps)]               │
          │                                     │
          ▼                                     │
[7. Monitoreo y Reentrenamiento Continuo] ──────┘
```

### Etapa 1: Definición del problema (Problem Framing / Negocio → ML)
Equivalente al levantamiento de requerimientos:
- Traducir el objetivo de negocio a una tarea de ML (ej. *"reducir pérdidas por fraude"* → *"clasificación binaria con score de riesgo de 0 a 1"*).
- Definir métricas técnicas (PR-AUC, Recall) y de negocio (dinero ahorrado, máximo 1% de clientes bloqueados por error).
- Definir restricciones: latencia (`<100 ms` online vs. *batch* nocturno), explicabilidad y regulaciones.
- **Filtro crítico:** Validar si realmente necesitas ML o si reglas simples ya resuelven el 80% del problema.

### Etapa 2: Recolección y exploración de datos (Data Collection & EDA)
- Ubicar fuentes (bases de datos, logs, eventos, imágenes) y verificar si hay etiquetas confiables.
- Revisar calidad: nulos, duplicados, desbalanceo y posibles fugas de datos (*data leakage*).
- **Punto crítico:** En software siempre puedes programar una funcionalidad; en ML, si los datos no tienen señal, el proyecto no avanza.

### Etapa 3: Preparación de datos y Feature Engineering
- Limpieza, transformaciones (`Resize`/`Normalize` en imágenes; agregaciones temporales en fraude).
- División correcta en `Train / Validation / Test` (por fecha o por entidad/paciente).

### Etapa 4: Modelado y Experimentación (Training / Fine-Tuning)
- Construir primero un **baseline simple** (ej. Regresión Logística o árbol sencillo).
- Probar algoritmos más capaces (LightGBM, XGBoost, CNNs/ViT), ajustar hiperparámetros y registrar experimentos (ej. con MLflow o Vertex AI Experiments).
- Bucle constante con la Etapa 3: casi siempre crear mejores *features* aporta más que cambiar de algoritmo.

### Etapa 5: Evaluación del Modelo (Model Evaluation / Evals)
- Probar el modelo final sobre el conjunto **Test** (nunca visto).
- Ejecutar pruebas de métricas (Precision, Recall, Recall@K, PR-AUC, calibración, explicabilidad con SHAP/Grad-CAM) y elegir el **umbral de decisión** según el costo de negocio.
- Si no supera el estándar mínimo (*Quality Gate*), se vuelve a datos, features o entrenamiento.

### Etapa 6: Empaquetado y Despliegue (Model Deployment / MLOps)
- Automatizar el pipeline completo (preprocesamiento + modelo juntos para evitar *training-serving skew*).
- Exportar el artefacto (`.joblib`, `.pt`, `ONNX`) y exponerlo vía API (FastAPI / Vertex AI Endpoint / SageMaker) o job *batch*.
- Estrategias seguras: **Shadow Mode** (predice en silencio sobre tráfico real sin afectar decisiones), **Canary** (ej. 10% del tráfico) o **A/B Testing**.

### Etapa 7: Monitoreo y Reentrenamiento Continuo
- Vigilar latencia, errores, *Data Drift* y *Concept Drift*.
- Recolectar nuevas etiquetas reales y disparar ciclos de reentrenamiento periódicos o automáticos.

---

## Ponlo en práctica

1. Toma un proyecto que conozcas y mapea en 5 líneas qué harías en las etapas 1, 3, 5 y 7.
2. Recuerda: en entrevistas o diseño de sistemas, mencionar **baseline primero**, **evitar data leakage**, **Shadow/Canary deploy** y **monitoreo de drift** te diferencia inmediatamente de un enfoque puramente académico.
3. Siguiente lectura: [03-algoritmos-y-estadistica-practica.md](./03-algoritmos-y-estadistica-practica.md).
