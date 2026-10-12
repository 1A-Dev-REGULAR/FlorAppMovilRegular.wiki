# Sistema de Gestión de Riesgos de la Aplicación Móvil (FlorAppMovil)

Este documento define la estructura de gobierno de ciberseguridad, monitoreo, auditoría y asignación de responsabilidades para mantener la confidencialidad, integridad y disponibilidad del ecosistema FlorApp (Android + Django REST Framework).

---

## 1. Actualización de las Políticas de Seguridad
Las políticas definidas en el Sprint 1 se actualizan formalmente en función de las implementaciones técnicas reales efectuadas por el equipo. 

| ID Política | Política de Seguridad | Frecuencia de Revisión | Responsable(s) | Mecanismo de Control / Auditoría |
| :--- | :--- | :--- | :--- | :--- |
| **POL-SEC-01** | **Gestión de Credenciales:** Prohibido el *hardcodeo* de claves o `SECRET_KEY`. Manejo vía variables de entorno (`.env`). | En cada Pull Request | Eric Heredia / Kiara Fernandez | Revisión de código (*Code Review*) antes de mergear a `develop`. *(Casos asociados: `TC-SEC-04`)*|
| **POL-SEC-02** | **Autenticación Fuerte via JWT:** Expiración de Access Tokens y Refresh Tokens. Almacenamiento seguro en `SharedPreferences` privado. | Por Sprint | Carlos Balbastro / Darío Bosque | Auditoría de peticiones HTTP con tokens vencidos o manipulados. *(Casos asociados: `TC-LOG-01`, `TC-LOG-02`, `TC-SEC-04`, `TC-SEC-05`, `TC-SEC-06`, `TC-SEC-07`)*|
| **POL-SEC-03** | **Políticas Globas de Permisos y Endpoints:** Denegación por defecto (`IsAuthenticated` global en DRF), permitiendo canales públicos controlados (`AllowAny`) solo para login, registro y la galería general de flora. | Por Release | Ignacio Bentivoglio / Florencia Lorenzati | Validación de accesos públicos/privados. *(Casos asociados: `TC-SEC-PUB-01`, `TC-SEC-PUB-02`, `TC-SEC-ROL-01`, `TC-SEC-ROL-02`)* |
| **POL-SEC-04** | **Protección de Datos y Anti-IDOR:** Validación de propiedad sobre los recursos. Un usuario no puede modificar recursos de terceros. | Por Sprint | Florencia Lorenzati | Verificación de permisos por ID de objeto mediante pruebas con Postman. *(Casos asociados: `TC-SEC-01`, `TC-SEC-02`)* |
| **POL-SEC-05** | **Almacenamiento Seguro de Claves:** Hash nativo de Django (PBKDF2). Prohibido guardar contraseñas en texto plano. | Por Release | Dario Bosque | Verificación de hashes en tablas de MySQL y validación de métodos `check_password`. *(Casos asociados: `TC-LOG-02`)* |
| **POL-SEC-06** | **Registros de Auditoría:** Monitoreo de intentos de acceso denegado (401/403) y fallos de autenticación en los logs de la API. | Semanal o antes de cada entrega | Eric Heredia| Inspección de logs de la aplicación en consola o archivo sin exponer credenciales. *(Casos asociados: `TC-LOG-02`, `TC-SEC-05`)*|

---

## 2. Interrelación: Requerimientos de Usuario vs. Buenas Prácticas de Ciberseguridad

### A. Requerimientos Explícitos del Usuario (Visibles)
- **Ingreso y Registro de Usuario:** Formulario visible para acceder a la cuenta.
- **Cierre de Sesión:** Botón para salir de la aplicación.
- **Modo Invitado:** Opción para explorar el catálogo sin autenticarse inmediatamente.

### B. Políticas de Ciberseguridad Transparentes al Usuario (Buenas Prácticas Profesionales)
- **Limpieza de Tokens al Cerrar Sesión:** La app elimina las credenciales locales de `SharedPreferences` al presionar "Cerrar Sesión" para prevenir accesos no autorizados en el dispositivo local.
- **Hash No Reversible de Claves:** El sistema aplica `check_password` de Django de forma transparente para que las contraseñas permanezcan cifradas e ilegibles incluso en la base de datos MySQL.
- **Control Global de Permisos (Anti-IDOR):** El backend valida en cada petición HTTP que el usuario autenticado sea el dueño del recurso antes de devolver o modificar información.

---

## 3. Interrelación Ciberseguridad y Proyecto
Las medidas de seguridad implementadas protegen directamente los requerimientos funcionales del sistema bajo estándares profesionales:

* **Requerimiento (Gestión y Edición de Fichas de Plantas / REQNF-05):** Protegido mediante la política **POL-SEC-04 (Anti-IDOR)** y validado mediante los casos de prueba `TC-SEC-01` y `TC-SEC-02`. 
  * *Implementación real:* El backend valida mediante el método auxiliar `_obtener_especie_permitida` que el ID del usuario autenticado corresponda al dueño legítimo del recurso antes de entregar datos o permitir modificaciones, respondiendo con un `403 Forbidden` ante vulnerabilidades de manipulación de URLs. *(Para mayor detalle técnico, ver el informe completo de [Blindaje de Endpoints, Autenticación JWT y Control de Acceso IDOR](https://docs.google.com/document/d/1JX-QbNFHlXS3Ru_AYajgagr94iS68Xlg_lRLdXmDo08/edit?tab=t.0#heading=h.qg6z41l1mc0j)).*
* **Requerimiento (Configuración y Despliegue del Servidor):** Protegido mediante la política **POL-SEC-01 (Gestión de Secretos)** y validado con el caso de prueba `TC-SEC-04`. 
  * *Implementación real:* Lectura de configuraciones críticas mediante `os.getenv()` en `settings.py` para evitar la exposición de credenciales en el código fuente del repositorio.

---

## 4. Interrelación Ciberseguridad y Programación
### Fundamentación técnica de autenticación, autorización y control de acceso (JWT & Anti-IDOR)

1. **Protocolo y Librería:** Se implementó `djangorestframework-simplejwt` sobre Django REST Framework mediante un serializador personalizado (`CustomTokenObtainPairSerializer`) para procesar credenciales por correo electrónico (`email`) y contraseña contra el modelo de usuario propio, acompañado de una clase de autenticación adaptada (`CustomJWTAuthentication`) para decodificar con seguridad el `user_id`.
2. **Ciclo de Vida del Token:**
   * El cliente (Android) envía credenciales (`email` y `password`) al endpoint `/api/token/`.
   * El backend valida la clave mediante hashes `PBKDF2` y responde el par de tokens: *Access Token* (corta duración con cabecera `Authorization: Bearer <token>`) y *Refresh Token*.
3. **Persistencia en el Cliente Mobile:** El *Access Token* se almacena en `SharedPreferences` en modo privado (`MODE_PRIVATE`), restringiendo el acceso únicamente al paquete de la app (`com.ispc.florappmovil`).
4. **Mitigación de Vulnerabilidades IDOR:** Se incorporó el método auxiliar `_obtener_especie_permitida` en el backend para validar de forma estricta la autoría de las fichas de flora, complementado con la protección de rutas perimetrales en Angular mediante Route Guards (`auth.guard.ts`) y parámetros de control (`es_edicion=true`).

*(Nota complementaria: Para la validación estricta y blindaje contra la escalada de privilegios en los serializers de usuarios, consultar el informe específico de [Prevención de Escalada de Privilegios y Blindaje de Serializers de Usuarios](https://docs.google.com/document/d/1JX-QbNFHlXS3Ru_AYajgagr94iS68Xlg_lRLdXmDo08/edit?tab=t.4pf8k8gk1m4r)).*

---

## 5. Autorización según Perfiles y Permisos
* Se implementó un control de acceso estricto basado en roles (Administrador vs. Docente).
* Se comprobó mediante pruebas cruzadas que un usuario con rol docente no puede consultar fichas privadas ajenas ni ejecutar funciones administrativas. Los intentos de acceso no autorizado se bloquean de inmediato en la API con el código `403 Forbidden`, previniendo la reasignación indebida de propiedad.

---

## 6. Integración Segura con la Aplicación Móvil
* La aplicación móvil nativa en Android se comunica con el backend enviando de forma dinámica el token de acceso en las cabeceras de cada petición HTTP protegida (`Authorization: Bearer <token>` mediante Retrofit).
* Las credenciales locales se conservan de forma cifrada/privada en el dispositivo mediante `SharedPreferences` (`MODE_PRIVATE`), garantizando que al cerrar sesión se limpien los registros locales.

---





