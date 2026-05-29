# Frontend App — Slate

## Qué es

El frontend de Vita Bot es la aplicación de interfaz que permite al usuario conversar con el asistente y visualizar tanto la respuesta como el contexto documental utilizado cuando existe recuperación RAG.

## Objetivo

Entregar una experiencia de chat clara y rápida para consultas de Deluge/Zoho, conectada al backend de Catalyst y alineada con el flujo de sesiones del sistema.

## Responsabilidades principales

- Capturar mensajes del usuario y enviarlos al endpoint de backend.
- Mostrar respuestas del asistente con formato legible.
- Mostrar metadatos de respuesta relevantes (`sources`, estado de sesión, etc.).
- Mantener el contexto de sesión en cliente cuando el flujo lo requiera (`session_id`).
- Gestionar estados de UI: cargando, error, respuesta vacía, reconexión.
- Mostrar mensajes de error descriptivos y accionables ante fallos de red o API.  
- Permitir la carga de nuevo conocimiento (documentos, funciones Deluge, URLs) directamente desde el sidebar.

## Flujo funcional (alto nivel)

1. El usuario escribe una consulta en la interfaz.
2. El frontend obtiene el `authenticated_user_id` del SDK de Catalyst y arma el payload completo.
3. Envía la petición al endpoint `POST /message` con `message`, `session_id`, `chat_history` y `authenticated_user_id`.
4. Recibe la respuesta con `botResponse`, `sources`, `has_context`, `session_id` y metadatos.
5. Renderiza la respuesta en pantalla y actualiza el estado local de sesión.

## Flujo de carga de conocimiento

1. El usuario hace clic en el botón Conocimiento en el sidebar.
2. Se despliega un menú con tres opciones: subir documento, subir función o subir página web.
3. Se abre el modal correspondiente según la selección.
4. Al confirmar, se obtiene el `authenticated_user_id` y se realiza `POST` al endpoint de `fn_ingest_knowledge`.
5. Mientras procesa, un overlay bloquea la UI con animación. Al completar, se muestra el resultado.

## Integración con backend

- Endpoint principal: función Catalyst `vitabot_endpoint_function`.
- Método esperado: `POST`.
- CORS: el backend ya incorpora cabeceras CORS; el frontend debe usar el origen permitido.
- Contrato de respuesta esperado (resumen):
	- `status`
	- `message`
	- `botResponse`
	- `sources`
	- `has_context`
	- `session_id`

## Configuración recomendada

Mantener la URL del backend en variable de entorno para evitar hardcode:

```env
REACT_APP_API_URL=https://tu-backend.example.com
```

Si el proyecto usa Vite u otro bundler, adaptar el prefijo de variable (`VITE_...`) según corresponda.

## Consideraciones de UX importantes

- Persistir visualmente el estado de conversación para evitar pérdida de contexto.
- Distinguir claramente entre respuestas con contexto (`has_context=true`) y sin contexto.
- Mostrar `sources` cuando existan para dar trazabilidad al usuario.
- Comunicar errores de red/API con mensaje accionable (no solo "error").
- El caché de historial de chat está activado para mejorar la continuidad de sesión.

## Despliegue

- Puede desplegarse como sitio estático.
- URL producción: `https://vitabotclientapp-nkescpcn.onslate.com`.
- Verificar que el dominio de frontend esté permitido por CORS en el backend.
- Versionar variables de entorno por ambiente (dev, staging, prod).

## Resultado dentro de la arquitectura

El frontend actúa como capa de experiencia de usuario, mientras que la lógica de IA y persistencia vive en las funciones backend. Esta separación permite iterar UI sin tocar la lógica de recuperación/contexto y viceversa.