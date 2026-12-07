# 04. Comparativa MLOps en la Nube (AWS vs. Azure vs. GCP) y Arquitectura de Producción

> **Dudas clave que resuelve:**
> - ¿Qué herramientas MLOps tienen AWS y Azure y cómo se comparan con Vertex AI (GCP)?
> - ¿Cómo se lleva un PoC local de MLOps a producción real en AWS (especialmente en banca)?

---

## 1. Comparativa de Herramientas MLOps por Etapa

| Capacidad / Etapa | AWS | Azure | GCP (Vertex AI) |
|---|---|---|---|
| **Plataforma central** | **Amazon SageMaker** | **Azure Machine Learning** | **Vertex AI** |
| **Orquestación de pipelines** | SageMaker Pipelines, AWS Step Functions | Azure ML Pipelines, Azure Data Factory | Vertex AI Pipelines (KFP v2) |
| **Experiment Tracking** | SageMaker Experiments, **Managed MLflow** | Azure ML Tracking (nativo MLflow) | Vertex AI Experiments |
| **Model Registry** | SageMaker Model Registry | Azure ML Model Registry | Vertex AI Model Registry |
| **Feature Store** | SageMaker Feature Store | Azure ML Managed Feature Store | Vertex AI Feature Store |
| **Despliegue / Serving** | SageMaker Endpoints (real-time, batch, serverless), EKS | Managed Online & Batch Endpoints, AKS | Vertex AI Endpoints, Batch Predictions |
| **Monitoreo y Drift** | SageMaker Model Monitor, CloudWatch | Azure ML Model Monitoring, Azure Monitor | Vertex AI Model Monitoring |
| **Explicabilidad y Sesgo** | SageMaker Clarify (SHAP) | Responsible AI Dashboard | Vertex Explainable AI |
| **CI/CD** | CodePipeline, CodeBuild, GitHub Actions | Azure DevOps Pipelines, GitHub Actions | Cloud Build, GitHub Actions |
| **Datos / ETL** | S3, AWS Glue, Amazon EMR | ADLS Gen2, Azure Databricks, Fabric | BigQuery, Cloud Storage, Dataflow |
| **Contenedores** | Amazon ECR, EKS / ECS Fargate | Azure Container Registry (ACR), AKS | Artifact Registry, GKE / Cloud Run |
| **LLMOps / GenAI** | Amazon Bedrock, SageMaker JumpStart | Azure AI Foundry (Prompt Flow) | Vertex AI Studio / Model Garden |
| **IaC** | CloudFormation, AWS CDK, Terraform | Bicep, ARM Templates, Terraform | Terraform |

---

## 2. Cómo Llevar tu PoC Local a Producción (Arquitectura AWS)

No reescribes la lógica de ML; reemplazas cada pieza local por su equivalente gestionado:

```text
[Core Bancario / RDS / Redshift]
        │  (features.sql)
        ▼
[Orquestador: Airflow / AWS Step Functions] ──► reentrenamiento programado o por drift
        │
        ▼
[Training Job: SageMaker / AWS Batch / ECS Task] (tracking + Quality Gate)
        │
        ▼
[MLflow Server (ECS + RDS + S3) o SageMaker Managed MLflow] ──► Registry (Staging → Prod)
        │
        ▼  (CI/CD: GitHub Actions → build Docker → AWS ECR)
[Serving API: FastAPI en ECS Fargate / EKS o SageMaker Endpoint] ◄── ALB + API Gateway + Auth
        │
        ├──► Logs de predicciones (RDS / S3 / Kinesis)
        └──► Monitoreo: CloudWatch (latencia/5xx) + Evidently / PSI (Data Drift)
```

### Despliegue real sin caídas
1. Cambio de código o alerta de drift dispara el pipeline.
2. El modelo nuevo pasa el **Quality Gate** (supera umbral mínimo y al modelo actual).
3. Se registra como `Staging`, se valida automáticamente y pasa a `Production`.
4. La API actualiza tráfico con **Blue/Green** o **Canary** (ej. 10% al modelo nuevo; si latencia o errores suben, *rollback* automático).

---

## 3. Tres Claves que Siempre Preguntan en Entrevistas (y Banca)

1. **Seguridad y privacidad:** VPC privada (API no expuesta a internet público), secretos en *Secrets Manager*, cifrado en tránsito (TLS) y reposo (KMS), sin PII innecesario en logs.
2. **Trazabilidad y auditoría:** Guardar `model_version`, `timestamp`, inputs y decisión (`APPROVE`/`MANUAL_REVIEW`/`REJECT`) para explicar a reguladores por qué se rechazó un crédito meses después.
3. **Closed-loop retraining:** Cuando el *data drift* o el desempeño real (impagos confirmados a 30/60/90 días) cae bajo umbral, se dispara alerta y un nuevo ciclo de entrenamiento.

> **Respuesta ganadora de entrevista — "¿SageMaker o stack custom (FastAPI + Docker + MLflow en ECS)?":**
> *"Para acelerar time-to-market con gobernanza, registro y monitoreo integrados, usaría **Amazon SageMaker** (aprovechando su soporte nativo de MLflow). Si el equipo necesita máximo control de costos o lógica de negocio compleja en la API, desplegaría **FastAPI + Docker en ECS Fargate** consumiendo modelos versionados desde MLflow / S3."*

Siguiente módulo (IA Generativa, RAG y Sistemas Multiagente): [01-rag-con-pdf-paso-a-paso.md](../05-ia-generativa-rag-y-agentes/01-rag-con-pdf-paso-a-paso.md).
