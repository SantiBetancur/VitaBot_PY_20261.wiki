# Functions App - fn_sessions_management

## Que es

`fn_sessions_management` es la app de funciones encargada de la capa de persistencia conversacional. Su responsabilidad es administrar datos de identidad y conversacion en la base de datos, de forma consistente y reutilizable para el resto del sistema.

## Objetivo

Centralizar las operaciones CRUD de:

- Usuarios (`app.users`)
- Sesiones (`app.sessions`)
- Mensajes (`app.messages`)

De esta manera, la app principal (`vitabot_endpoint_function`) no mezcla logica de IA con detalles de acceso a datos.

## Responsabilidades clave

- Resolver usuario por `external_id` y crearlo si no existe.
- Crear y validar sesiones por usuario.
- Guardar pares de mensajes (usuario/asistente).
- Consultar historial por sesion o por usuario.
- Actualizar `last_activity` de la sesion.
- Eliminar sesiones cuando sea necesario.

## Contrato de respuestas

Esta app utiliza un formato de respuesta uniforme para todas sus operaciones:

- `success`: indica exito o fallo.
- `code`: codigo semantico tipo HTTP (200, 201, 400, 404, 500).
- `data` o `message`: resultado exitoso.
- `error`: detalle en caso de fallo.

Ese contrato simplifica la integracion con `vitabot_endpoint_function`.

## Como encaja en la arquitectura

`fn_sessions_management` actua como "backend de estado conversacional". No decide respuestas de IA ni realiza RAG; su rol es mantener integridad y trazabilidad de la conversacion.

En resumen:

- `vitabot_endpoint_function` decide y genera la respuesta.
- `fn_sessions_management` guarda y recupera el estado de usuario/sesion/mensajes.

## Beneficios

- Separacion clara de responsabilidades.
- Menor acoplamiento entre IA y persistencia.
- Mantenimiento mas simple y pruebas mas directas sobre la capa de datos.
- Facilita evolucion del modelo conversacional sin romper almacenamiento.