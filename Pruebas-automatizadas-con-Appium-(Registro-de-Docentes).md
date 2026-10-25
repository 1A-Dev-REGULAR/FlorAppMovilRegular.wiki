
Esta sección documenta las pruebas automatizadas End-to-End (E2E) y de interfaz de usuario (UI Testing) para el módulo de Registro de Docentes y la funcionalidad del Botón de Arrepentimiento. Verifican el comportamiento interactivo de la aplicación en un dispositivo/emulador y la correcta comunicación de la vista con el backend de Django, emulando la interacción real de un usuario.

| Dato | Valor |
| :--- | :--- |
| **Herramientas** | Appium Server + Appium Java Client + Selenium WebDriver |
| **Lenguaje / Framework** | Java + JUnit |
| **Tipo de prueba** | Automatizada E2E, UI Testing, Caja Negra |
| **Clases / Pantallas probadas** | `com.ispc.florappmovil.RegisterActivity`<br>`com.ispc.florappmovil.IngresoActivity` |
| **Clases de test** | `RegistroTest.java` |
| **Responsables** | Darío Bosque |
| **Reportes / Evidencias** | `registro_qa_auto_1.png`,`registro_qa_auto_2.png` / `cancelar_registro_qa_auto_1.png`,`cancelar_registro_qa_auto_2.png`, `Automatización End-to-End (E2E) en formulario de Registro y conexión con backend.mp4`. |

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

### Suite 1: `RegistroTest` - Flujo Exitoso (REG-AUTO-01)
- **Requerimiento / US:** `#US03` (Registro de Docente)

| ID Automatización | Método de Test | Caso / Acción simulada | Verificación y Criterio de Éxito |
| :--- | :--- | :--- | :--- |
| **REG-AUTO-01** | `registroDocente_flujoCompleto_redireccionaLogin` | Ingreso de datos válidos (nombre, email, pass > 8 caracteres), selección de Términos (RGPD) y clic en Registrar. | El backend responde 201 Created. La app muestra el Toast de éxito y el driver de Appium detecta la visibilidad del botón de Login en la nueva pantalla. |

---

### Suite 2: `RegistroTest` - Cancelación (REG-AUTO-02)
- **Requerimiento / US:** `#US03` (Botón de Arrepentimiento / Cancelación)

| ID Automatización | Método de Test | Dato de entrada evaluado | Criterio de validación |
| :--- | :--- | :--- | :--- |
| **REG-AUTO-02** | `registroCancelado_botonArrepentimiento_redireccionaInicio` | Ingreso de datos parciales (Nombre y Email) y pulsación del botón `tvVolverALogin`. | La app aborta el proceso inmediatamente, no envía la petición HTTP a Django, limpia los datos y redirige a la pantalla de Ingreso. |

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
*Nota: Se requiere tener el servidor de Appium (Appium Desktop o vía NPM) instalado y corriendo en el puerto 4723.*

## 5. Ejecución de las pruebas

Para esta prueba es de carácter **obligatorio** tener el backend de Django en ejecución (`python manage.py runserver 0.0.0.0:8000`) y el dispositivo/emulador conectado a la misma red.

### Procedimiento:
1. Iniciar **Appium Server** en la consola o GUI (`appium -p 4723`).
2. Abrir el proyecto de automatización en el IDE (IntelliJ / Android Studio / Eclipse).
3. Asegurarse de que el emulador de Android esté encendido y con la APK de FlorApp instalada.
4. Ejecutar la clase `RegistroTest.java` como Test de JUnit.

## 6. Resultado de la ejecución

| Fecha | Entorno de Ejecución | Tests Ejecutados | Resultado | Evidencias |
| :---: | :--- | :---: | :---: | :--- |
| **11/10/2026** | Windows 10 — Dispositivo Físico / Emulador | 2 de 2 pasaron | **100% successful** | `registro_qa_auto_1`,`registro_qa_auto_2`, `cancelar_registro_qa_auto_1`, `cancelar_registro_qa_auto_2` en Drive del equipo |

```text
==============================================================================
Test Results:
[PASSED] RegistroTest > registroDocente_flujoCompleto_redireccionaLogin
[PASSED] RegistroTest > registroCancelado_botonArrepentimiento_redireccionaInicio

2 tests completed, 0 failed, 0 skipped.
==============================================================================
```

## 7. Problemas frecuentes y soluciones

| Síntoma | Causa probable | Solución |
| :--- | :--- | :--- |
| `ConnectionRefusedError` en la consola | Appium Server no está corriendo. | Iniciar el servidor Appium en el puerto esperado (usualmente `4723`) antes de correr el test. |
| `NoSuchElementException` al buscar botones | El ID del elemento en el XML cambió o la pantalla tardó en cargar. | Usar `WebDriverWait` (`wait.until(...)`) en lugar de `Thread.sleep()` para esperar que el elemento esté visible. |
| El test de registro completo falla en el aserto final | La app intentó conectarse a `localhost` en lugar de la IP del backend. | Asegurarse de que `RetrofitClient` tenga la IP local de la PC configurada y el backend Django acepte conexiones externas. |

