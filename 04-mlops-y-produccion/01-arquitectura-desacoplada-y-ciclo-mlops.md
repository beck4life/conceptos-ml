# 01. Arquitectura Desacoplada y Ciclo MLOps

> **Dudas clave que resuelve:**
> - ¿El despliegue de la aplicación y el reentrenamiento del modelo son dos sistemas separados?
> - ¿Es posible actualizar un modelo (`v1 → v2`) sin redesplegar la aplicación?
> - ¿Conviene usar Google Colab o Jupyter para entrenar modelos en MLOps?

---

## 1. El principio de oro: Desacoplamiento App vs. Modelo

Sí, en una arquitectura MLOps bien diseñada son **dos sistemas independientes con ciclos de vida separados**:

```text
[App / Backend (CI/CD tradicional)]         [Sistema MLOps (CT/CD de modelos)]
  • No guarda el .pkl/.onnx dentro            • Pipeline reentrena (calendario o drift)
  • Llama siempre a una URL fija              • Evalúa con Quality Gate (ej. PR-AUC / ROC-AUC)
         │                                    • Registra nueva versión (v2) en Model Registry
         └──────────────► [Endpoint Estable / Inference Service] ◄──┘
                           (cambia tráfico v1 → v2: 90/10 → 100%)
```

- **Resultado:** Puedes reentrenar, evaluar y promover `v1 → v2` **sin tocar ni redesplegar la aplicación**.
- **¿Cuándo SÍ tendrías que redesplegar la aplicación?** Solo si cambia el **contrato (schema)** entre ambos (por ejemplo, si el nuevo modelo exige una *feature* nueva que la app no envía, o cambia el formato de respuesta). Incluso eso se minimiza usando un **Feature Store**, donde la app solo envía un `user_id` y el servicio de inferencia busca las *features*.
- *(Excepción: embeber el modelo dentro de la app solo se hace en edge/móviles o latencia extrema).*

---

## 2. Ciclo Automatizado de MLOps en 5 Pasos

1. **Datos y validación:** Ingesta (ej. SQL / BigQuery) + verificación de esquema, tipos, nulos y balance antes de entrenar.
2. **Entrenamiento y tracking:** Empaquetar preprocesamiento + modelo juntos (ej. `sklearn.Pipeline`) para evitar *training-serving skew*, registrando parámetros, métricas y artefactos (MLflow / Vertex AI Experiments).
3. **Quality Gate y versionamiento:** Comparar candidatos; solo si el ganador supera un umbral mínimo (y/o mejora al `champion` actual), se promueve en el **Model Registry**. Si no pasa, el pipeline se bloquea.
4. **Despliegue como servicio (CD):** Exponer el modelo detrás de un endpoint estable (FastAPI + Docker, Vertex AI Endpoint o SageMaker Endpoint), idealmente con **Canary** o **Blue/Green** y CI automatizado (`pytest`, linter, build Docker).
5. **Monitoreo y reentrenamiento (CT):** Guardar logs de predicciones (`model_version`, latencia, payload, decisión), vigilar **Data Drift** (ej. PSI / Evidently / Model Monitor) y disparar un nuevo ciclo de entrenamiento cuando el modelo se degrada.

---

## 3. ¿Colab / Jupyter para entrenar modelos en MLOps?

Regla práctica: **Notebooks para explorar; scripts y pipelines para entrenar.**

| Entorno | Cuándo usarlo | Cuándo NO usarlo |
|---|---|---|
| **Jupyter Local / VS Code** | Ideal para empezar gratis: Git integrado, fácil pasar a `.py`, y puedes lanzar jobs a la nube con `gcloud auth application-default login` | Entrenamientos pesados que superan tu RAM/GPU local |
| **Colab / Colab Enterprise** | Exploración (EDA), pruebas rápidas (minutos), datasets que caben en memoria. *Colab Enterprise* ya integra IAM, BigQuery y GCS | Entrenamiento "real" de producción: difícil de versionar en Git, testear y automatizar |
| **Vertex AI Workbench** | JupyterLab persistente en GCP cuando necesitas más RAM/GPU o que los datos no salgan de la nube *(apagar al terminar para no pagar)* | Ejecuciones desatendidas recurrentes |
| **Scripts `.py` + Docker + Pipelines** | **Estándar MLOps:** código modular (`preprocess.py`, `train.py`, `evaluate.py`), tests con `pytest`, imagen Docker y ejecución serverless/programada | Exploración visual interactiva inicial |

---

## Ponlo en práctica

1. Piensa en cómo demostrarías el desacoplamiento en una demo:
   - Levantas tu API/Frontend mostrando `model_version: v1`.
   - Corres el pipeline de reentrenamiento para generar `v2`.
   - Refrescas o envías otra petición y la app ahora responde con `model_version: v2` **sin reiniciar ni redesplegar la app**.
2. Siguiente lectura: [02-mlops-local-con-mlflow-y-fastapi.md](./02-mlops-local-con-mlflow-y-fastapi.md).
