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
| **Darío Bosque** | - **Proyecto Integrador:** Gestión del repositorio en GitHub mediante la actualización de la rama individual y creación del Pull Request hacia la rama `develop`, permitiendo desbloquear el trabajo dependiente del resto del equipo. Participación en la grabación del Video Demo grupal exhibiendo el flujo de autenticación funcional conectado a la base de datos. Asimismo, gestión de la trazabilidad en el tablero Kanban vinculando al Milestone del Sprint la estructuración de *Issues* por requerimiento de pruebas automatizadas (`AUT-UNIT`, `AUT-NET`, `AUT-UI` y `ACC-01`), e integración directa en la rama de desarrollo del documento técnico `Testing.md` con las instrucciones formales de ejecución.<br>- **Aplicación móvil:** Configuración de la base de conexión HTTP integrando la librería Retrofit (`RetrofitClient` y `FlorAppApi`) para estandarizar el consumo de la API. Refactorización del modelo de datos y conexión de la pantalla `LoginActivity` al endpoint `/api/token/` de Django. Implementación de almacenamiento seguro cifrando localmente el token JWT recibido mediante `EncryptedSharedPreferences` (`AES256`). Adicionalmente, corrección crítica del flujo de navegación (Back Stack) entre las pantallas `IngresoActivity`, `LoginActivity` y la Galería mediante la implementación de métodos de destrucción de actividades (`finish()`) y aplicación de *Intent Flags* (`FLAG_ACTIVITY_CLEAR_TOP`, `CLEAR_TASK`, `NEW_TASK`) para garantizar la usabilidad del botón "Atrás" del sistema.<br>-**Ciberseguridad & Backend:** Redacción del informe y mitigación de la vulnerabilidad referida al «Modo de desarrollo activo» (OWASP A05:2021) en la Wiki del proyecto, junto con la modificación del archivo `settings.py` en Django para desarrollo de mejoras de seguridad en el backend, restricción de dominios CORS y configuración de Logs de auditoría para intentos de inicio de sesión fallidos. Implementación de un `network_security_config` en Android para bloquear el tráfico en texto plano (HTTP) y forzar HTTPS.<br>- **Testing:** Ejecución y registro de pruebas funcionales manuales, de interfaz (UI Testing) y usabilidad para las pantallas de Bienvenida (Splash) e Ingreso, incluyendo la carga de evidencias con `@TAGS` en la planilla compartida. Diseño y validación de casos de prueba de Ciberseguridad, comprobando el rechazo de credenciales inválidas y verificando en el sistema de archivos la correcta ilegibilidad del token encriptado. Complementariamente, actualización de la matriz de trazabilidad estandarizando la nomenclatura de los casos de prueba, definiendo la Capa (Frontend/Integración) y el Ambiente (Desarrollo), y ejecutando ciclos de *retesting* sobre el caso `TC-NAV-01` para validar la solución en el código y adjuntar las evidencias audiovisuales de respaldo. |
| **Ignacio Bentivoglio** | - **Gestión de Repositorio:** Configuración del flujo de trabajo con GitFlow y reglas de protección en GitHub para las ramas `main` y `develop` del repositorio `FlorApp Movil` (exigencia de PR y aprobaciones). Creación del Milestone "Sprint 2" e issues en Kanban.<br>- **Aplicación móvil:** Conexión de `GaleriaActivity` al endpoint `/api/flora/especies/` (método GET) y renderizado dinámico de datos mediante `RecyclerView`.<br>- **Ciberseguridad & Backend:** Revisión y ajuste en serializers de Django para restringir la modificación no autorizada de campos sensibles del sistema (`rol`, `is_staff`, `is_superuser`).<br>- **Proyecto Integrador / Documentación:** Redacción y registro formal de las ceremonias Scrum (Planning, Dailys, Review, Retrospective) en la Wiki y mantenimiento del documento IEEE 830. |
| **Carlos Balbastro** | - **Backend & Ciberseguridad:** Instalación y configuración de `djangorestframework-simplejwt` en Django, actualizando `settings.py` e implementando los endpoints de generación de token (`feature/jwt-auth`). Definición de políticas de autorización según perfiles y permisos de usuarios. Redacción del *Sistema de Gestión de Riesgos de la Aplicación Móvil* en la Wiki y grabación del video explicativo sobre la fundamentación del JWT.<br>- **Testing:** Ejecución de pruebas funcionales y de seguridad sobre la pantalla de Registro. |
| **María Florencia Lorenzati** | ## **Proyecto integrador**

- Se documentan en la bitácora la primera y la segunda reunión del Sprint 2, verificando las devoluciones del Sprint 1 y registrando las dudas relacionadas con ellas.
- Se documentan en la bitácora la primera y la segunda fase de trabajo correspondientes al Sprint 2.
- Se actualiza el documento IEEE 830:
  - Se agregan nuevos criterios de aceptación (CA) para contacto, perfil, navegación e ingreso.
  - Se crea la historia de usuario **US-RNF-01**, correspondiente a la interfaz visual, con criterios de aceptación de accesibilidad.
  - Se crea el requisito no funcional **RNF-05**, relacionado con la seguridad.
  - Se crea la historia de usuario **US-SEC-01**, con sus criterios de aceptación.
  - Se crea la historia de usuario **US-SEC-02**, con sus criterios de aceptación y tareas (TK).
  - Se modifica **US-RFñ07**, correspondiente a navegación, incorporando criterios de aceptación y nuevas tareas (TK).
- Se agrega una biblioteca multimedia para la carga de fichas en la wiki.

## **Apps móviles**

- Se modifica el endpoint que se encontraba desactualizado en el repositorio del módulo web.
- Se conecta la `Activity` de contacto con el backend mediante el envío de datos por el método `POST` a `api/interacciones/`. Se valida el código de respuesta `201 Created` para mostrar una confirmación de éxito y limpiar el formulario.
- Se implementan las fuentes y la paleta de colores; se crean botones, campos de entrada (*inputs*) y títulos; y se agregan iconos vectoriales y estilos globales.
- Se actualizan el diseño y los estilos de las vistas de contacto e ingreso, incorporando contenido multimedia en la pantalla de ingreso.
- Se implementa un modal informativo al ingresar como invitado desde la pantalla de ingreso, junto con la lógica de navegación correspondiente.
- Se corrige el error `Bad Request` en el endpoint de login mediante el uso de la etiqueta `email`, propia del modelo personalizado JWT, y la validación del correo electrónico.
- Se crea e integra una barra de navegación (`Navbar`) con lógica de navegación dinámica según el rol del usuario que inicia sesión (Invitado, Docente o Admin). Se incorpora en todas las pantallas y se estructuran los layouts de contacto, perfil y galería.
- Se reemplaza el modal de términos y condiciones de la `Activity` de registro por uno personalizado.
- Se implementa el ABM completo de usuarios en el panel de administración, permitiendo listar, modificar y eliminar usuarios.
- Se diseñan tarjetas personalizadas con indicadores visuales según el rol del usuario.
- Se estandarizan el diseño de la barra de navegación y los modales. Se corrige la altura fija y la alineación en `navbar.xml` para evitar colapsos, se actualiza el enrutamiento de la sección «Gestión» según el rol activo y se crean recursos unificados para los estilos globales.

## **Ciberseguridad**

- Se modifica la implementación de autenticación para incorporar JWT completo mediante un modelo personalizado y una gestión estricta de permisos de seguridad (`AllowAny` / `IsAuthenticated`).
- Se implementan *route guards* en Angular y un control diferenciado en el backend para proteger el acceso de lectura a los datos de flora, distinguiendo entre acceso público y protegido.
- Se protegen las rutas privadas y se solucionan los errores **BUG-SEC-01** y **BUG-SEC-02**, relacionados con IDOR.
- Se protege el acceso a las rutas docentes mediante `auth.guard` y se ajusta el manejo de errores `401` y `403` en el formulario de plantas, incluyendo la limpieza de campos y la redirección.
- Se modifica en la wiki la sección «Sistema de Gestión de Riesgos y Seguridad».
- Se redacta el informe de ciberseguridad «Blindaje de endpoints, autenticación JWT y control de acceso (IDOR)».**Testing**
- Se crea el campo «Criterio de aceptación» en la planilla Excel de testing.
- Se crea el *milestone* «Sprint 2» en GitHub para agrupar los *issues* relacionados con testing.
- Se crean los casos de prueba (*test cases*) correspondientes a la `Activity` de contacto, incorporando los criterios de aceptación y la historia de usuario.
- Se crean los casos de prueba de seguridad **TC-SEC-02**, **TC-SEC-PUB-01** y **TC-SEC-PUB-02**.
- Se crea el caso de prueba de accesibilidad **TC-ACC-01**, incorporando los criterios de aceptación (CA), la historia de usuario (US) y las tareas (TK), y documentándolo en el IEEE 830.
- Se ejecutan y documentan todos los casos de prueba de galería (**TC-GAL-01**, **TC-GAL-02**, **TC-GAL-03**, **TC-GAL-04** y **TC-GAL-05**), adjuntando evidencias en la planilla Excel de testing. Se documenta el bug **[BUG-TC-GAL-05]**, correspondiente al caso de prueba **TC-GAL-05**, y se crea una tarjeta *Issue* en el Kanban con su evidencia.
- Se ejecutan y documentan los casos de prueba de seguridad **TC-SEC-ROL-01** y **TC-SEC-ROL-02**, adjuntando evidencias en la planilla Excel de testing.
- Se ejecuta y documenta el caso de prueba de accesibilidad **TC-ACC-02** en la planilla Excel de testing. Se documenta el bug **[BUG-TC-ACC-02]** y se crea una tarjeta *Issue* en el Kanban con su evidencia.
- Se crea y reporta el caso de prueba automatizado **AUT-UNIT-03**, utilizando JUnit 4 para implementar cuatro pruebas unitarias en las que `ContactoValidador` verifica que la cadena ingresada en el campo Nombre cumpla con el formato, los límites de longitud y la presencia de caracteres permitidos antes de enviar la consulta.
- Se crea una pestaña de accesibilidad en la wiki que incluye un informe de accesibilidad y usabilidad, con referencias a los casos de prueba de accesibilidad de la planilla Excel y a los *pull requests* realizados. También se reportan los *issues* correspondientes a los errores de accesibilidad encontrados y se incorpora un apartado sobre la implementación práctica de accesibilidad en Android (Java y XML).
- En la pestaña de testing de la wiki, se agrega el enlace al reporte de accesibilidad dentro del cuadro de tareas. |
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