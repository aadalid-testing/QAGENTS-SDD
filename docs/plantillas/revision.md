# Registro temporal de revisión: <funcionalidad>

> Plantilla para el archivo local `.sdd-state/reviews/<ruta-del-sistema>/<modulo>/<requerimiento>.md`. `.sdd-state/` está ignorado por Git. No es memoria automática. Eliminar este registro después de aprobar requisitos y trasladar las decisiones finales necesarias a `requirements.md`.

- Spec y versión o fecha revisada: <ruta y versión/fecha reales>
- Origen: <idea, documento o referencia reales, o pendiente>
- Última revisión: <fecha real y responsable>

## Hallazgos

Conservar los identificadores aunque se resuelva un hallazgo. Añadir filas o entradas; no borrar el historial. No incluir credenciales, datos sensibles ni documentos completos innecesarios.

| ID | Fuente y referencia | Observación | Respuesta o decisión | Estado | Evidencia y última verificación |
| --- | --- | --- | --- | --- | --- |
| OBS-01 | <archivo/sección o referencia> | <ambigüedad concreta> | <respuesta acordada o pendiente> | Abierta | <referencia o pendiente> |

**Estados:** `Abierta` = falta una respuesta; `Corrección propuesta` = hay respuesta o texto propuesto, pero no se verificó en la spec; `Resuelta` = se comprobó la corrección en el documento vigente y se registró la evidencia; `Reabierta` = una revisión posterior detectó que ya no se cumple. Una respuesta no convierte automáticamente el hallazgo en resuelto. Si no se puede comprobar, mantenerlo pendiente y explicar por qué.

## Historial mientras está pendiente

| Fecha | Versión revisada | Resumen | Pendientes |
| --- | --- | --- | --- |
| <fecha> | <referencia real> | <cambios y comprobaciones realizadas> | <IDs abiertos> |

## Contexto consultado

Registrar solo si está autorizado y es necesario: fuente, referencia y fecha de consulta; evitar copiar la historia completa. Esta información es una fotografía, no se actualiza sola; volver a consultar la fuente antes de proponer cambios. Al aprobar, conservar en el spec solo las decisiones finales necesarias y borrar este archivo temporal.