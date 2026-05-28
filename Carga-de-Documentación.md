# UploadDocumentation App — Ingesta offline de documentación

## Qué es

`UploadDocumentation` es una aplicación de ingesta offline que transforma documentación en PDF en registros listos para búsqueda semántica. Es una herramienta de preparación de conocimiento, no un endpoint online.

## Objetivo

Construir y mantener la base RAG (`rag.documents`) que usa Vita Bot para responder con contexto documental confiable.

## Responsabilidades principales

- Recorrer carpetas de documentación PDF.
- Extraer texto de cada archivo con fallback robusto.
- Dividir el contenido en chunks semánticos.
- Generar embeddings para cada chunk con OpenAI.
- Insertar chunks + embeddings en PostgreSQL/Supabase.
- Generar reportes de chunks para revisión de calidad.

## Flujo operativo (alto nivel)

1. Carga configuración desde el `.env` raíz.
2. Descubre PDFs en la ruta configurada.
3. Extrae texto por archivo:
   - estrategia base (`pypdf`)
   - fallback (`PyMuPDF`)
   - fallback OCR (`pytesseract`) cuando es escaneado
4. Segmenta texto en chunks.
5. Solicita embeddings (`text-embedding-3-small`).
6. Inserta filas en `rag.documents` con metadata (`source`, `chunk_index`, etc.).
7. Emite resumen de ejecución y opcionalmente reporte Markdown.

## Entradas y salidas

Entradas:

- Carpeta local con PDFs.
- Variables de entorno (`DATABASE_URL`, `OPENAI_API_KEY`, parámetros OCR/chunking).

Salidas:

- Filas en `rag.documents` (1 fila por chunk).
- Logs de ejecución.
- Reporte de chunks en Markdown (si se usa `--chunks-report`).

## Componentes clave

- `run_upload.py`: CLI principal.
- `uploader/pipeline.py`: orquestación end-to-end.
- `uploader/extract_pdf.py`: extracción de texto con fallback OCR.
- `uploader/chunking.py`: segmentación en chunks.
- `uploader/embedding_openai.py`: generación de embeddings.
- `uploader/db.py`: inserción y operaciones DB.
- `uploader/reporting.py`: exportación de reporte de chunks.
- `test.py`: diagnóstico de conexión a DB.
- `uploader/config.py`: Lee todas las variables del entorno, valida rangos y resuelve rutas absolutas. 
- `uploader/tokenizer.py`: TokenCounter - usa tiktoken (cl100k_base) si está disponible, fallback a regex. 
- `uploader/models.py`: Dataclasses inmutables.
- `uploader/utils.py`: Normalización de rutas.


## Modos de ejecución

Modo validación (sin escritura en DB):

```bash
cd UploadDocumentation
python run_upload.py --dry-run --max-files 5 --chunks-report runs/chunks-report.md
```

Modo carga real (escritura en DB):

```bash
python run_upload.py
```

Ejecución controlada por lote pequeño:

```bash
python run_upload.py --max-files 1
```

## Configuración recomendada

Variables críticas:

- `DATABASE_URL`: conexión a Postgres/Supabase.
- `CLAUDE_API_KEY`:  El backend  llama a Claude y genera las respuestas del chatbot. 
- `OPENAI_API_KEY`: clave para embeddings.
- `UPLOAD_OCR_LANG`, `TESSERACT_CMD`, `UPLOAD_OCR_ZOOM`: ajustes OCR.
- Variables de chunking/tokens según configuración del proyecto.

Buenas prácticas:

- Mantener una única fuente de configuración en el `.env` raíz.
- Probar primero con `--dry-run` y `--max-files`.
- Revisar `--chunks-report` antes de correr la carga completa.

## Verificación de carga

Señales de éxito en logs:

- `Inserted source | source=<...> | chunks=<n>`
- `Upload finished | inserted_chunks=<m>`

Validación SQL sugerida:

```sql
select source, count(*)
from rag.documents
group by source
order by count(*) desc;
```

## Errores frecuentes y diagnóstico rápido

- `password authentication failed`:
  - revisar `DATABASE_URL` efectiva en la shell
  - verificar que no exista una variable exportada que sobrescriba `.env`
  - validar usuario/password del pooler o conexión directa

- PDFs sin texto:
  - confirmar instalación/configuración de OCR (`pytesseract`, idioma y binario)

- poca calidad de recuperación:
  - revisar estrategia de chunking y tamaño de chunk
  - inspeccionar reporte de chunks generado

## Rol dentro de Vita Bot

Esta app habilita el RAG de todo el sistema. Si `UploadDocumentation` no se ejecuta o se ejecuta mal, `vitabot_endpoint_function` tendrá poco o ningún contexto documental para responder preguntas técnicas con precisión.