# Vita Bot

## Objetivo general

Vita Bot es un asistente especializado en Deluge. Su objetivo es responder preguntas tecnicas con base en dos fuentes controladas:

- El historial de conversacion del usuario.
- La documentacion cargada en la base de conocimiento (RAG).

La app evita respuestas inventadas cuando no hay evidencia suficiente en esas fuentes.

## Que problema resuelve

La aplicacion resuelve el problema de consultar rapidamente documentacion de Zoho/Deluge y combinarla con el contexto de una conversacion real, para generar respuestas tecnicas utiles y consistentes.

## Componentes principales

- `Frontend (Slate)`: [Interfaz de chat para que el usuario envie mensajes y reciba respuestas.](https://github.com/SantiBetancur/VitaBot_PY_20261/wiki/Frontend-Slate)
- `functions/vitabot_endpoint_function`: [App serverless principal que recibe mensajes, busca contexto semantico y genera la respuesta final.](https://github.com/SantiBetancur/VitaBot_PY_20261/wiki/Vitabot_Endpoint_Function)
- `functions/fn_sessions_management`: [App serverless de soporte para usuarios, sesiones y mensajes en base de datos.](https://github.com/SantiBetancur/VitaBot_PY_20261/wiki/Funci%C3%B3n-de-Manejo-de-Sesiones)
- `UploadDocumentation`: [Proceso offline que ingiere PDFs, crea chunks, genera embeddings y los inserta en `rag.documents`.](https://github.com/SantiBetancur/VitaBot_PY_20261/wiki/Carga-de-Documentaci%C3%B3n)

-Para la versión final del producto la lógica de la función fn_sessions_management se mezclo con la de vitabot_endpoint_function y en el mvp final toda esta lógica queda en la función vitabot_endpoint_function.

## Como trabaja el sistema (flujo alto nivel)

1. El usuario envia un mensaje desde el frontend.
2. La aplicación empaqueta ese mensaje junto con el historial de la conversación y lo manda al servidor.
3. El servidor recibe todo y coordina los pasos que siguen.
4. Se verifica si el usuario está registrado. Si lo está, el sistema lo reconoce y recupera o crea su perfil interno. 
5. Se recupera el historial de conversación.
6. El mensaje del usuario se convierte en un formato que permite buscarlo semánticamente, y se consulta la base de conocimiento para encontrar los     documentos más relevantes.
7. Si el contenido más relevante proviene de una función específica, el sistema reconstruye esa función completa para tener todo el contexto.
8. Con ese contexto en mano, se arma el prompt y se le pide a Claude que genere una respuesta.
9. Si el usuario está autenticado, el intercambio queda guardado en la base de datos y se actualiza la sesión.
10. El frontend recibe la respuesta junto con las fuentes utilizadas y la muestra al usuario.

## Tecnologias usadas

- Backend serverless: Zoho Catalyst Functions (Python)
- LLM respuesta: Anthropic Claude
- Embeddings: OpenAI `text-embedding-3-small`
- Base de datos: Supabase/PostgreSQL
- Frontend: Slate (chat UI)
- Ingestion offline: Python
- Python - tiktoken - pypdf - PyMuPDF - tesseract: Extracción y chunking de PDFs.
- pgvector RPC: Búsqueda semántica server-side

## Resultado funcional

Con esta arquitectura, Vita Bot responde de forma mas confiable para casos de Deluge, porque combina recuperacion de contexto documental con memoria conversacional y persistencia de sesiones.

---

## Base de datos y esquema

Para la base de datos utilizamos dos esquemas, uno llamado **rag** para la documentación de la app y otro llamado **app** para manejar las sesiones de cada usuario y mantener un historial de chats y sesiones.

Esta es la estructura de las tablas en cada esquema.

```sql
-- users
CREATE TABLE app.users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  external_id TEXT UNIQUE,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- sessions
CREATE TABLE app.sessions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES app.users(id) ON DELETE CASCADE,
  created_at TIMESTAMPTZ DEFAULT now(),
  last_activity TIMESTAMPTZ DEFAULT now()
);

-- messages
CREATE TABLE app.messages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  session_id UUID REFERENCES app.sessions(id) ON DELETE CASCADE,
  role TEXT CHECK (role IN ('user', 'assistant')),
  content TEXT,
  sources JSONB,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- documents
CREATE TABLE rag.documents (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  content TEXT NOT NULL,
  embedding VECTOR(1536) NOT NULL,   -- text-embedding-3-small
source TEXT,                       -- ej: deluge/guide.pdf | functions/fn.deluge | url/...
  chunk_index INT,
  metadata JSONB,                    -- product, file_name, page_start/end, section_title, etc.
  embedding_model TEXT DEFAULT 'text-embedding-3-small',
  version INT DEFAULT 1,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- Índice IVFFlat para búsqueda aproximada por coseno
CREATE INDEX documents_embedding_idx ON rag.documents
USING ivfflat (embedding vector_cosine_ops) WITH (lists = 100);

-- Función RPC usada por el backend para búsqueda semántica
-- (debe existir en Supabase antes del primer despliegue)
CREATE OR REPLACE FUNCTION rag.match_documents(
  query_embedding VECTOR(1536),
  match_threshold FLOAT,
  match_count INT
) RETURNS TABLE(id UUID, content TEXT, source TEXT, similarity FLOAT)
LANGUAGE SQL STABLE AS $$
  SELECT id, content, source,
         1 - (embedding <=> query_embedding) AS similarity
  FROM rag.documents
  WHERE 1 - (embedding <=> query_embedding) > match_threshold
  ORDER BY similarity DESC
  LIMIT match_count;
$$;

```








