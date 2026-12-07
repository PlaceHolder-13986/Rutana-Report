<div style="page-break-before: always;"></div>

# Conclusiones

## Conclusiones y recomendaciones

### Conclusiones

1. Rutana reunió en una aplicación móvil la gestión de vehículos y equipos, la planificación de rutas y la consulta de viajes asignados. El flujo documentado conecta la publicación de la ruta por parte del administrador con su consulta por parte del conductor.
2. La integración de Flutter con la API REST del backend permitió incorporar el inicio de sesión, la edición del perfil y la gestión de miembros. La aplicación presenta opciones según el rol del usuario, de acuerdo con las responsabilidades de administradores y conductores.
3. El conductor puede registrar incidencias asociadas a un viaje. En la versión documentada, los registros se almacenan de forma segura en el dispositivo y se separan por organización. Su consulta desde otros dispositivos requiere sincronizarlos con el backend.
4. Las evidencias de ejecución y las pruebas documentadas respaldan los flujos implementados. La reducción de los tiempos de entrega, la disminución de errores y la mejora de la puntualidad siguen siendo hipótesis que deben medirse en una operación de reparto.

### Recomendaciones

1. Realizar un piloto con administradores y conductores. Registrar una línea base con el proceso actual y comparar el tiempo de planificación, el porcentaje de entregas puntuales y los errores de entrega durante el uso de Rutana.
2. Incorporar el registro de incidencias a la API REST para que administradores y conductores puedan consultar su estado según sus permisos. Conservar los reportes pendientes cuando se pierda la conexión y sincronizarlos al recuperarla, evitando duplicados en los reintentos.
3. Ampliar las pruebas de integración para cubrir el flujo desde la publicación de una ruta hasta su consulta por el conductor. Incluir casos de sesión expirada, pérdida de conexión e intentos de acceso a datos de otra organización.

