# 03. MLOps en Google Cloud con Vertex AI

> **Dudas clave que resuelve:**
> - ¿Qué componentes ofrece Vertex AI para MLOps end-to-end?
> - ¿Se puede usar sin facturación? ¿Cómo evitar cobros altos?
> - ¿Se maneja desde consola (`gcloud ai`)? ¿El entrenamiento debe ocurrir dentro de Vertex AI?

---

## 1. Componentes Clave de Vertex AI

Vertex AI es la plataforma gestionada de GCP que cubre todo el ciclo MLOps:

- **Vertex AI Pipelines:** Orquestación serverless (CI/CD/CT) compatible con **Kubeflow Pipelines (KFP v2)** y TFX.
- **Vertex AI Feature Store:** Centraliza y sirve *features* de forma consistente entre entrenamiento e inferencia online/batch.
- **Vertex AI Experiments & ML Metadata:** Tracking de hiperparámetros, métricas, datasets y linaje completo.
- **Vertex AI Model Registry:** Versionamiento de modelos con aliases (`champion` / `challenger`) y aprobaciones.
- **Vertex AI Endpoints & Batch Predictions:** Serving online con autoescalado y *traffic split* (Canary / A/B testing), o inferencia masiva por lotes.
- **Vertex AI Model Monitoring:** Detecta *data drift*, *concept drift* y *training-serving skew*, y dispara alertas o reentrenamientos.
- **LLMOps / GenAI:** Evaluación de LLMs, fine-tuning gestionado y Model Garden.

> **Trade-off:** Reduce drásticamente la carga operativa (no administras clústeres de Kubernetes/Kubeflow), pero introduce cierto *vendor lock-in* con GCP. Para mantener portabilidad, usa estándares abiertos como **KFP v2** y **contenedores Docker propios**.

---

## 2. Facturación y Control de Costos

- **¿Funciona sin facturación?** **No.** Activar la API de Vertex AI exige tener *billing* habilitado en el proyecto de GCP.
- **Cómo practicar sin gastar dinero real:**
  1. **Free Trial de GCP:** $300 USD gratis por 90 días (sobra para varios proyectos).
  2. **Google Cloud Skills Boost:** Entornos temporales con facturación ya cubierta.
  3. **Desarrollo local primero:** Construir con `kfp v2` + `FastAPI` + `Docker` en modo dual (`local` vs. `vertex`) y conectar GCP solo al final.
- **Regla #1 de costos:** **Haz `undeploy` o borra el Vertex AI Endpoint al terminar tus pruebas.** El Endpoint mantiene una VM encendida 24/7 y es lo que más cobra. Usa CPU (`e2-standard-4` / `n1-standard-2`) para modelos tabulares sin GPU.

---

## 3. Manejo desde Consola (`gcloud ai`)

Vertex AI se controla por completo desde terminal (y desde Python con `google-cloud-aiplatform` o Terraform para IaC):

```bash
# 1. Configurar proyecto y habilitar APIs
gcloud config set project TU_PROJECT_ID
gcloud services enable aiplatform.googleapis.com artifactregistry.googleapis.com

# 2. Listar modelos en Model Registry
gcloud ai models list --region=us-central1

# 3. Crear un Endpoint estable
gcloud ai endpoints create \
  --region=us-central1 \
  --display-name=fraud-detection-endpoint

# 4. Desplegar una versión en ese Endpoint (sin tocar tu app)
gcloud ai endpoints deploy-model ENDPOINT_ID \
  --region=us-central1 \
  --model=MODEL_ID \
  --display-name=fraud-v1 \
  --machine-type=n1-standard-2 \
  --traffic-split=0=100

# 5. Probar predicción online desde consola
gcloud ai endpoints predict ENDPOINT_ID \
  --region=us-central1 \
  --json-request=request.json

# 6. Lanzar un Custom Training Job
gcloud ai custom-jobs create \
  --region=us-central1 \
  --display-name=fraud-train-v1 \
  --worker-pool-spec=machine-type=n1-standard-4,replica-count=1,container-image-uri=REGION-docker.pkg.dev/PROJECT/REPO/trainer:latest
```

*(Para lanzar pipelines KFP v2 compilados a YAML, registrar métricas en Experiments o configurar Model Monitoring, suele ser más cómodo usar el SDK de Python `google-cloud-aiplatform`).*

---

## 4. ¿El entrenamiento debe suceder dentro de Vertex AI?

**No es obligatorio.** Vertex AI es modular:
- **Opción 1 — Híbrido (entrenar fuera):** Entrenas en local, CI/CD o Spark, subes el artefacto (`.joblib`, `ONNX`, `SavedModel`) a Cloud Storage y lo importas en **Model Registry** solo para desplegarlo y monitorearlo.
- **Opción 2 — Dentro de Vertex AI (estándar en producción):** Usas **Custom Training** o **Vertex AI Pipelines** (con tu `Dockerfile.trainer`). Ventajas: cómputo bajo demanda (se apaga solo al terminar), trazabilidad automática de linaje, datos sensibles dentro de tu VPC y reentrenamiento continuo (CT).

> **Tip real de compatibilidad en Serving:** Cuando uses modelos entrenados con versiones recientes de `scikit-learn` o con `ColumnTransformer` por nombres de columna, evita los contenedores preconstruidos desactualizados de Vertex AI; empaqueta tu propio **Custom Prediction Container** (un `Dockerfile` ligero con `/health` y `/predict` en el puerto `8080`).

Siguiente lectura: [04-comparativa-nubes-aws-azure-gcp.md](./04-comparativa-nubes-aws-azure-gcp.md).
