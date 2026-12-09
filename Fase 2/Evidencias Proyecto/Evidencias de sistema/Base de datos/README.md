# Evidencias de sistema — Base de datos

PostgreSQL 16 con la extensión pgvector, ejecutándose en Docker (`chatbot-soporte-db`).
Las capturas muestran consultas reales a la base `chatbot_soporte`.

| N° | Evidencia |
|----|-----------|
| 01 | Contenedor en ejecución, versión de PostgreSQL y extensión `vector` |
| 02 | Listado de las 20 tablas del esquema |
| 03 | Cantidad de registros por tabla |
| 04 | Migraciones versionadas con Alembic (0001 a 0014) |
| 05–12 | Estructura de las tablas principales (empresas, usuarios, tickets, conversaciones, mensajes, documentos, fragmentos con embeddings, uso de IA) |
| 13 | Relaciones entre tablas (claves foráneas) |
| 14 | Índices, incluido el índice vectorial HNSW y el índice de texto completo (GIN) |
| 15–18 | Datos: empresas, usuarios por rol (sin contraseñas), tickets y documentos |
| 19 | Diagrama entidad-relación |
