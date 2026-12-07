# 01. Tutorial Práctico: RAG con PDF en Python Paso a Paso

> **Duda clave que resuelve:** ¿Cómo construir de manera simple un sistema RAG (*Retrieval-Augmented Generation*) que use la información de un PDF para responder preguntas con un LLM?

---

## 1. ¿Cómo funciona un RAG?

Un **RAG** funciona como un **examen a "libro abierto"** para el LLM: en lugar de reentrenar el modelo con tu PDF, buscas solo los fragmentos relevantes del documento y se los pasas en el prompt al momento de preguntar.

### Arquitectura en 2 fases
1. **Indexación (una sola vez por PDF):**
   `PDF` → Extraer texto → Dividir en fragmentos (*chunks*) → Convertir a vectores (*embeddings*) → Guardar en base de datos vectorial.
2. **Consulta (cada vez que el usuario pregunta):**
   `Pregunta` → Buscar los *chunks* más similares en la base vectorial → Armar prompt con `(Contexto + Pregunta)` → El LLM responde usando esa información.

---

## 2. Implementación Simple en Python (`PyPDF` + `ChromaDB` + `Gemini`)

`ChromaDB` funciona local y genera los *embeddings* automáticamente:

```bash
pip install pypdf chromadb google-genai
```

```python
import chromadb
from pypdf import PdfReader
from google import genai

# --- FASE 1: INDEXAR EL PDF ---

# 1. Leer el texto del PDF
reader = PdfReader("mi_documento.pdf")
texto_completo = "\n".join(page.extract_text() or "" for page in reader.pages)

# 2. Dividir en fragmentos (chunks) con solapamiento (overlap)
def crear_chunks(texto: str, tamano: int = 800, overlap: int = 100) -> list[str]:
    chunks = []
    for i in range(0, len(texto), tamano - overlap):
        chunks.append(texto[i : i + tamano])
    return chunks

chunks = crear_chunks(texto_completo)

# 3. Guardar en ChromaDB (crea embeddings automáticamente)
chroma = chromadb.Client()
coleccion = chroma.create_collection(name="mi_pdf")

coleccion.add(
    documents=chunks,
    ids=[f"chunk_{i}" for i in range(len(chunks))],
)

# --- FASE 2: CONSULTAR AL LLM ---

def preguntar(pregunta: str) -> str:
    # 4. Recuperar los 3 fragmentos más relevantes
    resultados = coleccion.query(query_texts=[pregunta], n_results=3)
    contexto = "\n---\n".join(resultados["documents"][0])

    # 5. Enviar contexto + pregunta al LLM
    prompt = f"""
    Responde la pregunta usando ÚNICAMENTE la información del siguiente contexto.
    Si la respuesta no está en el contexto, di "No encontré esa información en el documento".

    Contexto:
    {contexto}

    Pregunta: {pregunta}
    """

    client = genai.Client()  # usa la variable de entorno GEMINI_API_KEY
    response = client.models.generate_content(
        model="gemini-2.5-flash",
        contents=prompt,
    )
    return response.text

print(preguntar("¿Cuál es la política de reembolsos?"))
```

---

## 3. Puntos Clave para Producción

- **Solapamiento (`overlap`):** Repetir ~10–15% del texto entre *chunks* evita cortar una idea o frase importante a la mitad.
- **Control de alucinaciones:** Indicar explícitamente en el prompt que responda **solo** con el contexto provisto.
- **PDFs escaneados o tablas complejas:** `pypdf` solo extrae texto seleccionable. Para imágenes escaneadas necesitas OCR o pasar las páginas a un modelo multimodal para convertirlas a Markdown antes de hacer *chunking*.
- **Persistencia:** Usa `chromadb.PersistentClient(path="./db")` (o **PostgreSQL + pgvector**, **Qdrant**, **Pinecone**) para no re-indexar el PDF en cada ejecución.
- **Evaluación:** Mide **`Recall@K`** (¿apareció el fragmento correcto en el Top 3/5?) para saber si el error está en la búsqueda o en el LLM.

---

## Ponlo en práctica

1. Guarda este script en un archivo `rag_demo.py`, coloca cualquier PDF tuyo en la misma carpeta y hazle 3 preguntas (2 que estén en el PDF y 1 que **no** esté, para comprobar que no alucina).
2. Siguiente lectura: [02-stack-multiagente-y-frameworks.md](./02-stack-multiagente-y-frameworks.md).
