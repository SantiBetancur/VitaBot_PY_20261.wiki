# Functions App - vitabot_endpoint_function

## Que es

`vitabot_endpoint_function` es el backend principal y orquestador central del sistema. Recibe los mensajes del frontend, coordina autenticación, recuperación de contexto (RAG), generación de respuesta con Claude y persistencia conversacional. Tras el refactor más reciente, absorbió completamente la lógica de `fn_sessions_management`, que fue eliminada como función independiente.

## Objetivo

Responder preguntas tecnicas sobre Deluge/Zoho usando una estrategia controlada:

- Priorizar contexto recuperado de documentacion cargada.
- Mantener continuidad con historial de conversacion.
- Evitar respuestas fuera de fuentes permitidas cuando no hay evidencia.

## Responsabilidades clave

- Gestionar rutas HTTP y CORS.
- Parsear y validar peticiones entrantes.
- Resolver usuario autenticado (si aplica) y sesion.
- Generar embedding del mensaje del usuario.
- Buscar documentos similares en `rag.documents`.
- Construir contexto para el prompt.
- Invocar Claude para generar respuesta.
- Devolver respuesta con metadatos (`sources`, `has_context`, `session_id`, etc.).
- Persistir conversación (sesiones y mensajes) cuando hay usuario autenticado.

## Logica de decision (alto nivel)

1. Si hay documentos relevantes: responde con contexto documental + historial.
2. Si no hay documentos pero la pregunta es de memoria: responde usando solo historial.
3. Si no hay evidencia suficiente: devuelve mensaje controlado de insuficiencia de informacion.


## Lógica de autenticación

El frontend obtiene el `user_id` del usuario logueado mediante el Web SDK de Catalyst y lo envía como `authenticated_user_id` en cada request. El backend lo verifica contra el Admin SDK de Catalyst (`get_user_details`) y, si es válido, busca o crea el usuario en `app.users` de Supabase. Si falla o no se envía, la solicitud continúa en modo invitado.


## Integraciones

- OpenAI: generacion de embeddings del mensaje del usuario.
- Supabase: lectura de documentos vectorizados desde `rag.documents`.
- Anthropic Claude: generacion de la respuesta final.
- Catalyst Auth/SDK: contexto de autenticacion y capacidades de runtime.

## Como encaja en la arquitectura

Es el orquestador central del sistema conversacional. Conecta UI, RAG y memoria de chat en un único flujo de respuesta. La lógica de sesiones y mensajes vive dentro de esta misma función (módulos `sessions.py`, `messages.py`, `users.py`), eliminando la dependencia externa con `fn_sessions_management`.

## Beneficios

- Respuestas mas precisas por uso de contexto documental.
- Control de riesgo de alucinacion al limitar fuentes.
- Soporte para usuarios autenticados y modo invitado.
- Búsqueda vectorial escalable directamente en PostgreSQL.
- Observabilidad funcional por logs y metadatos de respuesta.