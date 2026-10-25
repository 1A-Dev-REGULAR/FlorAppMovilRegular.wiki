
Esta sección documenta las pruebas automatizadas End-to-End (E2E) y de interfaz de usuario (UI Testing) para el módulo de Registro de Docentes y la funcionalidad del Botón de Arrepentimiento. Verifican el comportamiento interactivo de la aplicación en un dispositivo/emulador y la correcta comunicación de la vista con el backend de Django, emulando la interacción real de un usuario.

| Dato | Valor |
| :--- | :--- |
| **Herramientas** | Appium Server + Appium Java Client + Selenium WebDriver |
| **Lenguaje / Framework** | Java + JUnit |
| **Tipo de prueba** | Automatizada E2E, UI Testing, Caja Negra |
| **Clases / Pantallas probadas** | `com.ispc.florappmovil.RegisterActivity`<br>`com.ispc.florappmovil.IngresoActivity` |
| **Clases de test** | `RegistroE2ETest.java` |
| **Responsables** | Darío Bosque / Kiara Fernández / Eric Heredia |
| **Reportes / Evidencias** | `registro_qa_auto_1.mp4/png` / `registro_qa_auto_2.mp4/png` |

---

## 1. ¿Qué es cada cosa y para qué sirven estas pruebas?

### Appium y Pruebas End-to-End (E2E)
Appium es una herramienta de código abierto que permite automatizar aplicaciones móviles. A diferencia de las pruebas unitarias, estas pruebas levantan la aplicación real en un dispositivo físico o emulador, y simulan toques y tipeos en la pantalla tal como lo haría una persona.
- Sirven para confirmar que todos los componentes (UI local, almacenamiento, validaciones y la API de Django en red) funcionan en conjunto de forma exitosa.

### Pruebas de usabilidad y cancelación (Botón de Arrepentimiento)
Simulan el abandono intencional de un flujo crítico. Sirven para garantizar que el sistema cumpla con normativas de protección de datos (RGPD) al no registrar información en el backend si el usuario decide abortar la operación en el último momento.

---

## 2. Capa probada: Presentación e Integración (Frontend + Backend)

En el módulo de Registro, las pruebas automatizadas cubren el flujo completo de la pantalla y su integración de red:

| Capa | Técnica / Herramienta | Qué simula / verifica |
| :--- | :--- | :--- |
| **UI (Frontend)** | Appium (`findElement`, `click`, `sendKeys`) | Simula la entrada de datos del usuario, el llenado del formulario, la pulsación de botones y la marcación de checkboxes. |
| **Integración (Backend)** | Red local (Backend Django Activo) | Verifica que al hacer clic en registrar, la App se comunique realmente con Django, procese la petición y devuelva un código HTTP 201 provocando la redirección visual. |

---

## 3. Pruebas implementadas

### Suite 1: `RegistroE2ETest` - Flujo Exitoso (TC-03-REG-AUTO-01)
- **Requerimiento / US:** `#US03` (Registro de Docente)

| ID Automatización | Método de Test | Caso / Acción simulada | Verificación y Criterio de Éxito |
| :--- | :--- | :--- | :--- |
| **TC-03-REG-AUTO-01** | `registroDocente_flujoCompleto_redireccionaLogin` | Ingreso de datos válidos (nombre, email, pass > 8 caracteres), selección de Términos (RGPD) y clic en Registrar. | El backend responde 201 Created. La app muestra el Toast de éxito y el driver de Appium detecta la visibilidad del botón de Login en la nueva pantalla. |

---

### Suite 2: `RegistroE2ETest` - Cancelación (TC-03-REG-AUTO-02)
- **Requerimiento / US:** `#US03` (Botón de Arrepentimiento / Cancelación)

| ID Automatización | Método de Test | Dato de entrada evaluado | Criterio de validación |
| :--- | :--- | :--- | :--- |
| **TC-03-REG-AUTO-02** | `registroCancelado_botonArrepentimiento_redireccionaInicio` | Ingreso de datos parciales (Nombre y Email) y pulsación del botón `tvVolverALogin`. | La app aborta el proceso inmediatamente, no envía la petición HTTP a Django, limpia los datos y redirige a la pantalla de Ingreso. |

---

## 4. Configuración en Gradle / Maven

Para ejecutar los scripts de automatización con Appium en Java, se deben incluir las siguientes dependencias en el archivo de configuración del proyecto de pruebas:

```groovy
dependencies {
    testImplementation 'junit:junit:4.13.2'
    testImplementation 'io.appium:java-client:8.3.0'
    testImplementation 'org.seleniumhq.selenium:selenium-java:4.8.3'
}
```
Nota: Se requiere tener el servidor de Appium (Appium Desktop o vía NPM) instalado y corriendo en el puerto 4723.

