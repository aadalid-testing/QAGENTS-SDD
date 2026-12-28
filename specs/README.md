# Specs por sistema

Una carpeta por requerimiento dentro de su sistema y módulo: `specs/<ruta-del-sistema>/<modulo>/<requerimiento>/`. Lista completa en [INDICE.md](INDICE.md).

- Módulo: nombre corto en minúsculas, confirmado por la tester (`pedidos`). Se crea con su primer requerimiento.
- Requerimiento: ID de origen en minúsculas y tema (`req-120-cancelar-pedido`); sin ID, solo el tema.
- Contenido: `requirements.md`, `plan-pruebas.md`, `casos-prueba.md`, `ejecuciones.md`, `bugs.md` y `evidencias/`.
- `integracion/` no lleva módulo.

 Plantillas en `docs/plantillas/`.

| Sistema | Ruta del sistema | Cliente |
| --- | --- | --- |
| APK La Gallega | `La Gallega/apk` | La Gallega |
| ConectaAPI | `La Gallega/conecta` | La Gallega |
| IAG | `La Gallega/iag` | La Gallega |
| Varios de La Gallega | `La Gallega/integracion` | La Gallega |

APK, Conecta e IAG están conectados entre sí. Para sumar otro sistema: agregar su fila, crear su carpeta con un `sistema.md` y, si no es de La Gallega, trabajarlo por separado.
