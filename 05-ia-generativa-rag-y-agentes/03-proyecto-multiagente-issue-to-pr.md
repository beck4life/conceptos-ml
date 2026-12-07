# 03. Proyecto Práctico Multiagente: "Issue-to-PR Squad"

> **Dudas clave que resuelve:**
> - ¿Cómo sería un proyecto realista para poner en práctica sistemas multiagente y automatización de desarrollo de software?
> - ¿Es obligatorio construir una interfaz gráfica (UI) propia desde el inicio?

---

## 1. Qué construye este proyecto

**"Issue-to-PR Squad"** es un equipo multiagente que toma un issue de GitHub etiquetado con `ai-ready`, analiza el repositorio, diseña un plan, escribe el código y los tests en un contenedor aislado, verifica calidad/seguridad y abre un **Pull Request listo para revisión humana**.

### Los 5 Agentes del Equipo
1. **Planner (Arquitecto):** Lee el issue y explora el repo; produce un plan técnico (archivos a tocar y casos de prueba). Si el issue es ambiguo, comenta en GitHub pidiendo aclaración y detiene el flujo.
2. **Coder (Desarrollador):** Trabaja en un sandbox Docker efímero, crea la rama, implementa el código y escribe tests unitarios.
3. **QA / Verifier (Ejecutor):** Corre linter, typecheck y tests dentro del sandbox. **Ciclo de autocorrección:** si algo falla, devuelve el traceback al Coder (máximo 3 intentos).
4. **Reviewer (Calidad y Seguridad):** Inspecciona el `git diff` y corre análisis estático (`Semgrep` / `Gitleaks`). Si hay observaciones, devuelve feedback al Coder.
5. **Publisher (Entrega):** Hace commit, `git push` y abre el PR con resumen técnico, archivos tocados y reporte de tests.

### Flujo del Grafo (LangGraph)
```text
GitHub Issue ("ai-ready")
        │
        ▼
  [1. Planner] ──(¿ambiguo?)──► Comenta en el Issue y termina
        │
        ▼ (Opcional: pausa Human-in-the-Loop para aprobar plan)
  [2. Coder] ◄──────────────────────────┐
        │                               │ (reintento con error/feedback,
        ▼                               │  máx. 3 ciclos)
  [3. QA / Tests] ──(¿falló?)───────────┤
        │ (pasa)                        │
        ▼                               │
  [4. Reviewer] ────(¿cambios req.?)────┘
        │ (aprobado)
        ▼
  [5. Publisher] ──► Abre Pull Request en GitHub
```

---

## 2. Roadmap de Construcción por Fases

- **Fase 1 — MVP funcional (1–2 semanas):** Sin UI propia. Un script/API recibe un número de issue, ejecuta `Planner → Coder → Tests` en Docker y abre un PR en un repo de prueba.
- **Fase 2 — Multiagente robusto:** Agregar ciclo de autocorrección con límite de intentos, agente `Reviewer`, trazabilidad en **Langfuse** y herramientas vía **MCP**.
- **Fase 3 — Nivel producción:** Webhooks automáticos de GitHub, dashboard en Next.js con *Human-in-the-Loop* y un **banco de 10 issues reales (Evals)** para medir tasa de éxito y costo por PR.

---

## 3. ¿Hace falta construir una UI propia?

**No al principio.** Existen 3 niveles de interfaz según la madurez del proyecto:

1. **Nivel 1 — Sin UI propia (GitOps / ChatOps) — Ideal para MVP:**
   - GitHub/Jira es la interfaz: pones etiqueta `ai-ready` → el agente comenta el plan → un humano comenta `/approve` → el agente abre el PR.
   - Opcional: notificaciones en Slack/Teams con botones *Aprobar / Rechazar*.
2. **Nivel 2 — UI de terceros para monitoreo (sin programarla):**
   - **Langfuse** o **LangGraph Studio** ya te dan una interfaz web lista para inspeccionar el grafo, prompts, errores y costos por ejecución.
3. **Nivel 3 — UI propia (Next.js / React) — Para producto o escala empresarial:**
   - Justificada cuando necesitas monitoreo en vivo (logs del sandbox), edición cómoda de diffs/planes, panel de configuración (repos, modelos, límites de gasto) y métricas de negocio (tasa de éxito y costo promedio por PR).

> **Recomendación práctica:** Empieza con **GitHub como interfaz + Langfuse para trazabilidad**. Construye la UI propia solo cuando el núcleo multiagente ya resuelva código real de forma confiable.

---

## Ponlo en práctica

1. Crea un repositorio de pruebas pequeño (ej. una API con 2 endpoints y `pytest`).
2. Implementa primero solo el grafo lineal `Planner → Coder → QA` en **LangGraph** dentro de un contenedor Docker local.
3. Una vez que logre pasar un test automáticamente, agrega el bucle condicional `QA → Coder` (máx. 3 intentos) y conéctalo a **Langfuse**.
