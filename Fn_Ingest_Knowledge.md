# Functions App - fn_ingest_knowledge 

## Que es

`fn_ingest_knowledge` permite a usuarios autenticados desde el frontend cargar conocimiento directamente a la base RAG sin necesidad de ejecutar scripts locales. Complementa a UploadDocumentation para el ciclo de vida dinámico de la base de conocimiento.

## Objetivo

Exponer endpoints HTTP para ingestar nuevas fuentes de conocimiento en tiempo real:

- Documentos (`PDF`, `DOCX`, `XLSX`).
- Funciones Deluge (código fuente).
- Páginas web (URL).

De esta manera, la base RAG puede actualizarse desde el frontend sin intervención del desarrollador.


## Responsabilidades clave

- Recibir y procesar archivos o contenido enviado desde el frontend.
- Extraer texto según el tipo de fuente (PDF, DOCX, XLSX, HTML, Deluge).
- Limpiar contenido scrapeado con GPT-4o-mini cuando la fuente es una URL.
- Dividir el texto en chunks, generar embeddings vía OpenAI e insertar en `rag.documents`.
- Asignar el `source` correcto para que `vitabot_endpoint_function` pueda reconstruir el contexto adecuado.

## Endpoints expuestos

- `POST /upload/document`: Carga un archivo PDF, DOCX o XLSX.
- `POST /upload/function`: Carga una función Deluge con nombre y contenido.
- `POST /upload/URL`: Descarga una página web, la limpia y la inserta.


## Formato de respuestas

- `Success`: Indica éxito o fallo.
- `Inserted chunks`: Número de chunks insertados.
- `Source`: Identificador de la fuente insertada.
- `Error`: Detalle en caso de fallo.


## Cómo encaja en la arquitectura del proyecto

`fn_ingest_knowledge` actúa como la puerta de entrada dinámica a la base de conocimiento. No genera respuestas de IA ni gestiona sesiones; su rol es mantener la base RAG actualizada y bien estructurada.

En resumen:

- `vitabot_endpoint_function` consulta y usa el conocimiento para generar respuestas.
- `fn_ingest_knowledge` es quien alimenta y actualiza ese conocimiento.

## Beneficios

- Ingesta de conocimiento sin depender de scripts locales ni acceso al repositorio.
- Soporte para múltiples formatos desde una sola función.
- Módulo uploader autocontenido: desplegable sin dependencias externas.
- Separación clara entre la capa de conocimiento y la capa de conversación.