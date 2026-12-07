# 02. Stack Tecnológico Multiagente y Frameworks (LangChain vs. LangGraph)

> **Dudas clave que resuelve:**
> - ¿Qué stack tecnológico se necesita para construir sistemas multiagente orientados a automatizar desarrollo de software (SDLC)?
> - ¿Qué diferencia hay entre **LangChain** y **LangGraph**?
> - Entre LangGraph, CrewAI/AutoGen y PydanticAI/ADK, ¿se usan los tres juntos o se elige uno?

---

## 1. Regla de Selección: Elige UNA herramienta por capa

No usas LangGraph, CrewAI y PydanticAI a la vez: **son alternativas que compiten en la misma capa** (orquestación). Lo mismo aplica a bases vectoriales, observabilidad o sandboxes: eliges **una** opción por capa.

### ¿Cómo elegir tu framework de orquestación?
- **LangGraph:** Elige este si necesitas **control fino y determinismo** sobre el flujo (estados, ciclos/bucles de reintento, ramificaciones, *checkpoints* y *Human-in-the-Loop*). Es la opción más usada en producción para SDLC.
- **CrewAI / AutoGen (AG2):** Elige estos si quieres prototipar rápido modelando el trabajo como un equipo por roles (Arquitecto, Dev, QA, Reviewer) con mayor abstracción.
- **PydanticAI / OpenAI Agents SDK / Google ADK:** Elige estos si prefieres algo más ligero, tipado y cercano a Python puro, fácil de depurar. *(En TypeScript: Mastra o Vercel AI SDK).*

---

## 2. LangChain vs. LangGraph: ¿uno reemplaza al otro?

**No.** Cumplen roles distintos y se complementan:

- **LangChain (los ladrillos):** Componentes e integraciones con el mundo exterior — conectores de LLMs (`langchain-openai`, `langchain-anthropic`, `langchain-google-genai`), *document loaders*, *text splitters*, *retrievers* (RAG) y utilidades de *tools*.
- **LangGraph (el plano y director de obra):** Motor de orquestación que coordina a los agentes — grafos con estado, ciclos, persistencia (*checkpoints*), *Human-in-the-Loop* y *handoffs* entre agentes.

En la práctica eliges uno de dos estilos:
1. **LangGraph + LangChain (lo más común):** LangGraph orquesta el flujo y dentro de los nodos usas conectores/retrievers de LangChain.
2. **Solo LangGraph + SDKs nativos/LiteLLM:** Usas LangGraph como máquina de estados y dentro de cada nodo llamas directo al SDK de Anthropic/OpenAI/Gemini o MCP.

---

## 3. Stack Multiagente Completo por Capas (para SDLC)

| Capa | Herramientas recomendadas |
|---|---|
| **1. Orquestación y Protocolos** | **LangGraph** (o CrewAI / PydanticAI) + **MCP** (*Model Context Protocol*, para conectar repos, Jira, DBs, terminal) + **A2A** (*Agent-to-Agent*) |
| **2. LLMs y Routing** | Claude, Gemini, GPT (modelos rápidos para *triage* + razonamiento para arquitectura/debugging); Open-Weights (Qwen-Coder, DeepSeek, Llama con vLLM/Ollama); **AI Gateway:** `LiteLLM` o `Portkey` |
| **3. Sandboxing (Crítico para código)** | **E2B**, Daytona, Modal, Firecracker o **Docker/Podman** aislado con gVisor/Kata + Devcontainers |
| **4. Memoria e Indexación de Código** | **Tree-sitter** (AST), `ripgrep`/`Zoekt`, LSP; **Vector DB (RAG):** PostgreSQL + `pgvector` o Qdrant; **Estado:** PostgreSQL (checkpoints) + Redis |
| **5. Workflows e Integraciones SDLC** | **Temporal.io** (workflows durables con pausas/aprobaciones) o BullMQ/Celery; GitHub Apps / Actions, Jira/Linear/Azure DevOps, Slack/Teams; Playwright, pytest, Semgrep, Gitleaks |
| **6. Backend y Panel (UI)** | Python (**FastAPI** + Pydantic + WebSockets/SSE) + **Next.js / React + TypeScript**, Tailwind, Monaco Editor (diffs), React Flow (grafos) |
| **7. Observabilidad, Evals y Seguridad** | **Langfuse** (open-source) / LangSmith / Arize Phoenix + OpenTelemetry; **Evals:** Promptfoo, DeepEval, Braintrust; RBAC y ramas protegidas |
| **8. Infraestructura** | Docker + Kubernetes (KEDA) en AWS/GCP/Azure + Terraform / OpenTofu |

### Stack pragmático para empezar (MVP sin sobreingeniería)
- **Agentes y API:** Python + FastAPI + **LangGraph** + **MCP**
- **LLMs:** **LiteLLM** (enrutando entre Claude/Gemini/GPT)
- **Sandbox:** **E2B** o Docker aislado
- **Persistencia:** PostgreSQL (`pgvector`) + Redis + GitHub Actions (o Temporal)
- **Observabilidad:** **Langfuse**

Siguiente lectura (proyecto práctico completo): [03-proyecto-multiagente-issue-to-pr.md](./03-proyecto-multiagente-issue-to-pr.md).
