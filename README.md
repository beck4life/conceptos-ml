# Ruta de Aprendizaje Práctica: Machine Learning, MLOps e IA Aplicada

Este repositorio reorganiza todas tus notas y conversaciones en un **tutorial progresivo de 5 módulos**, diseñado para que absorbas los conceptos rápido y los pongas en práctica de inmediato.

---

## Cómo usar esta guía (Plan sugerido)

- **Sigue el orden `01` → `05`:** cada archivo es corto (2–4 min de lectura) y responde dudas concretas que surgieron en tu aprendizaje.
- **Aplica cada módulo antes de pasar al siguiente:** al final de cada documento tienes un bloque **"Ponlo en práctica"** o código ejecutable.
- **Si te preparas para una entrevista de MLOps hoy:** prioriza **Módulo 01 (archivos 02 y 03)** → **Módulo 02 (archivo 01)** → **Módulo 04 completo**.

---

## Mapa Completo de Módulos

### Módulo 01 — Fundamentos de Machine Learning
Base conceptual para entender cualquier solución de ML sin ahogarte en matemática innecesaria.
1. [01-conceptos-esenciales.md](./01-fundamentos-ml/01-conceptos-esenciales.md) — Glosario esencial: tipos de aprendizaje, preprocesamiento, *overfitting*, *data leakage*, algoritmos y MLOps.
2. [02-ciclo-de-vida-ml-vs-sdlc.md](./01-fundamentos-ml/02-ciclo-de-vida-ml-vs-sdlc.md) — El equivalente al SDLC en ML (*ML Lifecycle* / *CRISP-DM*) y las 7 etapas paso a paso.
3. [03-algoritmos-y-estadistica-practica.md](./01-fundamentos-ml/03-algoritmos-y-estadistica-practica.md) — Cuánta estadística necesitas, cómo funciona `LogisticRegression` y cómo traducir algoritmos a arquitectura.
4. [04-modelos-clasificacion-vs-decision.md](./01-fundamentos-ml/04-modelos-clasificacion-vs-decision.md) — Clasificación (`LightGBM`/`DenseNet`) vs. Modelos de Decisión (`Jev`) y cómo encadenarlos.

### Módulo 02 — Evaluación, Métricas y Pruebas (*Evals*)
Cómo saber si tu modelo realmente funciona y evitar métricas engañosas.
1. [01-metricas-clave-y-desbalanceo.md](./02-evaluacion-y-metricas/01-metricas-clave-y-desbalanceo.md) — Por qué falla `Accuracy`, Matriz de Confusión, `Precision`, `Recall`, `F1/F2`, `PR-AUC` y ajuste de umbral.
2. [02-recall-at-k-y-calibracion.md](./02-evaluacion-y-metricas/02-recall-at-k-y-calibracion.md) — `Recall@K`, `Precision@K` y pruebas de fiabilidad/calibración (`ECE`, Brier Score).
3. [03-guia-pruebas-fine-tuning.md](./02-evaluacion-y-metricas/03-guia-pruebas-fine-tuning.md) — Las 17 pruebas de evaluación y *fine-tuning* ordenadas por prioridad (Niveles 1, 2 y 3).

### Módulo 03 — Proyectos Aplicados (Fraude y Visión Médica)
Dos casos reales de industria de principio a fin, con arquitectura y código Python.
1. [01-deteccion-fraude-arquitectura.md](./03-proyectos-ml-y-deep-learning/01-deteccion-fraude-arquitectura.md) — Arquitectura antifraude: Feature Engineering de velocidad, LightGBM, Isolation Forest, grafos y SHAP.
2. [02-deteccion-fraude-codigo-lightgbm.md](./03-proyectos-ml-y-deep-learning/02-deteccion-fraude-codigo-lightgbm.md) — Código completo en Python con **LightGBM** (entrenamiento desbalanceado, evaluación e inferencia).
3. [03-vision-medica-arquitectura-y-modelos.md](./03-proyectos-ml-y-deep-learning/03-vision-medica-arquitectura-y-modelos.md) — Cáncer en radiografías: CNNs, ViT, modelos de Hugging Face (`rad-dino`, `cxr-foundation`, `medgemma`) y reglas clínicas.
4. [04-vision-medica-pytorch-y-fine-tuning.md](./03-proyectos-ml-y-deep-learning/04-vision-medica-pytorch-y-fine-tuning.md) — Código PyTorch (`DenseNet-121`), `transforms.Compose` línea por línea y *Fine-Tuning* en 2 etapas.

### Módulo 04 — MLOps y Producción (Local, GCP, AWS y Azure)
Cómo automatizar, desplegar, monitorear y reentrenar modelos sin caer en producción.
1. [01-arquitectura-desacoplada-y-ciclo-mlops.md](./04-mlops-y-produccion/01-arquitectura-desacoplada-y-ciclo-mlops.md) — Desacoplamiento App vs. Modelo (`v1 → v2` sin redesplegar), ciclo de 5 pasos y Colab/Jupyter vs. Pipelines.
2. [02-mlops-local-con-mlflow-y-fastapi.md](./04-mlops-y-produccion/02-mlops-local-con-mlflow-y-fastapi.md) — Stack 100% local y gratuito (`MLflow`, `FastAPI`, `Docker`, `KFP v2`) + guía de 2 ciclos completos.
3. [03-mlops-en-vertex-ai-gcp.md](./04-mlops-y-produccion/03-mlops-en-vertex-ai-gcp.md) — Vertex AI en GCP: componentes, comandos `gcloud ai`, entrenamiento híbrido vs. gestionado y control de costos.
4. [04-comparativa-nubes-aws-azure-gcp.md](./04-mlops-y-produccion/04-comparativa-nubes-aws-azure-gcp.md) — Comparativa AWS (SageMaker) vs. Azure (Azure ML) vs. GCP (Vertex AI) + arquitectura bancaria en producción.

### Módulo 05 — IA Generativa, RAG y Sistemas Multiagente
Aplicaciones modernas con LLMs: consulta de documentos y automatización de desarrollo de software.
1. [01-rag-con-pdf-paso-a-paso.md](./05-ia-generativa-rag-y-agentes/01-rag-con-pdf-paso-a-paso.md) — Arquitectura RAG en 2 fases + script completo en Python (`PyPDF` + `ChromaDB` + `Gemini`).
2. [02-stack-multiagente-y-frameworks.md](./05-ia-generativa-rag-y-agentes/02-stack-multiagente-y-frameworks.md) — Stack por capas, **LangChain vs. LangGraph**, y cómo elegir entre LangGraph, CrewAI y PydanticAI.
3. [03-proyecto-multiagente-issue-to-pr.md](./05-ia-generativa-rag-y-agentes/03-proyecto-multiagente-issue-to-pr.md) — Proyecto práctico *"Issue-to-PR Squad"* (5 agentes, grafo LangGraph, roadmap y cuándo crear UI).

---

## Archivos Originales (Respaldo Renombrado)

Todos los archivos originales fueron conservados intactos y renombrados de forma descriptiva dentro de [`99-archivos-originales/`](./99-archivos-originales/):

| Nombre anterior | Nuevo archivo en `99-archivos-originales/` |
|---|---|
| `conceptos-basicos-ml.md` | [guia-conceptos-basicos-ml.md](./99-archivos-originales/guia-conceptos-basicos-ml.md) |
| `conversacion.md` | [vision-medica-fraude-metricas-y-finetuning.md](./99-archivos-originales/vision-medica-fraude-metricas-y-finetuning.md) |
| `Conversacion2.md` | [stack-y-proyecto-sistemas-multiagente-sdlc.md](./99-archivos-originales/stack-y-proyecto-sistemas-multiagente-sdlc.md) |
| `Conversacion3.md` | [tutorial-rag-con-pdf-en-python.md](./99-archivos-originales/tutorial-rag-con-pdf-en-python.md) |
| `conversacion4.md` | [fundamentos-ml-ciclo-vida-y-fraude.md](./99-archivos-originales/fundamentos-ml-ciclo-vida-y-fraude.md) |
| `conversacion5.md` | [comparativa-mlops-aws-vs-azure.md](./99-archivos-originales/comparativa-mlops-aws-vs-azure.md) |
| `conversacion6.md` | [mlops-vertex-ai-gcp-y-poc-fraude.md](./99-archivos-originales/mlops-vertex-ai-gcp-y-poc-fraude.md) |
| `conversacion7.md` | [mlops-local-mlflow-produccion-aws-y-sagemaker.md](./99-archivos-originales/mlops-local-mlflow-produccion-aws-y-sagemaker.md) |
