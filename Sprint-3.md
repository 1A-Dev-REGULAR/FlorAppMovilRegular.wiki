<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Sprint 3 - Planificación del Sprint</h1>
<p><strong>Proyecto:</strong> FlorApp Móvil 2026<br>
<strong>Equipo:</strong> 1A Developers<br>
<strong>Ceremonia:</strong> Sprint Planning<br>
<strong>Sprint:</strong> 3<br>
<strong>Período:</strong> 2/12/2026 al 13/12/2026 (presentación final)<br>
<strong>Integrantes:</strong> Carlos Balbastro, Rubén Darío Bosque, Kiara Fernández y Eric Heredia</p>
<hr>
<h2>Objetivo</h2>
<ul>
<li>Cerrar el proyecto FlorApp Móvil para la entrega final, priorizando el <strong>endurecimiento de la seguridad</strong> del backend y de la app según OWASP Top 10 y OWASP Mobile Top 10, el <strong>despliegue del backend</strong> en un servidor público con HTTPS, las <strong>mejoras funcionales</strong> de la galería y de la carga de imágenes, la corrección de los bugs detectados en el Sprint 2, el <strong>testing cruzado</strong> con evidencias y la integración final en <code>main</code> con la <strong>Release</strong> y el archivo <code>.apk</code>.</li>
</ul>
<hr>
<h2>Temas tratados</h2>
<ul>
<li>Se definió el alcance del sprint en <strong>37 tareas</strong>: Carlos Balbastro (9), Rubén Darío Bosque (8), Kiara Fernández (8) y Eric Heredia (12), con <strong>71 casos de prueba</strong> para verificarlas.</li>
<li>Se armó una <strong>planilla única de trabajo</strong> con un Backlog de tareas (ID, responsable, prioridad, fecha límite, dependencias, tipo y clasificación OWASP), una pestaña por integrante y una pestaña de <strong>Pruebas</strong> con los casos de prueba (CP) de cada tarea. Una tarea se considera <em>Verificada</em> solo cuando todas sus pruebas pasan.</li>
<li>Se clasificaron las tareas por área: <strong>Backend (B)</strong>, <strong>App (A)</strong>, <strong>Testing (T)</strong> y <strong>Gestión (G)</strong>, y por tipo: seguridad, bug funcional, accesibilidad o mejora.</li>
<li>Se acordó desplegar el backend en <strong>PythonAnywhere</strong> (<code>https://ericheredia.pythonanywhere.com</code>). Como la cuenta gratuita no ofrece MySQL, el servidor usa <strong>SQLite</strong>, y MySQL se mantiene para el desarrollo local, mediante la variable <code>DB_ENGINE</code>.</li>
<li>Se definieron las dependencias entre tareas para evitar bloqueos. Por ejemplo, la subida de fotos desde la galería (A13) depende del endpoint de imágenes del backend (B12).</li>
<li>Se revisaron los hallazgos de seguridad pendientes: contraseñas sin hashear al crear usuarios, endpoints de administración accesibles a otros roles, dueño de la ficha tomado del JSON, falta de límite de intentos de login y tokens en el Logcat.</li>
</ul>
<hr>
<h2>Tareas y Responsables</h2>

Integrantes | Tarea
-- | --
Carlos Balbastro | - Backend & Ciberseguridad: Hasheo de la contraseña al crear usuarios (B1). Restricción de los endpoints de administración al rol Administrador (B2). Dueño de la ficha tomado del token y no del JSON (B3). Límite de 5 intentos de login por minuto con respuesta 429 (B7). Refresh tokens y clave JWT propia, separada de la SECRET_KEY (B8).- Aplicación móvil: Mensaje claro cuando el rol no tiene permiso (403) (A6). Contraste de la tarjeta de ficha (A11). Opción de ver u ocultar la contraseña en el Login (A12).- Gestión: Plan de seguridad y Wiki de Ciberseguridad (G2).- Testing: Ejecución de las pruebas cruzadas asignadas en la planilla.
Rubén Darío Bosque | - Backend & Ciberseguridad: Corrección del endpoint de imágenes (B4). Logs de seguridad con fecha, IP y codificación UTF-8 (B5). Registro de los accesos denegados a fichas en security.log (B6). Eliminación de código muerto y endpoints débiles (B9). Endpoint para subir imágenes con validación de tamaño (5 MB) y formato (JPG, PNG, WEBP) con Pillow (B12).- Aplicación móvil: Preselección del rol al editar un usuario (A8).- Testing & Automatización: Tests automáticos del backend de roles, permisos y seguridad (B10). Colección de Postman con pruebas negativas (401, 403 y 429) y ejecución con Newman (T2). Ejecución de las pruebas cruzadas asignadas en la planilla.
Kiara Fernández | - Aplicación móvil: Contacto con validador, repositorio y validación de email (A3). Accesibilidad de imágenes y barra de navegación (A5). Validaciones del formulario de edición de perfil (A9). Manejo del 429 en el Login con aviso de demasiados intentos. Área táctil mínima de los Spinner (minHeight).- Backend: Serializer de login basado en TokenObtainPairSerializer y lista negra de tokens (token_blacklist).- Testing & Automatización: Tests de valores límite en la app (T1). Usuario de prueba y test de Espresso funcionando (T3). Registro de los bugs como Issues, retest y regresión (T4). Plan de pruebas, casos de prueba, matriz de trazabilidad e informe de accesibilidad (T5).- Gestión: Kanban, Issues, Milestones y links accesibles (G4).
Eric Heredia | - Gestión: Limpieza de archivos innecesarios del repositorio de la app (G1). Actualización de los README de los dos repositorios (G3). Integración final de develop en main, Release con el .apk y prueba final (G5).- Backend & Despliegue: Despliegue del backend en PythonAnywhere (B11): virtualenv, .env con permisos restringidos, DEBUG=False, HTTPS forzado, archivos estáticos (collectstatic) y archivos subidos (/media/). Configuración de la base según el entorno (DB_ENGINE: MySQL local / SQLite en el servidor). Bitácora del despliegue y registro de cada actualización del servidor (versión, pasos y prueba). Clave JWT generada en el servidor sin exponerla. Cambio de las contraseñas de los usuarios de ejemplo en el servidor.- Ciberseguridad (correcciones detectadas en las pruebas): El servidor no arranca si falta JWT_SECRET (antes usaba la SECRET_KEY como respaldo). Límite de intentos de login sin bypass por X-Forwarded-For (NUM_PROXIES). Restauración del registro de logins fallidos en security.log. Tests del backend compatibles con el límite de intentos (cache.clear()).- Aplicación móvil: Logging de red solo en modo debug y sin el token (A1). Edición de fichas sin perder sus imágenes (A2). Manejo del token vencido (401) en Gestión, con cierre de sesión y aviso (A4). Preselección de la categoría al editar una ficha y conservación del filtro de la galería (A7). Contraste de los Spinner en modo oscuro (A10). Subida de fotos desde la galería del dispositivo con Photo Picker, compresión (1280 px y menos de 500 KB) y subida al guardar, sin dejar fotos huérfanas (A13). Giro de la tarjeta de la galería (A14) y carrusel circular de fotos con indicador de posición (A15). Identificador propio de la app (applicationId) y logo como ícono.- Testing: Ejecución de pruebas cruzadas de backend y app con Postman, consola del servidor y Logcat, con evidencias en la planilla (CP-02, CP-05, CP-07, CP-09, CP-16, CP-20, CP-28, CP-30, CP-35, CP-48, CP-51, CP-55, CP-57, entre otras). Prueba de humo del servidor después de cada actualización.


<hr>
<h2>Acuerdos</h2>
<ul>
<li>Mantener <strong>GitFlow</strong> con ramas <code>feature/</code>: todo cambio llega a <code>develop</code> por <strong>Pull Request</strong> con aprobación de otro integrante, y a <code>main</code> solo en la integración final.</li>
<li>Escribir los commits con <strong>Conventional Commits</strong> (<code>feat</code>, <code>fix</code>, <code>test</code>, <code>chore</code>, <code>docs</code>), vinculados a su Issue cuando corresponda.</li>
<li>Cumplir el <strong>testing cruzado</strong>: cada prueba la ejecuta un integrante distinto del que desarrolló la tarea, y se registra en la planilla con resultado, fecha y evidencia.</li>
<li>Repetir la prueba (<strong>retest</strong>) después de cada corrección y registrar el nuevo resultado.</li>
<li><strong>No publicar credenciales ni secretos</strong> en el repositorio, la Wiki, la planilla ni las capturas: los secretos van en el <code>.env</code>, y en Postman como variables secretas.</li>
<li>Actualizar el servidor publicado después de cada merge del backend, y registrar la actualización.</li>
</ul>
<hr>
<h2>Problemas y Riesgos</h2>
<ul>
<li><strong>Dependencias entre tareas:</strong> las tareas de imágenes de la app dependían del endpoint del backend. Se acordó una fecha de corte para decidir si se incluían.</li>
<li><strong>Conflictos al integrar:</strong> un merge en <code>develop</code> dejó un error de sangría en <code>settings.py</code> que impedía arrancar el backend. Se detectó antes de actualizar el servidor y se corrigió.</li>
<li><strong>Cambios que interactúan entre sí:</strong> el límite de intentos de login hizo fallar los tests automáticos del backend, y un cambio en el serializer de login quitó el registro de logins fallidos. Las dos situaciones se detectaron en las pruebas y se corrigieron.</li>
<li><strong>Limitaciones del servidor gratuito:</strong> sin MySQL (se usa SQLite) y con un balanceador que oculta la IP del cliente en <code>REMOTE_ADDR</code>.</li>
</ul>
<hr>
<h2>Próximos Pasos</h2>
<ul>
<li>Completar los retests y las pruebas pendientes de la planilla.</li>
<li>Realizar el merge final de <code>develop</code> hacia <code>main</code> en los dos repositorios.</li>
<li>Generar la <strong>Release</strong> oficial en GitHub con el archivo instalable <code>.apk</code>.</li>
<li>Ejecutar la prueba final del sistema completo sobre el servidor publicado.</li>
<li>Entregar el link de los repositorios y preparar la defensa individual del 18/12.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>