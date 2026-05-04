# Functions App - vitabot_endpoint_function

## Que es

`vitabot_endpoint_function` es la app principal de ejecucion del asistente. Recibe mensajes del cliente, aplica reglas de negocio, consulta contexto documental, invoca el modelo de lenguaje y devuelve la respuesta final.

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
- Persistir conversacion a traves de `fn_sessions_management` cuando hay usuario autenticado.

## Logica de decision (alto nivel)

1. Si hay documentos relevantes: responde con contexto documental + historial.
2. Si no hay documentos pero la pregunta es de memoria: responde usando solo historial.
3. Si no hay evidencia suficiente: devuelve mensaje controlado de insuficiencia de informacion.

## Integraciones

- OpenAI: generacion de embeddings del mensaje del usuario.
- Supabase: lectura de documentos vectorizados desde `rag.documents`.
- Anthropic Claude: generacion de la respuesta final.
- Catalyst Auth/SDK: contexto de autenticacion y capacidades de runtime.
- `fn_sessions_management`: almacenamiento de usuarios/sesiones/mensajes.

## Como encaja en la arquitectura

Es el orquestador central del sistema conversacional. Conecta UI, RAG y memoria de chat en un unico flujo de respuesta.

## Beneficios

- Respuestas mas precisas por uso de contexto documental.
- Control de riesgo de alucinacion al limitar fuentes.
- Soporte para usuarios autenticados y modo invitado.
- Observabilidad funcional por logs y metadatos de respuesta.