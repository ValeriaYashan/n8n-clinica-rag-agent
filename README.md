# n8n-clinica-rag-agent

Workflow público de **n8n** que implementa un **Agente IA con RAG** (búsqueda en base de conocimiento) orientado a un caso “clínica”, con:
- **Memoria conversacional** en **Postgres**
- **Vector Store** en **Supabase** (retrieval como herramienta)
- **Pipeline de ingesta**: descarga un PDF desde Google Drive → lo procesa como documento → genera embeddings → inserta en Supabase

> ⚠️ Repo público: este workflow está publicado **sin secretos**. Debés configurar credenciales y reemplazar placeholders antes de ejecutarlo.

---

## Archivo del workflow

- `workflows/clinica_rag_agent_ingesta_drive_supabase.json`

---

## Qué hace (alto nivel)

### 1) Chat / Agente IA
- Trigger: **Chat Trigger** (`When chat message received`)
- `AI Agent` con:
  - `OpenAI Chat Model` (ej: `gpt-4.1-mini`)
  - `Postgres Chat Memory` (ventana de memoria configurada en el nodo)
  - Tool: `Supabase Vector Store` en modo **retrieve-as-tool** para traer información relevante de la base

### 2) Ingesta de conocimiento (PDF → Vector Store)
- `Google Drive` → **Download file** (PDF)
- `Default Data Loader` → parsea el binario como documento
- `OpenAI Embeddings` → genera embeddings
- `Supabase Vector Store` (insert) → guarda chunks/embeddings en tabla `documents`
- Query de recuperación: `match_documents` (según el nodo)

---

## Qué NO incluye (por seguridad)

Este repo **no** incluye:
- Tokens/API keys
- IDs sensibles reales (Spreadsheet IDs, Drive file IDs privados, etc.)
- Emails reales

---

## Requisitos (para que funcione)

### Credenciales en n8n
Crear y asignar estas credenciales:
- **OpenAI** (para Chat Model y Embeddings)
- **Postgres** (para memoria del chat)
- **Supabase** (Vector Store)
- **Google Drive** (para descargar el PDF a indexar)

### Infra mínima
- **Supabase**:
  - tabla `documents`
  - función/query `match_documents` (o ajustar el nombre en el nodo si tu setup usa otro)
- **Postgres** accesible desde n8n para guardar memoria

---

## Configuración (placeholders a reemplazar)

Después de importar el workflow en n8n:

1) **Asignar credenciales** en cada nodo (OpenAI, Postgres, Supabase, Drive).
2) **Google Drive (Download file)**:
   - Reemplazar `fileId` por un PDF que puedas compartir o un PDF de prueba.
   - Recomendación: usar un PDF público/no sensible (ej. folleto demo).
3) **Supabase Vector Store**:
   - Confirmar tabla `documents` y función `match_documents`.
4) **Modelo OpenAI**:
   - Ajustar modelo si querés (mantener uno liviano para demo).

---

## Cómo probar (demo pública)

### A) Probar la ingesta
1. Ejecutá el workflow (o la rama de ingesta) con un PDF de prueba.
2. Verificá en Supabase que se insertaron registros en `documents`.

### B) Probar el chat
1. Abrí el Chat del workflow (según tu entorno n8n).
2. Hacé una pregunta que esté respondida en el PDF cargado.
3. Verificá que el agente recupere contexto desde el Vector Store y responda.

---

## Buenas prácticas para repo público

- No subas PDFs internos ni datos de pacientes.
- No hardcodees tokens o URLs privadas dentro de nodos.
- Si vas a mostrar una demo, usá datos ficticios y documentos públicos.
- Versioná cambios del workflow en commits pequeños (mensajes claros).

---

## Estructura recomendada del repositorio

/workflows
clinica_rag_agent_ingesta_drive_supabase.json
/docs
setup-supabase.md
setup-postgres.md
README.md
