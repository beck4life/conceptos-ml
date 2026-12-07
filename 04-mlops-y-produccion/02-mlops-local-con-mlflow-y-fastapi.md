# 02. MLOps 100% Local y Gratuito (MLflow + FastAPI + Docker + KFP v2)

> **Dudas clave que resuelve:**
> - ¿Necesito un servidor o pagar nube para practicar MLOps hoy mismo?
> - ¿Qué stack open-source reemplaza a Vertex AI / SageMaker en local?
> - ¿Cómo se estructura un proyecto PoC de MLOps listo para entrevistas?

---

## 1. ¿Hace falta montar un servidor para practicar?

**No.** Todo el ciclo MLOps corre **100% local y gratis** en tu máquina:
- **MLflow UI** levanta su propio servidor local en `http://localhost:5000`.
- **FastAPI** levanta su servidor local en `http://localhost:8000` (con Swagger interactivo en `/docs`).
- **Kubeflow Pipelines (`kfp v2`)** tiene modo local (`kfp.local`) y compila exactamente el mismo YAML que usa Vertex AI Pipelines.

---

## 2. Mapa de Herramientas Locales vs. Nube

| Módulo en Vertex AI (GCP) | Equivalente Local / PoC | Equivalente Open-Source en Producción |
|---|---|---|
| Experiments & Model Registry | **MLflow** (backend SQLite `mlflow.db`) | MLflow (PostgreSQL + S3/GCS) o Weights & Biases |
| Vertex AI Pipelines | `run_pipeline.py` + `Makefile` o **`kfp v2` local** | Kubeflow Pipelines, Prefect o Airflow |
| Endpoints (Serving) | **FastAPI + Pydantic + Docker** | FastAPI / BentoML / KServe |
| Model Monitoring (Drift) | Tabla `prediction_logs` + `/metrics` + **PSI** | **Evidently AI** + Prometheus/Grafana |
| CI/CD | **GitHub Actions** (`ruff` + `pytest` + smoke test) | GitHub Actions / GitLab CI |

---

## 3. Estructura Tipo de un Proyecto PoC de MLOps

Esta estructura sirve tanto para riesgo crediticio como para detección de fraude (con frontend opcional en ReactTS):

```text
mlops-poc/
├── data/                    # Datos SQL / CSV (v1 y v2 con drift simulado)
├── ml/
│   ├── src/                 # ingest.py, features.sql, train.py, evaluate.py, drift.py
│   ├── pipelines/           # Pipeline en KFP v2 (compilable a Vertex AI)
│   └── tests/               # Tests del pipeline, quality gate y drift
├── backend/                 # FastAPI (/health, /model-info, /predict, /metrics)
├── frontend/                # (Opcional) React + TypeScript para probar predicciones y versión activa
├── .github/workflows/       # CI (linter, pytest, build)
├── Dockerfile               # Contenedor con HEALTHCHECK
├── docker-compose.yml       # Levanta MLflow + API (+ frontend) juntos
└── Makefile                 # Comandos simples: make pipeline, make mlflow, make serve, make test
```

---

## 4. Cómo Ejecutar 2 Ciclos Completos de MLOps en Local

### Ciclo 1 — Baseline (`v1`)
1. **Ingesta y Features:** Ejecutar SQL/script de validación de datos (esquema, nulos, balance).
2. **Entrenamiento + Tracking:** Correr `make pipeline` → compara modelos candidatos (ej. `LogisticRegression` vs. `RandomForest` o `LightGBM`), registra métricas en **MLflow**, verifica el **Quality Gate** (ej. `ROC-AUC >= 0.75` o `PR-AUC`) y registra la `v1`.
3. **Inspección y Serving:** Abrir MLflow UI (`localhost:5000`) y levantar la API (`localhost:8000/docs`).
4. **Probar endpoints:**
   - `GET /health` y `GET /model-info` (confirma `v1`).
   - `POST /predict` con caso de bajo riesgo, alto riesgo y payload inválido (`422` por Pydantic).
   - `GET /metrics` para verificar latencia y logs guardados en `prediction_logs`.

### Ciclo 2 — Quality Gate + Reentrenamiento (`v2`)
1. **Romper el Quality Gate a propósito:** Ejecutar el pipeline con un umbral imposible (ej. `MIN_ROC_AUC=0.95`) y verificar que **bloquea la promoción**.
2. **Reentrenar con nuevos datos/parámetros:** Generar dataset `v2` (o ajustar hiperparámetros), correr el pipeline y confirmar que se registra `v2` en el Registry.
3. **Promoción sin tocar la app:** Recargar el modelo en caliente (o apuntar el endpoint al nuevo artefacto) y comprobar en `/model-info` y `/predict` que la app ahora responde con `v2`.
4. **CI y Docker:** Correr `make lint && make test` y levantar todo con `docker-compose`.

---

## Ponlo en práctica

Si ya tienes tus repositorios PoC (`credit-risk-mlops` o `vertex-ai-mlops`), ejecuta los 2 ciclos completos hoy y asegúrate de poder explicar en 2 minutos:
1. Cómo evitas *training-serving skew* (`sklearn.Pipeline` empaquetado con `joblib`).
2. Qué hace tu *Quality Gate*.
3. Cómo actualizas `v1 → v2` sin redesplegar la aplicación.

Siguiente lectura: [03-mlops-en-vertex-ai-gcp.md](./03-mlops-en-vertex-ai-gcp.md).
