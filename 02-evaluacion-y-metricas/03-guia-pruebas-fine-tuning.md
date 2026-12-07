# 03. Guía Completa de Pruebas al Evaluar o Hacer Fine-Tuning

> **Duda clave que resuelve:** ¿Cuáles son todos los tipos de pruebas que se ejecutan en la evaluación de un modelo (*Model Evaluation* / *Evals*), ordenadas de las más comunes e importantes a las avanzadas?

---

## Vocabulario rápido en la industria
- **Model Evaluation:** Proceso completo de probar el modelo entrenado.
- **Evaluation Metrics:** Cada medida concreta (`Precision`, `Recall`, `PR-AUC`, `ECE`, etc.).
- **Evals:** Término moderno (muy usado en producción y LLMs) para el conjunto automatizado de pruebas antes de desplegar.

---

## Nivel 1: Imprescindibles (obligatorias en todo proyecto)

1. **Matriz de confusión:** Ver exactamente TP, FP, TN y FN.
2. **Precision y Recall:** Medir falsas alarmas vs. casos reales que se escapan.
3. **F1-Score (o F2-Score):** Balance en un solo número entre Precision y Recall.
4. **AUC-ROC y PR-AUC:** Calidad del modelo en todos los umbrales (`PR-AUC` es prioritaria en clases desbalanceadas).
5. **Prueba de sobreajuste (Train vs. Validation vs. Test):** Verificar que el modelo generalice y no haya memorizado *train*.
6. **Ajuste de umbral (Threshold Tuning):** Elegir el punto de corte óptimo según el costo de negocio, no dejar `0.5` por defecto.

---

## Nivel 2: Muy importantes para llevar a Producción

7. **Fiabilidad / Calibración (Reliability):** Verificar con *Reliability Diagrams*, `ECE` y `Brier Score` que las probabilidades sean reales.
8. **Pruebas operativas / de ranking (`Recall@K`, `Precision@K`, `Recall@FPR`):** Medir rendimiento dentro de la capacidad real del equipo humano o límite de falsas alarmas.
9. **Validación externa / Out-of-Distribution (OOD):** Probar con datos de otro origen (otro hospital/equipo en radiografías, o meses futuros en fraude).
10. **Explicabilidad (Sanity Checks):** Usar **Grad-CAM** (imágenes) o **SHAP** (tablas) para confirmar que el modelo aprende señales reales y no "atajos" (*shortcut learning*, ej. leer marcas del hospital en la esquina de una radiografía).
11. **Rendimiento técnico (Benchmarking):** Medir latencia (ms por predicción), consumo de RAM/VRAM y *throughput* (predicciones por segundo).

---

## Nivel 3: Avanzadas (Calidad, Seguridad y Regulación)

12. **Subgrupos y sesgo (Slicing / Fairness):** Medir métricas separadas por edad, sexo, país, equipo de rayos X o tipo de tarjeta.
13. **Robustez y estrés:** Alterar levemente las entradas (brillo, ruido, rotación, compresión o datos faltantes) para verificar estabilidad.
14. **Regresión y olvido (Catastrophic Forgetting):** Confirmar que el *fine-tuning* no empeoró casos que el modelo base ya resolvía bien.
15. **Pruebas adversariales / de seguridad:** Intentar engañar al modelo deliberadamente (clave en fraude, donde los atacantes se adaptan).
16. **Pruebas en vivo (Shadow Mode y A/B Testing):** Correr el modelo en paralelo sin afectar decisiones reales (*Shadow*) y luego comparar en tráfico real (*A/B*).
17. **Monitoreo de deriva (Data Drift y Concept Drift):** Vigilar en producción si cambian los datos o patrones para saber cuándo reentrenar.

---

## Combo mínimo profesional (Checklist para tus proyectos)

Si haces *fine-tuning* o entrenas un modelo de **fraude** o **diagnóstico médico**, corre siempre estos 4 bloques:
- [ ] **Rendimiento:** `PR-AUC` + `AUC-ROC` + Matriz de confusión.
- [ ] **Impacto operativo:** `Recall@K` o `Recall@FPR` + ajuste de umbral.
- [ ] **Confianza:** Calibración (`ECE` / Reliability Diagram).
- [ ] **Sanity Check:** Validación externa (temporal o por origen) + `SHAP` / `Grad-CAM`.

Siguiente módulo (Proyectos aplicados): [01-deteccion-fraude-arquitectura.md](../03-proyectos-ml-y-deep-learning/01-deteccion-fraude-arquitectura.md).
