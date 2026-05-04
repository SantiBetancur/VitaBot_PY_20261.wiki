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

## Como trabaja el sistema (flujo alto nivel)

1. El usuario envia un mensaje desde el frontend.
2. `vitabot_endpoint_function` valida la peticion y determina si hay usuario autenticado.
3. Se obtiene embedding del mensaje y se buscan documentos similares en `rag.documents`.
4. Si hay contexto relevante, se construye prompt con fuentes y se consulta Claude.
5. Si no hay contexto pero la pregunta es de memoria, responde con historial.
6. Si no hay evidencia suficiente, devuelve una respuesta controlada indicando falta de informacion.
7. Cuando hay usuario autenticado, se persisten mensajes y actividad de sesion via `fn_sessions_management`.

## Tecnologias usadas

- Backend serverless: Zoho Catalyst Functions (Python)
- LLM respuesta: Anthropic Claude
- Embeddings: OpenAI `text-embedding-3-small`
- Base de datos: Supabase/PostgreSQL
- Frontend: Slate (chat UI)
- Ingestion offline: Python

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
create table rag.documents (
    id uuid primary key default uuid_generate_v4(),
    
    content text not null,
    
    -- Ajusta la dimensión según el modelo (ej: 1536 para text-embedding-3-small)
    embedding vector(1536) not null,
    
    source text,
    chunk_index int,
    
    metadata jsonb,
    
    embedding_model text default 'text-embedding-3-small',
    version int default 1,
    
    created_at timestamp with time zone default now()
);

create index documents_embedding_idx
on rag.documents
using ivfflat (embedding vector_cosine_ops)
with (lists = 100);
```


