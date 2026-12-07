# 02. Recall@K, Precision@K y Pruebas de Fiabilidad (Calibración)

> **Dudas clave que resuelve:**
> - ¿Qué es `Recall@K` y cómo se diferencia de `Precision@K`?
> - ¿Qué es una prueba de fiabilidad / calibración y por qué es crítica en fraude y medicina?

---

## 1. ¿Qué es `Recall@K`?

**Recall@K** (*"Recall at K"*) mide qué porcentaje de **todos los positivos reales** logró colocar el modelo dentro de los **primeros `K` resultados** al ordenar todas las predicciones de mayor a menor probabilidad.

```text
Recall@K = (Positivos reales encontrados en el Top K) / (Total de positivos reales)
```

### Ejemplo práctico (Fraude o Radiografías)
Llegan **1,000** transacciones (o radiografías) hoy y hay **20** casos reales de fraude/cáncer. Tu equipo humano solo tiene tiempo de revisar los **50** casos más riesgosos (`K = 50`):

1. El modelo ordena los 1,000 casos del más sospechoso (99%) al menos sospechoso (0.1%).
2. Tomas el **Top 50**.
3. Al revisarlos, encuentras **16** de los 20 casos reales dentro de esos 50.

- **`Recall@50` = `16 / 20` = 80%** → *"Revisando solo el Top 50 que priorizó el modelo, atrapamos el 80% de todos los casos reales del día."*
- **`Precision@50` = `16 / 50` = 32%** → *"De los 50 que revisó el equipo, el 32% eran realmente positivos."*

### Otros usos comunes de `Recall@K`
- **Buscadores y RAG:** `Recall@5` mide si el documento correcto apareció entre los 5 primeros chunks recuperados.
- **Recomendadores (Netflix, Spotify, Amazon):** `Recall@10` mide cuántos ítems relevantes aparecieron en el Top 10.
- **Variante médica (`Recall@X% FPR`):** Sensibilidad manteniendo un límite fijo de falsas alarmas (ej. cuánto cáncer detecta con menos de 5% de falsos positivos).

---

## 2. Prueba de Fiabilidad / Calibración (Reliability)

Mide **si las probabilidades del modelo dicen la verdad**.

- **Ejemplo:** Si tu modelo predice **80% de probabilidad de cáncer** (o fraude) en 100 casos, deberían ser positivos cerca de **80** — no 30 ni 99.
- **Por qué es crítica:** Muchas redes neuronales y modelos desbalanceados están "mal calibrados" (son demasiado confiados). Si un médico o un motor de reglas toma decisiones en base a ese porcentaje, necesitas poder confiar en el número.
- **Cómo se mide:**
  - **Reliability Diagram (Diagrama de fiabilidad):** Gráfica que compara probabilidad predicha vs. frecuencia real.
  - **ECE (Expected Calibration Error):** Error promedio de calibración (más cercano a 0 = mejor).
  - **Brier Score:** Error cuadrático medio de las probabilidades predichas.

---

## Ponlo en práctica

1. Si tu equipo de analistas antifraude solo puede llamar a **30 clientes al día**, ¿qué métrica le presentarías al gerente de operaciones para justificar el valor del modelo? *(Respuesta: `Recall@30` y `Precision@30`)*.
2. Siguiente lectura: [03-guia-pruebas-fine-tuning.md](./03-guia-pruebas-fine-tuning.md).
