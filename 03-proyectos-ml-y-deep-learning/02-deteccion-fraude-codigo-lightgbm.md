# 02. Tutorial Práctico: Detección de Fraude en Python con LightGBM

> **Objetivo:** Tener un ejemplo completo y ejecutable para entrenar, evaluar, guardar e inferir en tiempo real con un clasificador tabular (`LightGBM`), manejando desbalanceo y umbrales de negocio.

---

## 1. Instalación

```bash
pip install lightgbm pandas scikit-learn joblib
```

---

## 2. Entrenamiento y Evaluación

Supón un archivo `transacciones.csv` con columnas como `monto`, `hora`, `intentos_1h`, `distancia_km`, `es_internacional` y la etiqueta `es_fraude` (`0` o `1`):

```python
import pandas as pd
import joblib
import lightgbm as lgb
from sklearn.model_selection import train_test_split
from sklearn.metrics import (
    classification_report,
    confusion_matrix,
    roc_auc_score,
    average_precision_score,
    f1_score,
)

# 1. Cargar datos
df = pd.read_csv("transacciones.csv")
X = df.drop(columns=["es_fraude"])
y = df["es_fraude"]

# 2. Dividir en entrenamiento y prueba
# NOTA: En producción real de fraude, divide por FECHA (pasado=train, futuro=test)
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, stratify=y, random_state=42
)

# 3. Compensar clases desbalanceadas (ej. 99% legítimo, 1% fraude)
scale_pos_weight = (y_train == 0).sum() / (y_train == 1).sum()

# 4. Configurar y entrenar LightGBM
model = lgb.LGBMClassifier(
    n_estimators=500,
    learning_rate=0.05,
    num_leaves=31,
    scale_pos_weight=scale_pos_weight,
    random_state=42,
)

model.fit(
    X_train,
    y_train,
    eval_set=[(X_test, y_test)],
    callbacks=[lgb.early_stopping(stopping_rounds=50, verbose=False)],
)

# 5. Evaluar con métricas adecuadas para desbalanceo
probs = model.predict_proba(X_test)[:, 1]  # Probabilidad de fraude (0.0 a 1.0)

umbral = 0.5  # Ajusta (ej. 0.3 o 0.7) según el costo de falsas alarmas vs. fraudes perdidos
preds = (probs >= umbral).astype(int)

print(f"AUC-ROC:  {roc_auc_score(y_test, probs):.4f}")
print(f"PR-AUC:   {average_precision_score(y_test, probs):.4f}")
print(f"F1-Score: {f1_score(y_test, preds):.4f}\n")
print("Matriz de confusión:\n", confusion_matrix(y_test, preds))
print("\nReporte detallado:\n", classification_report(y_test, preds))

# 6. Guardar el modelo entrenado
joblib.dump(model, "modelo_fraude_lgbm.pkl")
```

---

## 3. Inferencia en Tiempo Real (Capa de Decisión)

```python
import pandas as pd
import joblib

model = joblib.load("modelo_fraude_lgbm.pkl")

# Nueva transacción que llega a tu API
nueva_tx = pd.DataFrame([{
    "monto": 1850.00,
    "hora": 3,
    "intentos_1h": 6,
    "distancia_km": 950.0,
    "es_internacional": 1,
}])

prob_fraude = model.predict_proba(nueva_tx)[0, 1]

# Traducir probabilidad a reglas de negocio
if prob_fraude >= 0.80:
    accion = "BLOQUEAR"
elif prob_fraude >= 0.40:
    accion = "PEDIR_2FA"
else:
    accion = "APROBAR"

print(f"Probabilidad de fraude: {prob_fraude:.2%} -> Acción: {accion}")
```

---

## Notas clave para llevarlo más allá

- **Cambiar a XGBoost o CatBoost:** El código es prácticamente idéntico; solo reemplazas `lgb.LGBMClassifier` por `xgb.XGBClassifier` o `catboost.CatBoostClassifier`.
- **Evitar Training-Serving Skew:** Si agregas preprocesamiento (escalado, encoding), envuelve todo dentro de un `sklearn.pipeline.Pipeline` antes de hacer `joblib.dump`.
- **Feature Engineering:** Tu mayor salto de precisión vendrá de agregar columnas como `gasto_promedio_30d`, `tiempo_desde_ultima_compra` o `tarjetas_en_misma_ip`.

Siguiente tema (Visión por computadora): [03-vision-medica-arquitectura-y-modelos.md](./03-vision-medica-arquitectura-y-modelos.md).
