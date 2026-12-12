# Sprint 3 — FlorApp

- **Proyecto:** FlorApp (Aplicación móvil Android y Backend web)
- **Sprint:** Sprint 3
- **Período:** `[Fecha inicio DD/MM/AAAA]` al `[Fecha cierre / presentación DD/MM/AAAA]`
- **Equipo (4 integrantes):**
  - **Kiara Fernández** — `[Rol / focos del Sprint 2: ej. App, QA / Testing, UI]`
  - **Eric Heredia** — `[Rol / focos del Sprint 2: ej. App, Backend, Integración]`
  - **Carlos Balbastro** — `[Rol / focos del Sprint 2: ej. Backend, App, Base de datos]`
  - **Rubén Darío Bosque** — `[Rol / focos del Sprint 2: ej. Backend, App, Testing]`

## Objetivo del Sprint 3
Estabilizar y asegurar la aplicación completa antes del pase a `main` y la entrega final: mitigar vulnerabilidades de seguridad (OWASP), corregir errores funcionales y de contraste/accesibilidad en la app móvil, desplegar el backend en producción, ejecutar el plan de pruebas integral (71 casos de prueba) y dejar lista la documentación técnica.

## Alcance y distribución por integrante (37 tareas totales)

| Integrante | Tareas asignadas | Focos principales en el Sprint 3 |
| :--- | :---: | :--- |
| **Eric Heredia** | 12 | Logging seguro (`A1`), edición de fichas sin perder imágenes (`A2`), manejo de sesión vencida 401 (`A4`), filtros y preselección de categorías (`A7`), contraste en Spinners (`A10`), subida de fotos desde galería (`A13`), animación y carrusel en tarjetas (`A14`, `A15`), deploy en PythonAnywhere (`B11`), limpieza de repo (`G1`), READMEs/IEEE830 (`G3`) e integración final a `main` (`G5`). |
| **Carlos Balbastro** | 9 | Hasheo de contraseñas (`B1`), permisos por rol Administrador (`B2`), asignación de dueño de ficha por token (`B3`), límite de intentos de login (`B7`), refresh tokens y `JWT_SECRET` (`B8`), mensajes de error 403 (`A6`), contraste en ítems (`A11`), ver/ocultar contraseña (`A12`) y Wiki de Ciberseguridad (`G2`). |
| **Rubén Darío Bosque** | 9 | Logs de seguridad con IP (`B5`, `B6`), endpoint de imágenes (`B4`) y subida multipart (`B12`), limpieza de código/endpoints inseguros (`B9`), preselección de rol al editar usuario (`A8`), tests unitarios backend (`B10`) y colección Postman/Newman (`T2`). |
| **Kiara Fernández** | 8 | Validaciones en Contacto (`A3`) y Editar Perfil (`A9`), mejoras de accesibilidad y navegación (`A5`), tests unitarios JUnit (`T1`) y Espresso (`T3`), plan de pruebas, matriz e informe de accesibilidad (`T5`), gestión de Kanban/Issues/Milestone (`G4`) y seguimiento de bugs/retest (`T4`). |

## Alcance y distribución por integrante

| Integrante | Tareas / funcionalidades del Sprint 2 | Estado al cierre |
| :--- | :--- | :--- |
| **Kiara Fernández** | `[Listar tareas, pantallas o pruebas asignadas]` | `[Listo / En revisión / Pendiente]` |
| **Eric Heredia** | `[Listar tareas, pantallas o endpoints asignados]` | `[Listo / En revisión / Pendiente]` |
| **Carlos Balbastro** | `[Listar tareas, endpoints o validaciones asignadas]` | `[Listo / En revisión / Pendiente]` |
| **Rubén Darío Bosque** | `[Listar tareas, endpoints o pruebas asignadas]` | `[Listo / En revisión / Pendiente]` |

## Pruebas, evidencias y entregables
- **Casos de prueba ejecutados:** `[Cantidad o IDs de casos probados]`
- **Ramas / Pull Requests:** `[Ramas feature/* integradas a develop]`
- **Evidencias:** `[Enlaces a capturas, videos, colección de Postman o notas de prueba]`

## Criterios de terminado (Definition of Done)
- Código integrado mediante Pull Request a la rama de desarrollo correspondiente sin errores de compilación.
- Funcionalidades probadas en el flujo acordado por el equipo.
- Documentación o tablero actualizado con el estado final de cada tarea.

## Retrospectiva breve (Qué salió bien / Qué mejorar)
- **Qué salió bien:** `[Anotar avances o coordinación del equipo]`
- **A mejorar para el siguiente sprint:** `[Anotar cuellos de botella, dependencias o validaciones pendientes]`