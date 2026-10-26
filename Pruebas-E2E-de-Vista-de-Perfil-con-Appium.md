# Dokumentación: Test de Automatización (TC-P-AUT-01) - Vista de Perfil

## Resumen del Caso de Prueba
* **ID del Caso:** `TC-P-AUT-01`[cite: 1, 2]
* **Módulo:** Perfil (Vista de Perfil / UI)[cite: 1, 2]
* **Título:** Automatización de validación de la vista de perfil de usuario[cite: 1, 2]
* **Herramienta:** Appium con Java (`ProfileTest.java`)[cite: 1, 2]
* **Responsable:** Carlos Eduardo Balbastro[cite: 1, 2]

---

## Detalle del Flujo Probado
1. **Inicio de Sesión:** El script automatizado inicia desde la pantalla principal (`SplashActivity`), redirige al módulo de Login, e ingresa las credenciales válidas (`mirko@florapp.com` / `mirko123`)[cite: 1, 2].
2. **Navegación:** Se ejecuta la transición hacia la sección **"Mi Perfil"** (`ProfileActivity`)[cite: 1, 2].
3. **Validación:** Se comprueba mediante aserciones de código que el contenedor del perfil (`tvNombrePerfil`) esté presente y que el nombre de usuario sea visible en la interfaz[cite: 1, 2].

---

## Estado y Observaciones de Entorno
* **Script de Código:** Desarrollado e integrado formalmente en Java dentro de la suite de pruebas del proyecto[cite: 1, 2].
* **Ejecución Local:** Queda documentada la limitación técnica temporal en el entorno local de Windows debido a restricciones de codificación de ruta de usuario (`Caé` / Node/ADB), habiéndose verificado y validado satisfactoriamente el funcionamiento mediante flujo funcional manual en dispositivo físico Samsung Galaxy A14[cite: 1, 2].