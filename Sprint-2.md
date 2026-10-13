# Sprint 2 - Planificación del Sprint

**Proyecto:** FlorApp Móvil 2026  
**Equipo:** 1A Developers  
**Ceremonia:** Sprint Planning  
**Sprint:** 2  
**Fecha:** 22/9/2026  

---

##  Objetivo
- Organizar, estructurar y ejecutar las tareas correspondientes al Sprint 2 del proyecto FlorApp Móvil, priorizando la higiene de ramas mediante  en la plataforma **GitHub**, la implementación del backend con seguridad (JWT y permisos), la conexión de las pantallas nativas de la aplicación Android, el testing cruzado, la automatización de pruebas y la actualización del sistema de gestión de riesgos y documentación técnica.

---

##  Temas tratados
- Se realizó una revisión general de los entregables y la planificación de las fases para evitar bloqueos entre el desarrollo del backend (Django REST Framework) y el frontend móvil (Android Studio).
- Se estableció como metodología obligatoria el uso de ramas y la protección de `main` y `develop` en los repositorios de **GitHub**, exigiendo Pull Requests y aprobaciones previas para mantener la estabilidad del código.
- Se distribuyeron las tareas de integración por componentes (Login, Perfil, Galería, Contacto y Registro) junto con la ejecución del testing cruzado de pantallas y pruebas de seguridad.
- Se avanzó en la aplicación de las consignas de ciberseguridad sobre el backend (variables de entorno, restricciones de CORS, logs de seguridad y serializers protegidos).

---

##  Tareas y Responsables

| Integrantes | Tarea |
| :--- | :--- |
| **Kiara Fernández** | - **Aplicación móvil:** Conexión de `RegisterActivity` al backend para el alta de nuevos usuarios docentes.<br>- **Ciberseguridad & Backend:** Implementación del Botón de Arrepentimiento y la casilla de Términos y Condiciones (Ley de Protección de Datos / RGPD) en la vista de registro. Configuración inicial del archivo `settings.py` para aislar datos sensibles mediante variables de entorno (`SECRET_KEY`, `DEBUG`, etc.).<br>- **Testing:** Ejecución del plan de pruebas funcionales, de interfaz y de seguridad correspondiente al módulo de Perfil (`TC-GP-01`, `TC-GP-02`, `TC-GP-03`) y recolección de evidencias fotográficas y logs.<br>- **Proyecto Integrador:** Colaboración en la documentación general, registro de minutas y unificación de reportes para la Wiki. |
| **Darío Bosque** | - **Proyecto Integrador:** Gestión del repositorio en GitHub mediante la actualización de la rama individual y creación del Pull Request hacia la rama `develop`, permitiendo desbloquear el trabajo dependiente del resto del equipo. Participación en la grabación del Video Demo grupal exhibiendo el flujo de autenticación funcional conectado a la base de datos. Asimismo, gestión de la trazabilidad en el tablero Kanban vinculando al Milestone del Sprint la estructuración de *Issues* por requerimiento de pruebas automatizadas (`AUT-UNIT`, `AUT-NET`, `AUT-UI` y `ACC-01`), e integración directa en la rama de desarrollo del documento técnico `Testing.md` con las instrucciones formales de ejecución.<br>- **Aplicación móvil** Configuración de la base de conexión HTTP integrando la librería Retrofit (`RetrofitClient` y `FlorAppApi`) para estandarizar el consumo de la API. Refactorización del modelo de datos y conexión de la pantalla `LoginActivity` al endpoint `/api/token/` de Django. Implementación de almacenamiento seguro cifrando localmente el token JWT recibido mediante `EncryptedSharedPreferences` (`AES256`). Adicionalmente, corrección crítica del flujo de navegación (Back Stack) entre las pantallas `IngresoActivity`, `LoginActivity` y la Galería mediante la implementación de métodos de destrucción de actividades (`finish()`) y aplicación de *Intent Flags* (`FLAG_ACTIVITY_CLEAR_TOP`, `CLEAR_TASK`, `NEW_TASK`) para garantizar la usabilidad del botón "Atrás" del sistema..<br>- **Ciberseguridad & Backend:** Redacción del informe y mitigación de la vulnerabilidad referida al «Modo de desarrollo activo» (OWASP A05:2021) en la Wiki del proyecto, junto con la modificación del archivo `settings.py` en Django para condicionar la variable `DEBUG` a la lectura segura desde variables de entorno locales (`.env`), previniendo la exposición de trazas en entornos de producción. Implementación de un `network_security_config` en Android para bloquear el tráfico en texto plano (HTTP) y forzar HTTPS. Además, desarrollo de mejoras de seguridad en el backend (Django): bloqueo de escalado de privilegios en serializadores, restricción de dominios CORS y configuración de Logs de auditoría para intentos de inicio de sesión fallidos.<br>- **Testing:** - Ejecución y registro de pruebas funcionales manuales, de interfaz (UI Testing) y usabilidad para las pantallas de Bienvenida (Splash) e Ingreso, incluyendo la carga de evidencias con `@TAGS` en la planilla compartida. Diseño y validación de casos de prueba de Ciberseguridad, comprobando el rechazo de credenciales inválidas y verificando en el sistema de archivos la correcta ilegibilidad del token encriptado. Complementariamente, actualización de la matriz de trazabilidad estandarizando la nomenclatura de los casos de prueba, definiendo la Capa (Frontend/Integración) y el Ambiente (Desarrollo), y ejecutando ciclos de *retesting* sobre el caso `TC-NAV-01` para validar la solución en el código y adjuntar las evidencias audiovisuales de respaldo. |
| **Ignacio Bentivoglio** | - **Gestión de Repositorio:** Configuración del flujo de trabajo con GitFlow y reglas de protección en GitHub para las ramas `main` y `develop` del repositorio `FlorApp Movil` (exigencia de PR y aprobaciones). Creación del Milestone "Sprint 2" e issues en Kanban.<br>- **Aplicación móvil:** Conexión de `GaleriaActivity` al endpoint `/api/flora/especies/` (método GET) y renderizado dinámico de datos mediante `RecyclerView`.<br>- **Ciberseguridad & Backend:** Revisión y ajuste en serializers de Django para restringir la modificación no autorizada de campos sensibles del sistema (`rol`, `is_staff`, `is_superuser`).<br>- **Proyecto Integrador / Documentación:** Redacción y registro formal de las ceremonias Scrum (Planning, Dailys, Review, Retrospective) en la Wiki y mantenimiento del documento IEEE 830. |
| **Carlos Balbastro** | - **Backend & Ciberseguridad:** Instalación y configuración de `djangorestframework-simplejwt` en Django, actualizando `settings.py` e implementando los endpoints de generación de token (`feature/jwt-auth`). Definición de políticas de autorización según perfiles y permisos de usuarios. Redacción del *Sistema de Gestión de Riesgos de la Aplicación Móvil* en la Wiki y grabación del video explicativo sobre la fundamentación del JWT.<br>- **Testing:** Ejecución de pruebas funcionales y de seguridad sobre la pantalla de Registro. |
| **María Florencia Lorenzati** | - **Gestión & Repositorio:** Configuración de ramas y políticas de control en el repositorio de GitHub para `FlorApp Web`. Creación del Milestone "Sprint 2" y gestión general de incidencias en el Kanban.<br>- **Aplicación móvil:** Conexión de `ContactoActivity` al endpoint `/api/interacciones/` (método POST) y validación de respuestas HTTP de éxito (`201 Created`). Aplicación de estilos visuales generales a las pantallas de la aplicación.<br>- **Ciberseguridad & Backend:** Protección de endpoints privados en Django exigiendo autenticación obligatoria y revisión de controles de acceso.<br>- **Testing:** Ejecución de casos de prueba cruzados sobre la pantalla de Galería. |
| **Eric Heredia** | - **Aplicación móvil:** Conexión de `ProfileActivity` para la lectura (`GET`) y actualización (`PUT`) de datos del usuario mediante el consumo del Token JWT. Programación del botón "Cerrar Sesión" para el borrado seguro del token almacenado.<br>- **Testing & Automatización:** Desarrollo del script de prueba automatizada en Java (Appium) para el flujo de Login de la aplicación (`AUT-UNIT` / `AUT-ACC`). Redacción de la evaluación de Accesibilidad Móvil en la Wiki.<br>- **Testing General:** Ejecución de pruebas funcionales sobre la pantalla de Login y verificación general de endpoints protegidos. |

---

##  Acuerdos
- Respetar estrictamente el modelo de control de versiones con **GitFlow** y la nomenclatura de ramas `feature/` trabajando sobre **GitHub**, exigiendo Pull Requests con aprobación previa antes de realizar un `merge` a `develop` o `main`.
- Mantener la comunicación constante de avances y dependencias técnicas a través del grupo de trabajo.
- Cumplir rigurosamente con el esquema de testing cruzado (cada integrante testea el módulo desarrollado por un compañero).
- Consolidar todas las evidencias (capturas de pantalla con nombres normalizados y logs) en el repositorio y la Wiki del proyecto.

---

##  Problemas y Riesgos
- Posibles conflictos de integración (merging) al momento de fusionar las distintas ramas `feature/` de cada módulo hacia `develop`.
- Dependencias temporales en la primera etapa del sprint debido a la necesidad de tener configurado el backend con JWT y el cliente Retrofit antes de iniciar la conexión de las pantallas individuales.

---

##  Próximos Pasos
- Realizar el merge final de `develop` hacia la rama `main` tras la verificación de correcto funcionamiento.
- Generar el Release oficial en **GitHub** y exportar el archivo instalable `.apk`.
- Grabar el Video Demo grupal (máximo 3 minutos) mostrando la aplicación conectada y operativa con la base de datos.
- Actualizar los enlaces en el archivo `README.md` del repositorio.