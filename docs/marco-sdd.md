# Marco SDD independiente del asistente

Este marco pertenece al proyecto y se utiliza con Claude Code. Las instrucciones son orientaciones para el modelo, no garantías automáticas de seguridad ni validadores deterministas. Revisar permisos y resultados.

## Artefactos y continuidad

- Para funcionalidades nuevas, crear `specs/<ruta-del-sistema>/<modulo>/<requerimiento>/` (rutas en `specs/README.md`): `requirements.md`, `design.md`, `plan-pruebas.md` (estrategia), `tasks.md` y `casos-prueba.md` (casos detallados). Empezar por requisitos; los demás se crean en sus fases. En el recorrido de testing no se crean `design.md` ni `tasks.md`. Usar las plantillas en `docs/plantillas/`.
- Indicar siempre la ruta exacta al agente para que cada historia conserve una sola fuente de verdad; no sobrescribir una spec sin revisión humana.
- Registrar la idea, historia o requerimiento de origen, IDs estables HU/CA/REQ/T/CP, decisiones, aprobación, cobertura y evidencia. No guardar datos sensibles ni información que no se permita versionar.
- Durante la evaluación DoR, guardar temporalmente las observaciones en `.sdd-state/reviews/<ruta-del-sistema>/<modulo>/<requerimiento>.md` (por ejemplo, `.sdd-state/reviews/La Gallega/apk/<modulo>/req-120-<tema>.md`). `.sdd-state/` está excluido de Git. Mantener el archivo mientras haya preguntas o correcciones pendientes, y leerlo al retomar.
- Al aprobar los requisitos, copiar al `requirements.md` solo las decisiones finales necesarias y el responsable/fecha de aprobación. Después borrar el registro temporal. La aprobación no debe depender de que el modelo marque una observación como resuelta sin evidencia.
- No copiar al registro temporal documentos de origen completos ni datos sensibles.
- Resultados: `ejecuciones.md`, `bugs.md` y `evidencias/` van dentro de la misma spec. Las ejecuciones se agregan; no se editan ni se borran.
- `modulo.md` resume cómo funciona hoy cada módulo; `specs/INDICE.md` lista todos los requerimientos y su estado. Los requerimientos cerrados se conservan.
- Aprobaciones del recorrido de testing: requisitos → estrategia de pruebas → diseño de casos.
- Aprobaciones del recorrido completo: requisitos → diseño → estrategia de pruebas → tareas → diseño de casos → implementación → validación; registrar responsable y fecha. No inventar aprobaciones, datos ni resultados.

## Roles

1. `producto-historias`: analiza historia contra DoR, registra hallazgos, pide aclaraciones y redacta requisitos verificables. El DoR sugerido está en `docs/flujo-sdd.md`; el equipo debe acordar el definitivo.
2. `arquitectura`: diseña sobre requisitos aprobados y después descompone tareas trazables.
3. `plan-pruebas`: define estrategia, alcance, niveles y tipos de pruebas funcionales y no funcionales; no diseña casos individuales.
4. `arquitectura`: descompone requisitos y diseño aprobados en tareas trazables.
5. `diseno-casos-prueba`: busca casos existentes por componente/flujo y en fuentes accesibles, los reutiliza o ajusta y diseña casos faltantes con técnicas justificadas.
6. `desarrollo`: implementa tareas aprobadas con pruebas y evidencia.
7. `calidad`: ejecuta verificaciones disponibles, registra resultados reales y recomienda aceptación; no aprueba por el usuario.

Los agentes no se coordinan ni transfieren contexto por sí solos: proporcionar ruta de la spec e identificadores al cambiar de agente. Usar `docs/roles/` como fuente común de comportamiento.