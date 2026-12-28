# Marco de desarrollo guiado por especificaciones

Un marco propio para convertir necesidades de producto o historias de usuario en especificaciones, código y pruebas verificables. Funciona con agentes de Claude Code. No presupone un lenguaje ni un framework.

## Uso con Claude Code

1. Consultar [el marco SDD](docs/marco-sdd.md) y [el flujo completo](docs/flujo-sdd.md).
2. En Claude Code, pedir que use el subagente por nombre o seleccionarlo con `--agent`. Puede ser necesario abrir una sesión nueva tras crear los agentes.
3. Empezar con `producto-historias`, a partir de una idea, un requerimiento o una historia ya escrita. Continuar con `arquitectura`, `plan-pruebas` (estrategia), `arquitectura` (tareas), `diseno-casos-prueba` (casos), `desarrollo` y `calidad`, revisando y aprobando cada fase.
4. Las specs aprobadas se guardan bajo [specs/](specs/README.md). Mientras la historia esté en revisión, las observaciones temporales quedan en `.sdd-state/reviews/` (local, ignorado por Git); se borran tras aprobar los requisitos y trasladar las decisiones finales al spec.

## Recorrido de testing (habitual)

Requisitos (`producto-historias`) → plan (`plan-pruebas`) → casos (`diseno-casos-prueba`), con aprobación en cada paso. Después, `calidad` registra ejecuciones, evidencias y bugs. Todos los requerimientos están en [el índice](specs/INDICE.md). No requiere diseño ni tareas. Ver [el detalle](docs/flujo-sdd.md).

## Flujo completo paso a paso

| Etapa | Agente | Resultado y control humano |
| --- | --- | --- |
| 1. DoR | `producto-historias` | Evalúa criterios; si hay bloqueos, guarda observaciones temporales. Si pasa, crea el borrador de requisitos. |
| 2. Requisitos | `producto-historias` | Genera `requirements.md`; producto revisa la fidelidad y aprueba antes de diseñar. |
| 3. Diseño | `arquitectura` | Diseña sobre requisitos aprobados; el equipo revisa. |
| 4. Estrategia de pruebas | `plan-pruebas` | Define plan funcional/no funcional, tipos, niveles, alcance y riesgos. |
| 5. Tareas | `arquitectura` | Descompone en tareas trazables; el equipo aprueba. |
| 6. Diseño de casos | `diseno-casos-prueba` | Inventaría casos existentes; reutiliza/ajusta y diseña faltantes con técnicas justificadas. |
| 7. Desarrollo | `desarrollo` | Implementa tareas aprobadas con pruebas y evidencia. |
| 8. Validación | `calidad` | Contrasta cada criterio y caso con resultados/evidencia. |

Cada requerimiento se ubica en una carpeta propia dentro de su sistema, según [specs/](specs/README.md). Las [plantillas](docs/plantillas/requirements.md) son guías para copiar, no especificaciones activas. Revisar cada fase antes de avanzar.

Para retomar observaciones DoR entre sesiones, se usa `.sdd-state/reviews/<ruta-del-sistema>/<modulo>/<requerimiento>.md`, un archivo local excluido de Git. Al aprobar requisitos, se trasladan al spec las decisiones finales necesarias y se elimina el registro temporal. Consulta [el procedimiento](docs/flujo-sdd.md) y [la plantilla](docs/plantillas/revision.md). No es memoria automática.

## Primera historia

En Claude Code, usar `producto-historias`, compartir la idea o historia sin datos sensibles y escribir: «Evalúa esta historia contra el DoR. Resume su objetivo, criterios y dudas; no crees aún los requisitos». Resueltas las dudas, pedir: «Con la historia revisada, crea los requisitos de una spec y detente para aprobación». Entregar a cada agente la ruta de la spec.

No inventar datos, estados, decisiones, ni resultados de pruebas.

## Material de referencia

- [Flujo detallado y reglas de trazabilidad](docs/flujo-sdd.md)
- [Plantilla de requisitos e historias](docs/plantillas/requirements.md)
- [Plantilla de diseño](docs/plantillas/design.md)
- [Plantilla de tareas](docs/plantillas/tasks.md)
- [Plantilla de plan de pruebas](docs/plantillas/plan-pruebas.md)
- [Plantilla de diseño de casos de prueba](docs/plantillas/casos-prueba.md)