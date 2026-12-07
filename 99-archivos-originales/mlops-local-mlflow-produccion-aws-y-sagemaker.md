Necesito implementar un poc de mlops lo mas rapido posible para estar listo para una entrevista nada muy complicado, algo simple

⚠ Sign-in update needed
  ⎿  Your sign-in is missing permissions that are now required, so some requests may fail. Run /logout to sign in again.

○ Thought for 1m 1s (Drafting the prediction service components requires strict validation schemas matching real-world banking...)
● Ran (ls -la && which python3 docker git uv pip 2>&1 || true)
● Explored 5 files (RoadMap.md, gemini.md, genome.md, +2)
… 25 more actions (21 edits, 4 commands: 2 failed) …
● Edited 2 files (main.py, train.py)
● Ran (cd /home/main-user/Documents/projects/amrop/credit-risk-mlops && uv run ruff check src test...) failed (ctrl+o to expand)

  I'm running the linter, tests, and end-to-end pipeline now—I saw an error in one of the API tests and will inspect the full
  output as soon as the test run completes.

○ Thought for 5.6s (MLflow logging fails due to default `skops` serialization rejecting decision tree objects in the random fo...)
● Edited 1 file (train.py)
● Ran (cd /home/main-user/Documents/projects/amrop/credit-risk-mlops && uv run ruff check src tests && uv...) (ctrl+o to expand)

  Corregí el formato de serialización de mlflow.sklearn.log_model (MLflow 3.x usaba skops por defecto y rechazaba RandomForest).
  Las pruebas ya están pasando; esperando que termine la corrida completa del pipeline.

○ Thought for 4.5s (Code passes static analysis and unit tests successfully. End-to-end pipeline executio...) (ctrl+o to expand)

  Listo — implementé el PoC completo de MLOps para Riesgo Crediticio Bancario en credit-risk-mlops/, alineado al rol del banco
  en linkedin2.md y RoadMap.md.

  Qué incluye

  • Datos + SQL Feature Engineering:
      • credit-risk-mlops/src/credit_risk/data/seed_db.py: crea tablas normalizadas (customers, loans, prediction_logs) en
      SQLite con 3,000 préstamos sintéticos.
      • credit-risk-mlops/src/credit_risk/data/features.sql + credit-risk-mlops/src/credit_risk/pipeline/ingest.py: calcula
      debt_to_income_ratio y loan_to_income_ratio en SQL y ejecuta validaciones de calidad antes de entrenar.
  • Entrenamiento, MLflow y Quality Gate:
      • credit-risk-mlops/src/credit_risk/pipeline/train.py + credit-risk-mlops/src/credit_risk/pipeline/run_pipeline.py:
      empaqueta preprocesamiento + modelo en un sklearn.Pipeline (evita training-serving skew), compara LogisticRegression vs
      RandomForest, registra parámetros/métricas/artefactos en MLflow, aplica un quality gate (ROC-AUC >= 0.75), registra el
      ganador en el Model Registry (credit-risk-classifier) y exporta artifacts/model.joblib + artifacts/model_metadata.json.
  • Serving con FastAPI y Monitoreo básico:
      • credit-risk-mlops/src/credit_risk/api/schemas.py + credit-risk-mlops/src/credit_risk/api/main.py: expone /health,
      /model-info, /predict (devuelve probabilidad + banda LOW/MEDIUM/HIGH + decisión APPROVE/MANUAL_REVIEW/REJECT + latencia) y
      /metrics leyendo los logs persistidos en prediction_logs.
  • Docker, Tests, CI y Guía de Entrevista:
      • credit-risk-mlops/Dockerfile, credit-risk-mlops/docker-compose.yml, credit-risk-mlops/Makefile,
      credit-risk-mlops/.github/workflows/ci.yml.
      • Tests automatizados en credit-risk-mlops/tests/test_pipeline.py y credit-risk-mlops/tests/test_api.py.
      • credit-risk-mlops/README.md con diagrama de arquitectura, comandos y guía rápida para defender el PoC en la entrevista.


  Verificación realizada

  • uv run ruff check src tests: 0 errores
  • uv run pytest -v: 6/6 pruebas pasaron (SQL feature extraction, promoción de modelo, rechazo por quality gate, /health,
  /model-info, /predict, /metrics, validación 422)
  • uv run python -m credit_risk.pipeline.run_pipeline: ejecutado end-to-end — entrenó 3,000 registros, registró credit-risk-
  classifier v1 en MLflow y promovió logistic_regression (ROC-AUC=0.811, F1=0.6963).

  Cómo demostrarlo rápido antes/durante la entrevista

    cd /home/main-user/Documents/projects/amrop/credit-risk-mlops
    
    # Levantar la API (Swagger interactivo en http://localhost:8000/docs)
    make serve
    
    # En otra terminal, abrir MLflow UI (http://localhost:5000)
    make mlflow

  Si quieres, también podemos inicializar un repo Git aquí o practicar preguntas típicas de entrevista sobre este PoC (ej. cómo
  llevarlo a AWS, manejo de data drift o reentrenamiento automático).

────────────────────────────────────────────────────────────
> que usaste para configurar el mlops?

  Para mantener el PoC simple pero completo de punta a punta, configuré cada pieza del ciclo MLOps así:

  1. Gestión de entorno y reproducibilidad — uv + pyproject.toml
      • Archivo: credit-risk-mlops/pyproject.toml
      • Bloquea versiones de dependencias (uv.lock) para que el entorno sea idéntico en local, CI y Docker.
  2. Ingesta y Feature Engineering — SQLite + SQL (features.sql) + validaciones en Python
      • Archivos: credit-risk-mlops/src/credit_risk/data/seed_db.py, credit-risk-mlops/src/credit_risk/data/features.sql,
      credit-risk-mlops/src/credit_risk/pipeline/ingest.py
      • Simula una base de datos bancaria normalizada (customers + loans), calcula features financieras en SQL
      (debt_to_income_ratio, loan_to_income_ratio) y valida esquema, nulos y balance de clases antes de entrenar.
  3. Experiment Tracking, Model Registry y Quality Gate — MLflow + scikit-learn Pipeline
      • Archivos: credit-risk-mlops/src/credit_risk/pipeline/train.py, credit-risk-mlops/src/credit_risk/config.py
      • MLflow con backend local en SQLite (mlflow.db): registra parámetros, métricas (roc_auc, f1, precision, recall, accuracy)
      y artefactos de cada corrida (LogisticRegression vs RandomForest), y versiona el ganador en el Model Registry (credit-
      risk-classifier).
      • Quality Gate: bloquea la promoción si ROC-AUC < 0.75 (MIN_ROC_AUC).
      • Empaquetado: ColumnTransformer + modelo en un solo sklearn.Pipeline exportado con joblib (artifacts/model.joblib) +
      artifacts/model_metadata.json para evitar training-serving skew.
  4. Orquestación ligera — run_pipeline.py + Makefile
      • Archivos: credit-risk-mlops/src/credit_risk/pipeline/run_pipeline.py, credit-risk-mlops/Makefile
      • Encadena seed -> ingest (SQL) -> train & promote en un solo comando (make pipeline). (En producción/nube esto se
      reemplaza por Airflow, Prefect o AWS Step Functions).
  5. Model Serving y Monitoreo básico — FastAPI + Pydantic + prediction_logs
      • Archivos: credit-risk-mlops/src/credit_risk/api/main.py, credit-risk-mlops/src/credit_risk/api/schemas.py
      • Expone /health, /model-info, /predict (con validación estricta de entradas y traducción a reglas de negocio APPROVE /
      MANUAL_REVIEW / REJECT) y /metrics.
      • Guarda cada inferencia (probabilidad, banda de riesgo, versión del modelo, latencia y payload) en la tabla
      prediction_logs de SQLite como base para auditoría y detección de data drift.
  6. Contenedorización y CI/CD — Docker, docker-compose, GitHub Actions, pytest y ruff
      • Archivos: credit-risk-mlops/Dockerfile, credit-risk-mlops/docker-compose.yml, credit-risk-mlops/.github/workflows/ci.yml
      • Dockerfile con HEALTHCHECK listo para desplegar el servicio; docker-compose.yml para levantar MLflow + API juntos; y ci.
      yml que corre ruff, pytest y un smoke test del pipeline en cada push/PR.


────────────────────────────────────────────────────────────
> De manera breve y resumida como funcionaria el mlops aca. Explicamelo.

  En este PoC, el MLOps funciona como un ciclo automatizado de 5 pasos:

  1. Datos y validación (SQL -> Python)
  Se extraen los datos de clientes y préstamos desde SQLite usando credit-risk-mlops/src/credit_risk/data/features.sql
  (calculando ratios financieros como deuda/ingreso) y credit-risk-mlops/src/credit_risk/pipeline/ingest.py verifica que no
  falten columnas, no haya nulos y existan ambas clases antes de entrenar.
  2. Entrenamiento y tracking (MLflow)
  credit-risk-mlops/src/credit_risk/pipeline/train.py entrena dos modelos candidatos (LogisticRegression y RandomForest)
  empaquetando el preprocesamiento dentro del mismo sklearn.Pipeline (para que producción transforme los datos exactamente igual
  que entrenamiento) y guarda parámetros, métricas y artefactos en MLflow.
  3. Quality Gate y versionamiento
  El pipeline compara el ROC-AUC de los candidatos. Solo si el ganador supera el umbral mínimo (0.75), se registra una nueva
  versión en el Model Registry de MLflow y se exporta el artefacto listo para producción (model.joblib + model_metadata.json).
  Si no lo supera, falla y bloquea el despliegue.
  4. Despliegue como servicio (FastAPI + Docker)
  credit-risk-mlops/src/credit_risk/api/main.py carga el modelo promovido y expone /predict (valida la solicitud con Pydantic y
  devuelve probabilidad + decisión de negocio APPROVE / MANUAL_REVIEW / REJECT), todo empaquetado en
  credit-risk-mlops/Dockerfile y validado automáticamente en cada cambio con credit-risk-mlops/.github/workflows/ci.yml (ruff +
  pytest + smoke test).
  5. Monitoreo y reentrenamiento
  Cada predicción se guarda en prediction_logs (probabilidad, banda de riesgo, latencia, versión del modelo) y se consulta en
  /metrics. Con esos logs se detecta degradación o data drift y, cuando hace falta, se vuelve a ejecutar make pipeline para
  entrenar, validar y promover una nueva versión sin tocar el código de la API.

────────────────────────────────────────────────────────────
> Debe haber un archivo md aparte del readme para implementar el mlops la idea es que pueda ponerlo en practica para entender como
  funciona.

○ Thought for 29.0s (A separate markdown guide dedicated to hands-on MLOps practice creates a clearer learning path than mixin...)
● Edited 1 file (MLOPS_LAB.md) (ctrl+o to expand)

  Creé la guía práctica paso a paso en credit-risk-mlops/MLOPS_LAB.md.

  Está dividida en 6 prácticas cortas (15–20 min en total) para que ejecutes y veas funcionar cada pieza por tu cuenta:

  1. SQL y Feature Engineering: correr make seed y probar features.sql + validaciones.
  2. MLflow Tracking y Model Registry: ejecutar make pipeline, comparar modelos en http://localhost:5000 y ver la versión
  registrada.
  3. Quality Gate y Versión 2: hacerlo fallar a propósito con MIN_ROC_AUC=0.95 y luego ajustar un hiperparámetro para promover
  una v2.
  4. Serving con FastAPI: probar /health, /model-info y /predict con 3 casos (bajo riesgo, alto riesgo y payload inválido 422).
  5. Monitoreo y auditoría: consultar /metrics e inspeccionar la tabla prediction_logs en SQLite.
  6. CI y Docker: correr make lint, make test y levantar el servicio contenerizado con make docker-build / make docker-run.

  Al final incluye un checklist de 5 preguntas clave para repasar justo antes de la entrevista.

────────────────────────────────────────────────────────────
> que herramienta usaste para el mlops en este proyecto?

  La herramienta principal de MLOps en este proyecto es MLflow (para experiment tracking, guardado de artefactos y Model
  Registry).

  Complementada con estas herramientas para cerrar todo el ciclo:

  • SQLite + SQL: almacenamiento y feature engineering.
  • scikit-learn (Pipeline + joblib): entrenamiento y empaquetado del modelo + preprocesamiento.
  • FastAPI + Pydantic: despliegue del modelo como API y validación de entradas.
  • Docker / Docker Compose: contenerización del servicio y de MLflow.
  • GitHub Actions + pytest + ruff: CI, pruebas automatizadas y linting.
  • uv + Makefile: reproducibilidad de dependencias y automatización de comandos.

────────────────────────────────────────────────────────────
> quiero saber que herramienta es la que remplasa vertex ai para el mlops?

▸ Thought for 5s, 389 tokens

  Vertex AI (GCP) es una plataforma todo-en-uno, así que dependiendo del contexto se reemplaza así:

  1. En este PoC (Open-Source / local)

  La pieza principal que reemplaza el corazón de MLOps de Vertex AI es MLflow, complementado por herramientas ligeras para cada
  módulo:

   Módulo en Vertex AI (GCP)                │ Qué usamos en este PoC                  │ Equivalente Open-Source en producción
  ──────────────────────────────────────────┼─────────────────────────────────────────┼─────────────────────────────────────────
   Experiments & Model Registry             │ MLflow                                  │ MLflow (o Weights & Biases)
   Endpoints (Serving)                      │ FastAPI + Docker                        │ FastAPI / BentoML / KServe
   Vertex AI Pipelines                      │ run_pipeline.py + Makefile              │ Prefect, Airflow o Kubeflow
   Model Monitoring                         │ prediction_logs + /metrics              │ Evidently AI + Prometheus/Grafana

  2. Equivalente directo en otras nubes (clave para la entrevista)

  Si te preguntan en el banco (donde en gemini.md mencionan AWS):

  • En AWS: Amazon SageMaker (reemplazo 1 a 1 de Vertex AI; además hoy soporta MLflow gestionado).
  • En Azure: Azure Machine Learning (Azure ML).
  • Agnóstico a la nube (Open-Source): MLflow + orquestador (Airflow/Prefect) + contenedores (Docker/Kubernetes).

────────────────────────────────────────────────────────────
> sube el proyecto a este repositorio:
  https://github.com/beck4life/MLflow-mlops.git
  ten un md con la ultima respuesta que me diste de que herramientas remplasan vertexAI aqui

○ Thought for 9.2s (Target project directory requires documenting alternative tool mappings alongside codebase publication. In...)
● Edited 1 file (VERTEX_AI_EQUIVALENTS.md)
● Ran 3 commands (+2 · git -C /home/main-user/Documents/projects/amrop/credit-risk-mlops push -u origin main: failed)
● Ran (git -C /home/main-user/Documents/projects/amrop/credit-risk-mlops push -u origin main) failed (ctrl+o to expand)

▸ Thought for 5s, 246 tokens

  Creé credit-risk-mlops/VERTEX_AI_EQUIVALENTS.md, inicialicé Git, hice el commit inicial (0a4e4c2, 24 archivos) y configuré el
  remoto origin apuntando a https://github.com/beck4life/MLflow-mlops.git.

  Al hacer git push -u origin main, GitHub devolvió 403 (permiso denegado):

    remote: Permission to beck4life/MLflow-mlops.git denied to Betoxx1.

  Tu sesión actual de Git por HTTPS está autenticada con la cuenta Betoxx1, que no tiene permisos de escritura sobre
  beck4life/MLflow-mlops.git.

  Cómo resolverlo rápido

  Elige cualquiera de estas opciones en tu terminal:

  1. Cambiar de cuenta en GitHub CLI (si usas gh):
    gh auth login   # o gh auth switch si ya tienes beck4life configurada
    git -C /home/main-user/Documents/projects/amrop/credit-risk-mlops push -u origin main

  2. Usar SSH (si tienes llave SSH de beck4life configurada):
    git -C /home/main-user/Documents/projects/amrop/credit-risk-mlops remote set-url origin
    git@github.com:beck4life/MLflow-mlops.git
    git -C /home/main-user/Documents/projects/amrop/credit-risk-mlops push -u origin main

  3. O agregar a Betoxx1 como colaborador en la configuración del repo beck4life/MLflow-mlops y volver a correr git push -u
  origin main.

  Avísame cuando cambies la cuenta o agregues permisos y yo corro el push por ti.

────────────────────────────────────────────────────────────
> este es el repositorio: git@github.com:beck4life/MLflow-mlops.git El key del ssh lo debo tener en algun lado deberias tener
  acceso

○ Thought for 15.8s (Standard sandbox mode must precede bypass attempts per protocol rules. Executing the push operation withi...)
● Ran 7 commands (git -C ×5 · ls -la ~/.ssh && cat... ×2) (ctrl+o to expand)

  Listo — subido a https://github.com/beck4life/MLflow-mlops en la rama main usando tu alias SSH github-beck4life
  (~/.ssh/id_ed25519_beck4life).

  Incluye:

  • credit-risk-mlops/README.md — arquitectura, quickstart y guía de defensa para la entrevista.
  • credit-risk-mlops/MLOPS_LAB.md — laboratorio práctico paso a paso para ejecutar y entender cada etapa del MLOps.
  • credit-risk-mlops/VERTEX_AI_EQUIVALENTS.md — equivalencias de Vertex AI en este PoC, open-source y AWS/Azure.
  • Todo el código del pipeline SQL + MLflow + FastAPI + Docker + tests + GitHub Actions CI
  (credit-risk-mlops/.github/workflows/ci.yml).

  ¡Éxito en la entrevista!

────────────────────────────────────────────────────────────
> Necesito un md con los pasos para poner a funcionar el proceso de mlops incluyendo el entrenamiento y despliegue del modelo para
  el proyecto de forma que pueda hoy mismo siguiendo los pasos poner a funcionar almenos uno o dos cilos de mlops

○ Thought for 25.2s (Target workflow requires a dual-cycle MLOps runbook format emphasizing immediate execution. Structuring d...)
● Edited 1 file (RUNBOOK_MLOPS_CICLOS.md)
● Ran 2 commands (+1 · git -C /home/main-user/Documents/projects/amrop/credit-risk-mlops push -u origin main) (ctrl+o to expand)

  Listo — creé y subí a GitHub credit-risk-mlops/RUNBOOK_MLOPS_CICLOS.md (commit c331f84).

  Está diseñado para copiar y pegar hoy mismo en 3 terminales y completar 2 ciclos enteros de MLOps:

  • Ciclo 1 (Baseline v1): make install → make pipeline (SQL + entrenamiento + registro v1) → make mlflow
  (http://localhost:5000) → make serve (http://localhost:8000/docs) → curl a /health, /model-info, /predict (bajo y alto riesgo)
  y /metrics.
  • Ciclo 2 (Quality Gate + Reentrenamiento v2 + Redespliegue): probar bloqueo del Quality Gate con MIN_ROC_AUC=0.95 → regenerar
  datos y reentrenar con RANDOM_STATE=99 → comparar v1 vs v2 en MLflow UI → reiniciar API y comprobar que /model-info ya sirve
  v2 + nuevas predicciones en /metrics.
  • Extra opcional: validación CI local (make lint && make test) y despliegue en contenedor (make docker-build && make docker-
  run).

────────────────────────────────────────────────────────────
> debe montarse en un servidor?

▸ Thought for 5s, 247 tokens

  Para practicar hoy y para la entrevista: NO hace falta. Todo corre 100% local en tu máquina:

  • MLflow UI levanta su propio servidor local en http://localhost:5000 (make mlflow).
  • FastAPI levanta su propio servidor local en http://localhost:8000 (make serve o con Docker make docker-run).

  Con eso puedes hacer los 2 ciclos completos hoy mismo, gratis y sin configurar nube.

  En producción real (por si te preguntan en la entrevista): sí se monta en un servidor/nube, y el proyecto ya está preparado
  para eso:

  • La API en credit-risk-mlops/Dockerfile se despliega en AWS ECS Fargate (o Cloud Run / Kubernetes / una VM).
  • MLflow pasa de mlflow.db local a un servidor compartido con PostgreSQL (RDS) + S3 (o SageMaker).
  • El pipeline (run_pipeline.py) se agenda en Airflow, Prefect o AWS Step Functions.

────────────────────────────────────────────────────────────
> Comprendo, pero digamos que tengo que montar este sistema de mlops en produccion como seria esto?

▸ Thought for 5s, 260 tokens

  Si tuvieras que llevar este mismo PoC a producción (por ejemplo en AWS, que mencionan en la vacante), no reescribes la lógica:
  reemplazas cada pieza local por su servicio gestionado y agregas seguridad, automatización y monitoreo.

  1. Arquitectura en producción (AWS)

    [Core Bancario / RDS / Redshift]
            │  (features.sql)
            ▼
    [Orquestador: Airflow / AWS Step Functions]  ──► reentrenamiento programado o por drift
            │
            ▼
    [Training Job: AWS Batch / SageMaker / ECS Task]
            │  (tracking + quality gate ROC-AUC >= 0.75)
            ▼
    [MLflow Server (ECS + PostgreSQL RDS + S3)]  ──► Model Registry (Staging -> Production)
            │
            ▼  (CI/CD: GitHub Actions -> build Docker -> push a AWS ECR)
    [Serving API: FastAPI en AWS ECS Fargate / EKS] ◄── detrás de ALB + API Gateway + Auth
            │
            ├──► Logs de predicciones (RDS / S3 / Kinesis)
            └──► Monitoreo: CloudWatch (latencia/errores) + Evidently/PSI (data drift)

  2. Qué cambia exactamente respecto al PoC local

   Componente          │ En el PoC local            │ En producción (AWS)
  ─────────────────────┼────────────────────────────┼───────────────────────────────────────────────────────────────────────────
   Base de datos       │ SQLite (bank_credit.db)    │ PostgreSQL (RDS) o Redshift / Snowflake
   Orquestación        │ make pipeline manual       │ Airflow / Prefect / AWS Step Functions (ej. semanal o disparado por
                       │                            │ alerta de drift)
   MLflow              │ mlflow.db + carpeta local  │ MLflow en ECS (o SageMaker Managed MLflow) con backend en RDS y
                       │                            │ artefactos en S3
   Empaquetado y CI/CD │ Dockerfile + ci.yml local  │ GitHub Actions corre tests → construye imagen Docker → sube a AWS ECR →
                       │                            │ despliega
   Serving API         │ uvicorn en localhost:8000  │ AWS ECS Fargate (auto-scaling + múltiples réplicas) detrás de un Load
                       │                            │ Balancer (ALB)
   Monitoreo           │ prediction_logs + /metrics │ CloudWatch / Prometheus (latencia, 5xx, throughput) + job periódico de
                       │                            │ Data Drift (PSI / Evidently)

  3. Cómo funciona un despliegue real (sin caídas)

  1. Un cambio de código o un reentrenamiento dispara el pipeline en CI/orquestador.
  2. El modelo nuevo pasa el Quality Gate (ej. ROC-AUC >= 0.75 y mejor que el actual en producción).
  3. Se registra en MLflow como Staging, se prueba automáticamente y pasa a Production.
  4. La API en ECS Fargate se actualiza con despliegue Blue/Green o Canary (ej. 10% del tráfico al modelo nuevo; si latencia o
  errores suben, rollback automático a la versión anterior).

  4. Tres puntos clave que en un banco siempre preguntan

  • Seguridad y privacidad: todo corre dentro de una VPC privada (sin exponer la API a internet público), secretos en AWS
  Secrets Manager, encriptación en tránsito (TLS) y en reposo (KMS), y sin PII innecesario en logs.
  • Trazabilidad y auditoría: cada predicción guarda model_version, timestamp, input y decisión (APPROVE/MANUAL_REVIEW/REJECT)
  para poder explicar ante riesgo o reguladores por qué se rechazó un crédito meses después.
  • Reentrenamiento cerrado (closed-loop): cuando el data drift (cambio en la distribución de ingresos/scores) o el desempeño
  real (cuando llegan los impagos a 30/60/90 días) cae bajo un umbral, se dispara alerta y un nuevo ciclo de entrenamiento.

────────────────────────────────────────────────────────────
> AWS tiene su propio sistema para hacer mlops?

▸ Thought for 4s, 275 tokens

  Sí: Amazon SageMaker es el sistema oficial de AWS para MLOps de punta a punta (el equivalente directo de Vertex AI en GCP).

  Cada pieza de tu PoC tiene su módulo exacto dentro de SageMaker:

  • SageMaker Pipelines: orquestación de ingesta, entrenamiento, evaluación y quality gate (reemplaza a run_pipeline.py).
  • SageMaker Managed MLflow: tracking de experimentos y métricas — AWS hoy soporta MLflow de forma nativa, así que lo que
  practicaste con MLflow te sirve igual en SageMaker.
  • SageMaker Model Registry: versionamiento y flujo de aprobación de modelos (Pending → Approved → despliegue automático).
  • SageMaker Endpoints: despliegue del modelo como API REST con auto-scaling y despliegues Canary / Blue-Green (reemplaza a
  FastAPI + Docker manual).
  • SageMaker Model Monitor & Clarify: monitoreo automático de data drift, degradación del modelo y explicabilidad / sesgos
  (SHAP) (muy valorado en banca).
  • SageMaker Feature Store: repositorio centralizado de features para evitar training-serving skew (reemplaza a features.sql
  manual).

  Tip para la entrevista: si te preguntan "¿SageMaker o stack custom (FastAPI + Docker + MLflow en ECS)?", una respuesta muy
  sólida es:

  │ "Para acelerar time-to-market y tener gobernanza, monitoreo y registro integrados, usaría Amazon SageMaker (aprovechando su
  │ soporte nativo de MLflow). Si el equipo necesita máximo control de costos o integrar lógica de negocio compleja en la API,
  │ desplegaría FastAPI + Docker en ECS Fargate consumiendo modelos versionados desde MLflow / S3."
