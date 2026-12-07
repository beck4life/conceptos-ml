# 01. Métricas Clave y Manejo de Datos Desbalanceados

> **Dudas clave que resuelve:**
> - ¿Por qué `Accuracy` engaña en fraude o cáncer?
> - ¿Cuál es la diferencia entre `Precision`, `Recall`, `F1-Score` y `PR-AUC`?
> - ¿Cómo se elige el umbral de decisión?

---

## 1. La trampa de la `Accuracy` (Exactitud)

En español a veces se confunde *Accuracy* con *Precision*, pero son distintas:
- **Accuracy:** Porcentaje total de aciertos (positivos + negativos juntos).
- **Por qué falla en datos desbalanceados:** Si el 99.8% de las transacciones NO son fraude (o el 95% de las radiografías son sanas), un modelo inútil que **siempre dice "no"** tendría **99.8% de Accuracy**, pero **0% de utilidad**.
- **Regla:** En fraude y medicina, **nunca** uses Accuracy como métrica principal; repórtala solo como referencia.

---

## 2. Matriz de Confusión: la base de todo

| | Predijo Negativo (0) | Predijo Positivo (1) |
|---|---|---|
| **Real Negativo (0)** | **TN** (Verdadero Negativo) | **FP** (Falso Positivo — falsa alarma) |
| **Real Positivo (1)** | **FN** (Falso Negativo — caso que se escapó) | **TP** (Verdadero Positivo — acierto) |

---

## 3. Precision, Recall y F1 / F2-Score

### Precision (Precisión)
*"De todo lo que el modelo marcó como positivo, ¿cuánto realmente lo era?"*
```text
Precision = TP / (TP + FP)
```
- Baja Precision en **cáncer** = demasiadas falsas alarmas y biopsias innecesarias.
- Baja Precision en **fraude** = bloquear tarjetas de clientes legítimos (fricción y pérdida de ventas).

### Recall (Sensibilidad)
*"De todos los positivos reales que existían, ¿cuántos logró atrapar el modelo?"*
```text
Recall = TP / (TP + FN)
```
- Bajo Recall en **cáncer** = dejar pasar un paciente con cáncer sin diagnosticar.
- Bajo Recall en **fraude** = dejar pasar robos reales.

### F1-Score y F2-Score
El **F1-Score** combina Precision y Recall usando la **media armónica** (no un promedio simple):
```text
F1 = 2 × (Precision × Recall) / (Precision + Recall)
```
- **Por qué media armónica:** Castiga duramente si una de las dos es mala. Ejemplo: si `Recall = 100%` y `Precision = 2%`, el promedio simple sería `51%`, pero el **F1 = 3.9%**, delatando de inmediato que el modelo no sirve.
- **F1-Score:** Cuando Precision y Recall importan por igual.
- **F2-Score:** Cuando importa más el **Recall** (muy usado en medicina, donde perder un cáncer es más grave que una falsa alarma).

---

## 4. Curvas Globales: ROC-AUC vs. PR-AUC

- **ROC-AUC:** Mide qué tan bien separa positivos de negativos en todos los umbrales posibles.
- **PR-AUC (Precision-Recall AUC):** Es **más informativa que ROC-AUC** cuando hay desbalanceo severo (0.1%–1% de positivos, como fraude).

---

## 5. Ajuste de Umbral (Threshold Tuning)

Los modelos devuelven una **probabilidad entre 0 y 1**, no solo `0` o `1`. No tienes que cortar en `0.5`:
- **Ejemplo en cáncer:** Bajar el umbral a `0.25` o `0.35` para maximizar sensibilidad (no perder casos reales).
- **Ejemplo en fraude (3 zonas de decisión):**
  - `score < 0.25` → **Aprobar** automáticamente.
  - `0.25 – 0.75` → **Pedir 2FA / OTP** o revisión manual.
  - `score > 0.75` → **Bloquear** automáticamente.

### Métricas de Regresión (referencia rápida)
Si predices un número continuo (ej. precio o monto):
- **MAE:** Error absoluto promedio (en las mismas unidades del target).
- **MSE / RMSE:** Penalizan más los errores grandes (RMSE queda en las unidades del target).
- **R²:** Proporción de la varianza explicada por el modelo.

---

## Ponlo en práctica

1. Calcula mentalmente: si un modelo de fraude marca 100 alertas, 20 son fraudes reales y existían 25 fraudes en total:
   - `Precision` = `20 / 100 = 20%`
   - `Recall` = `20 / 25 = 80%`
2. Siguiente lectura: [02-recall-at-k-y-calibracion.md](./02-recall-at-k-y-calibracion.md).
