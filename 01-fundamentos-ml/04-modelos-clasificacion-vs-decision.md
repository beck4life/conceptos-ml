# 04. Modelos de Clasificación vs. Modelos de Decisión

> **Duda clave que resuelve:** ¿Cuál es la diferencia entre un modelo de clasificación (como XGBoost o DenseNet) y un modelo de decisión moderno (como Jev de TypeSafe AI)? ¿Cuál conviene usar en fraude o en imágenes médicas?

---

## 1. Diferencia esencial

- **Modelo de Clasificación:** Te dice **qué es algo** (asigna una categoría o probabilidad a partir de entradas fijas).
- **Modelo de Decisión:** Te ayuda a elegir **qué hacer o qué camino tomar** en un sistema a partir de contexto flexible (combina clasificación, puntajes calibrados, enrutamiento y respuestas estructuradas/tipadas).

| Característica | Modelo de Clasificación (ej. XGBoost, LightGBM, DenseNet) | Modelo de Decisión (ej. Jev / motores de decisión) |
|---|---|---|
| **Pregunta que responde** | *"¿A qué clase pertenece esto?"* (fraude vs. legítimo, cáncer vs. sano) | *"Dado este contexto, ¿qué acción corresponde?"* (aprobar, pedir 2FA, escalar a humano) |
| **Entrenamiento** | Lo entrenas o haces *fine-tuning* con tu dataset etiquetado | Modelos como Jev vienen preentrenados vía API para evaluar preguntas tipadas en ~100 ms |
| **Tipo de entrada** | Muy estructurada (imagen `224x224` o columnas fijas de tabla) | Contexto flexible / estado de programa (texto, JSON, historial, reglas) |
| **Tipo de salida** | Etiqueta o probabilidad para las clases entrenadas | Respuestas tipadas: sí/no, selección múltiple, scores calibrados o rutas |
| **Ejemplo en fraude** | *"Probabilidad de fraude = 0.78"* | *"Pedir 2FA y revisar cuenta; NO bloquear porque coincide con viaje habitual"* |

> **Aclaración importante:** En ML clásico existen los **Árboles de Decisión (Decision Trees)**, que son la base de Random Forest, XGBoost y LightGBM y se usan para clasificación o regresión. No son lo mismo que un "modelo de decisión" moderno tipo API como Jev.

---

## 2. ¿Cuándo usar cada uno?

### En Detección de Fraude
1. **Historial de transacciones en tablas (bancos, pagos, e-commerce):**
   - Usa **Clasificación tabular (`LightGBM` / `XGBoost` / `CatBoost`)**. Son el estándar de oro: corren en milisegundos, son baratos y se explican con SHAP.
2. **Contexto textual/semiestructurado o pocos datos etiquetados (KYC/KYB, registros falsos, chats, correos):**
   - Usa un **Modelo de Decisión (ej. Jev)** o un **Transformer de texto (BERT/RoBERTa)**. Entienden inconsistencias complejas sin necesitar miles de ejemplos etiquetados.
3. **Arrancando desde cero sin fraudes etiquetados:**
   - Usa **Detección de Anomalías (`Isolation Forest`) + reglas de negocio** mientras recolectas etiquetas.

### En Producción Madura: trabajan en cadena
```text
[1. Reglas rápidas] ──► Bloquea lo obvio (listas negras, 10 intentos/min)
         │
         ▼
[2. Clasificador (LightGBM)] ──► Calcula score numérico (ej. 0.72)
         │
         ▼
[3. Capa / Modelo de Decisión] ──► Combina score + contexto del usuario
                                   (Aprobar / Pedir 2FA / Revisión manual / Bloquear)
```

### En Radiografías / Cáncer (Visión por Computadora)
- **Sobre la imagen:** Un modelo de decisión basado en texto/estado (como Jev) **NO** analiza píxeles médicos. Necesitas un modelo de visión (**CNN como DenseNet** o **Vision Transformer médico como `microsoft/rad-dino`**).
- **Dónde sí encaja un modelo de decisión:** Como **capa de triaje posterior** que toma las probabilidades del modelo de visión + síntomas + historial del paciente para priorizar urgencia o enrutar al especialista.

---

## Ponlo en práctica

1. Clasifica estos 3 escenarios según el tipo de modelo ideal:
   - Analizar una radiografía de tórax → *Modelo de visión (CNN / ViT)*.
   - Puntuar 500 transacciones por segundo con columnas numéricas → *Clasificador tabular (LightGBM)*.
   - Evaluar un reclamo en texto libre + historial del cliente para decidir si escalar a soporte humano → *Modelo de decisión / Transformer*.
2. Pasa al Módulo 02: [01-metricas-clave-y-desbalanceo.md](../02-evaluacion-y-metricas/01-metricas-clave-y-desbalanceo.md).
