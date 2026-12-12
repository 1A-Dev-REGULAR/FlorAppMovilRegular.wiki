## Pruebas de API — Autenticación

### Caso 1: Renovación y reuso de `refresh` token ya utilizado

* **Endpoint:** `POST /api/token/refresh/`
* **Precondiciones:** Usuario autenticado (`docente20@florapp.com`, ID 11) con un `refresh` token válido y no expirado.
* **Pasos:**
  1. Obtener tokens iniciales mediante `POST /api/token/` (se recibe `refresh_1`, terminado en `...BNfh9YPPuHV0`).
  2. Enviar `POST /api/token/refresh/` con `refresh_1` en el body JSON.
  3. Verificar que responda `200 OK` y entregue nuevos tokens (`refresh_2`, terminado en `...ZN8PrpPYCPA`).
  4. Enviar nuevamente `POST /api/token/refresh/` usando exactamente el mismo `refresh_1` ya utilizado.
* **Resultado esperado:** El servidor rechaza el reuso de `refresh_1` (por ejemplo, `401 Unauthorized` o `400 Bad Request` indicando token inválido o en lista negra) sin emitir nuevos tokens.
* **Resultado obtenido:** **Falló (Bug)** — Al reenviar `refresh_1`, el endpoint devolvió `200 OK` y generó nuevos tokens en lugar de invalidar el token anterior.

### Observación de seguridad / Bug para backend

* **Problema:** El `refresh` token anterior sigue siendo aceptado tras renovarse en `POST /api/token/refresh/`.
* **Riesgo:** Permite reutilizar un `refresh` token ya rotado.
* **Revisión sugerida:** Confirmar en el backend que esté habilitada la rotación y la invalidación/lista negra de `refresh` tokens anteriores al refrescar.