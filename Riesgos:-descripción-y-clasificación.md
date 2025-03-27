# Descripción de riesgos identificados:
1. **Exposición de la clave de la API de OpenAI**: Las claves de API permiten acceder a servicios de OpenAI, pero si se filtran en un repositorio público (por ejemplo, en GitHub), cualquier persona puede usarlas. Esto puede generar costos no autorizados y comprometer la seguridad del sistema.
2. **Costos elevados por llamadas excesivas a OpenAI**: Cada llamada a la API de OpenAI tiene un costo basado en el número de tokens usados. Un uso excesivo o mal optimizado puede generar gastos inesperados.
3. **Caída de la API de OpenAI**: Si OpenAI experimenta interrupciones en su servicio, la funcionalidad principal de la página, que es dependiente de esta API dejará de funcionar, afectando la experiencia del usuario.
4. **Inyección SQL en PostgreSQL**: Las inyecciones SQL ocurren cuando los datos del usuario se procesan sin sanitización adecuada, permitiendo modificar consultas y acceder a información confidencial.
5. **Escalabilidad deficiente de PostgreSQL**: Si la base de datos crece sin optimización, las consultas pueden volverse lentas, afectando el rendimiento del sistema.
6. **Servidor Django no escalando con alta carga**: Si muchas solicitudes llegan simultáneamente, el servidor puede saturarse si no está bien configurado.
7. **Respuestas incorrectas o sesgadas de OpenAI**: La IA puede generar contenido inexacto o con sesgos, lo que afecta la credibilidad de la organización.
8. **Ataques de fuerza bruta en autenticación**: Si la autenticación no está protegida adecuadamente, un atacante podría probar múltiples combinaciones de usuario y contraseña hasta acceder a una cuenta.


# Tabla de clasificación:
| #  | Riesgo | Objetivo Afectado | Impacto | Probabilidad | Exposición | Medidas de Mitigación | Estado |
|----|--------|------------------|---------|--------------|------------|-----------------------|--------|
| 1  | **Exposición de la clave de la API de OpenAI** | Seguridad, Costos | Alto | Alta |  Alta | No almacenar claves en repositorios, usar variables de entorno, restringir uso de API por IP | Activo y mitigado |
| 2  | **Caída de la API de OpenAI** | Disponibilidad, UX | Alto | Alta |  Alta | Implementar caché, fallback con otro modelo, manejar errores con mensajes adecuados | Activo y no mitigado |
| 3  | **Inyección SQL en PostgreSQL** | Seguridad, Integridad de datos | Alto | Media |  Media | Usar ORM de Django, evitar concatenación de strings en consultas SQL, usar validaciones de entrada | Activo y mitigado |
| 4  | **Costos elevados por llamadas excesivas a OpenAI** | Costos, Escalabilidad | Medio | Alta |  Media | Implementar caché, limitar uso de tokens, revisar logs de consumo | Activo y no mitigado |
| 5  | **Escalabilidad deficiente de PostgreSQL** | Rendimiento, UX | Medio | Media |  Media | Indexar columnas clave, optimizar consultas, usar `EXPLAIN ANALYZE` para depuración | No activo |
| 6  | **Servidor Django no escalando con alta carga** | Disponibilidad, UX | Alto | Baja |  Media | Usar Gunicorn/Uvicorn con múltiples workers, implementar balanceo de carga con Nginx | Activo y no mitigado |
| 7  | **Respuestas incorrectas o sesgadas de OpenAI** | Credibilidad, UX | Medio | Media |  Media | Filtrar y validar respuestas antes de mostrarlas, ajustar prompts y temperaturas de la IA | Activo y mitigado |
| 8  | **Ataques de fuerza bruta en autenticación** | Seguridad | Alto | Baja |  Media | Implementar protección con Django `django-axes`, habilitar 2FA, usar `throttling` en autenticación | No activo |





