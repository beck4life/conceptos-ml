# 03. Algoritmos y Estadística Práctica para ML

> **Dudas clave que resuelve:**
> - ¿Es `LogisticRegression` un algoritmo de Machine Learning?
> - ¿Necesito ser experto en estadística y matemáticas para hacer ML?
> - ¿Cómo se traduce entender los algoritmos en decisiones concretas de código y arquitectura?

---

## 1. ¿Cuánta estadística y algoritmos necesitas saber realmente?

**Sí necesitas bases prácticas, pero NO necesitas ser matemático ni programar algoritmos desde cero.**

Las librerías (`scikit-learn`, `LightGBM`, `XGBoost`, `PyTorch`) ya tienen toda la matemática implementada. Tu trabajo es entender **qué hace cada algoritmo a alto nivel, cuándo elegirlo y cómo diagnosticar cuándo falla**.

### Qué tanto profundizar según tu rol
- **ML Engineer / MLOps (perfil ingeniería):** Bases sólidas de conceptos clave, buen manejo de datos, pipelines, APIs, despliegue y monitoreo.
- **Data Scientist:** Mayor profundidad en estadística, probabilidad, pruebas A/B y *feature engineering*.
- **ML Researcher:** Matemática avanzada (cálculo, álgebra lineal, optimización) para inventar algoritmos nuevos.

> **Resumen práctico:** Con estadística básica (promedios, distribuciones, correlación, probabilidad, métricas de error) y entender intuitivamente los 5 o 6 algoritmos principales es más que suficiente para construir proyectos reales.

---

## 2. Caso clásico: `LogisticRegression` (Regresión Logística)

Sí, es uno de los algoritmos clásicos más fundamentales de **ML supervisado**.

- **Cuidado con el nombre:** Aunque dice "regresión", se usa para **clasificación** (fraude/no fraude, spam/no spam), no para predecir números continuos.
- **Cómo funciona en simple:**
  1. Asigna un peso a cada variable de entrada (monto, hora, intentos, etc.).
  2. Suma todo y pasa el resultado por una **función sigmoide**, que convierte el número en una **probabilidad entre 0 y 1** (ej. `0.85` = 85% de probabilidad de fraude).
  3. Si supera un umbral (ej. `0.5`), predice clase `1`; si no, clase `0`.
- **Por qué se sigue usando tanto:**
  - Muy rápida de entrenar y predecir.
  - Altamente interpretable (muy exigido en banca y riesgo crediticio).
  - Es el **baseline ideal**: primero entrenas una Regresión Logística y luego verificas si un modelo más complejo (LightGBM/XGBoost) realmente la supera.

---

## 3. Cómo entender los algoritmos impacta tu código y arquitectura

La idea no es memorizar fórmulas, sino usar los algoritmos como **piezas de arquitectura**:

| Lo que entiendes del algoritmo | Qué haces en tu código / arquitectura |
|---|---|
| `LogisticRegression` y `k-NN` son sensibles a la escala | Aplicas `StandardScaler` / normalización antes de entrenar |
| Los árboles (`LightGBM`, `XGBoost`) toleran escalas distintas y nulos | No necesitas escalar y manejan valores faltantes nativamente |
| Un modelo lineal solo captura relaciones simples | Cuando hay combinaciones complejas (monto alto + 3 a.m. + dispositivo nuevo), pasas a Gradient Boosting |
| Los árboles evalúan una fila a la vez (no tienen "memoria") | Precalculas *features* históricas/de velocidad (ej. `tx_ultimos_10_min`) y las sirves desde un caché rápido como **Redis** |
| Los modelos supervisados solo reconocen patrones vistos en el pasado | Agregas un modelo no supervisado (**Isolation Forest**) para detectar fraudes totalmente nuevos |
| El modelo devuelve una probabilidad (0 a 1), no solo 0 o 1 | En vez de cortar en `0.5`, defines 3 zonas de negocio (Aprobar / Pedir 2FA / Bloquear) |
| El negocio exige explicar por qué se rechazó un pago o crédito | Usas modelos interpretables o árboles + **SHAP** para mostrar las razones principales al analista |

---

## Ponlo en práctica

1. Piensa en una decisión técnica: si te entregan una tabla con 50 columnas (con valores nulos y escalas muy distintas) para predecir impago de créditos:
   - ¿Qué modelo usarías como **baseline** y qué preprocesamiento obligatorio necesita? *(Pista: Regresión Logística + imputación de nulos + escalado)*.
   - ¿Qué modelo probarías después para mejorar el rendimiento? *(Pista: LightGBM / XGBoost / RandomForest)*.
2. Siguiente lectura: [04-modelos-clasificacion-vs-decision.md](./04-modelos-clasificacion-vs-decision.md).
