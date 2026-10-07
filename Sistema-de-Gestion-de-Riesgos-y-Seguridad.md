# Sistema de Gestión de Riesgos de la Aplicación Móvil (FlorAppMovil)

Este documento define la estructura de gobierno de ciberseguridad, monitoreo, auditoría y asignación de responsabilidades para mantener la confidencialidad, integridad y disponibilidad del ecosistema FlorApp (Android + Django REST Framework).

---

## 1. Matriz de Políticas de Seguridad, Monitoreo y Responsabilidades

| ID Política | Política de Seguridad | Frecuencia de Revisión | Responsable(s) | Mecanismo de Control / Auditoría |
| :--- | :--- | :--- | :--- | :--- |
| **POL-SEC-01** | **Gestión de Credenciales:** Prohibido el *hardcodeo* de claves o `SECRET_KEY`. Manejo vía variables de entorno (`.env`). | En cada Pull Request | Eric Heredia / Kiara Fernandez | Revisión de código (*Code Review*) antes de mergear a `develop`. |
| **POL-SEC-02** | **Autenticación Fuerte via JWT:** Expiración de Access Tokens y Refresh Tokens. Almacenamiento seguro en `SharedPreferences` privado. | Por Sprint | Carlos Balbastro / Darío Bosque | Auditoría de peticiones HTTP con tokens vencidos o manipulados. |
| **POL-SEC-03** | **Políticas Globas de Permisos:** Denegación por defecto (`IsAuthenticated` global en DRF). Solo Login y Registro son públicos (`AllowAny`). | Por Release | Ignacion Bentivoglio | Pruebas de acceso sobre endpoints privados usando usuarios no autenticados (HTTP 401/403). |
| **POL-SEC-04** | **Protección de Datos (Anti-IDOR):** Validación de propiedad sobre los recursos. Un usuario no puede modificar recursos de terceros. | Por Sprint | Florencia Lorenzati / Ignacio Bentivoglio | Verificación de permisos por ID de objeto mediante pruebas con Postman. |
| **POL-SEC-05** | **Almacenamiento Seguro de Claves:** Hash nativo de Django (PBKDF2). Prohibido guardar contraseñas en texto plano. | Por Release | Dario Bosque | Verificación de hashes en tablas de MySQL y validación de métodos `check_password`. |
| **POL-SEC-06** | **Registros de Auditoría:** Monitoreo de intentos de acceso denegado (401/403) y fallos de autenticación en los logs de la API. | Semanal | Kiara Fernandez | Inspección de logs de la aplicación en consola o archivo sin exponer credenciales. |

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

## 3. Fundamentación Técnica de Autenticación y Autorización (JWT)

1. **Protocolo y Librería:** Se implementó `djangorestframework-simplejwt` sobre Django REST Framework.
2. **Ciclo de Vida del Token:**
   * El cliente (*Android*) envía credenciales `username` y `password` al endpoint `/api/token/`.
   * El backend valida la clave mediante hashes PBKDF2 y responde el par de tokens: **Access Token** (corta duración con cabecera `Authorization: Bearer <token>`) y **Refresh Token**.
3. **Persistencia en el Cliente Mobile:** El Access Token se almacena en `SharedPreferences` en modo privado (`MODE_PRIVATE`), restringiendo el acceso únicamente al paquete de la app (`com.ispc.florappmovil`).