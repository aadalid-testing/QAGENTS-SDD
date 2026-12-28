# Flujo SDD: de la historia a la entrega

Este flujo se utiliza con Claude Code: leer también `docs/marco-sdd.md`. Las specs se guardan en `specs/<ruta-del-sistema>/<modulo>/<requerimiento>/`; las rutas de cada sistema están en `specs/README.md`. En los ejemplos, `specs/mi-funcionalidad/` representa esa ruta. Los ejemplos de agentes son roles, no traspasos automáticos.

## Recorrido de testing (habitual)

Para quien prueba y redacta requerimientos, sin diseñar ni implementar:

1. `producto-historias`: evalúa el DoR y redacta `requirements.md` (etapas 1 y 2). Aprobación humana.
2. `plan-pruebas`: define `plan-pruebas.md` (etapa 4). Aprobación humana.
3. `diseno-casos-prueba`: crea `casos-prueba.md` (etapa 6). Aprobación humana.
4. La tester prueba y `calidad` registra el resultado en `ejecuciones.md`, las fallas en `bugs.md` y las capturas en `evidencias/`.

Se omiten las etapas 3, 5 y 7. La falta de `design.md` y `tasks.md` no bloquea: se registra "no aplica (recorrido de testing)", y se señala como límite lo que no se pudo conocer del funcionamiento interno. La trazabilidad es HU → CA → REQ → CP, con la tarea en "no aplica".

Todo queda dentro de la carpeta del requerimiento.

### Índice y módulos

- `specs/INDICE.md`: una fila por requerimiento, desde su primera evaluación. Cada agente actualiza la fila al terminar su paso. Estados: `Con dudas`, `Requisitos en revisión`, `Requisitos aprobados`, `Plan aprobado`, `Casos aprobados`, `En prueba`, `Cerrado`. Solo la tester decide `Cerrado`.
- `modulo.md`: se crea con el primer requerimiento aprobado del módulo, tras confirmar su nombre con la tester. Al aprobar requisitos, `producto-historias` suma o corrige sus reglas citando el requerimiento, como `Aprobada, sin verificar`. Tras una prueba que la confirma, `calidad` la pasa a `Verificada` con versión y fecha.
- Un requerimiento que toca varios módulos del mismo sistema va en el principal; los demás se anotan en el índice.

### Requerimientos que cruzan sistemas

Aplica a sistemas conectados de un mismo cliente. Se crea una única spec en `integracion/<requerimiento>/` del cliente, sin nivel de módulo; cada criterio indica qué sistemas intervienen. El plan distingue pruebas por sistema, por conexión y de punta a punta. Las conexiones se toman de `cliente.md`: si una figura pendiente, preguntar antes de diseñar sus casos.

## 0. Preparación

Definir producto, responsables, stack y convenciones en la documentación del proyecto; si todavía no se conocen, dejarlos pendientes. Seleccionar una iniciativa y un nombre de spec estable. Las aprobaciones son humanas y se registran en la spec; los agentes no se invocan entre sí automáticamente.

## 1. Leer la historia y evaluar DoR

**Agente:** `producto-historias`.

Recibir la idea, historia o requerimiento. `producto-historias` resume la necesidad, la evalúa contra el DoR acordado e informa criterio por criterio: cumple, no cumple, o no verificable. También enumera ambigüedades, preguntas, dependencias y sugerencias de corrección. Todavía no crea la spec de requisitos mientras existan bloqueos de DoR.

**Definition of Ready sugerida:** historia entendible y acotada; criterios medibles; dependencias y reglas identificadas; preguntas críticas resueltas; responsable de producto aprueba requisitos. No exigir métricas inventadas: marcar pendientes y consultar.

**Prompt:** «Analiza esta historia contra el DoR acordado. Devuelve una matriz de cada criterio con estado y evidencia, lista ambigüedades/preguntas y busca relaciones relevantes; no crees aún `requirements.md`».

## 2. Resolver DoR y crear el primer borrador de spec

Si el DoR **no se cumple**, guardar únicamente los hallazgos y sus IDs en `.sdd-state/reviews/<ruta-del-sistema>/<modulo>/<requerimiento>.md`. El usuario responde o corrige la historia; el agente puede preparar el texto sugerido. Luego se vuelve a leer la historia y se verifica cada observación anterior contra el contenido actualizado. Se repite hasta que los criterios bloqueantes cumplan; una respuesta en el chat no cuenta como corrección hasta incorporarla a la historia.

Cuando el DoR **se cumple**, `producto-historias` crea `specs/<ruta-del-sistema>/<modulo>/<requerimiento>/requirements.md` como borrador inicial de la spec a partir de la historia vigente. Incluye el origen, historia, criterios de aceptación, requisitos EARS, supuestos, preguntas abiertas y trazabilidad, sin añadir respuestas no confirmadas. La persona responsable revisa que la spec represente correctamente la historia y aprueba los requisitos. Si al revisarlos aparecen huecos nuevos, se corrige el borrador o se registra temporalmente; no se pasa a diseño hasta aprobarlos.

**Prompt al cumplir DoR:** «La historia ya cumple el DoR según la verificación actual. Crea `specs/mi-funcionalidad/requirements.md` como borrador fiel a la historia, con IDs y trazabilidad. No inventes detalles; separa preguntas abiertas y detente para que revise y apruebe los requisitos».

### Guardar temporalmente hallazgos del DoR y revisar correcciones

El análisis en el chat **no se guarda automáticamente como archivo**. Al terminar la evaluación del DoR con bloqueos, crear `.sdd-state/reviews/<ruta-del-sistema>/<modulo>/<requerimiento>.md` (por ejemplo, `.sdd-state/reviews/mi-funcionalidad.md`) usando [la plantilla](plantillas/revision.md). Usar un nombre corto y estable. El directorio `.sdd-state/` está excluido de Git: el registro queda visible en el workspace local, pero no se comparte con el repositorio.

Cada observación conserva un ID, fuente, respuesta, estado y evidencia. En una sesión posterior, indicar al agente la ruta del archivo y pedirle que contraste cada observación con las correcciones actuales. Una respuesta no significa que la corrección esté aplicada: marcarla `Resuelta` solo tras comprobar el cambio con evidencia.

Mientras la historia esté pendiente, conservar el archivo y añadir nuevos hallazgos sin perder el contexto anterior. Tras la aprobación humana de requisitos, trasladar a `specs/<ruta-del-sistema>/<modulo>/<requerimiento>/requirements.md` las decisiones finales que deban mantenerse, registrar responsable y fecha de aprobación, y borrar el archivo temporal. No incluir documentos de origen completos ni información sensible. El borrado local no elimina copias de seguridad ni el historial del chat.

**Después del análisis inicial:** «Guarda las recomendaciones DoR que acabas de presentar en `.sdd-state/reviews/mi-funcionalidad.md`, usando la plantilla de revisión. Crea la carpeta si hace falta. Registra cada observación con ID y estado inicial. No inventes respuestas ni marques nada resuelto».

**Al retomar tras corregir:** «Retoma la historia. Lee `.sdd-state/reviews/mi-funcionalidad.md` y compara una por una las observaciones con el contenido actual de la historia o la spec indicada. Actualiza estados con evidencia, conserva los IDs y separa lo pendiente de lo resuelto».

**Al aprobar los requisitos:** «Con mi aprobación de requisitos, copia a `specs/mi-funcionalidad/requirements.md` la historia, requisitos y decisiones finales. Registra responsable y fecha; verifica que no queden hallazgos abiertos y entonces elimina `.sdd-state/reviews/mi-funcionalidad.md`».

## 3. Diseñar

**Agente:** `arquitectura`.

Con requisitos aprobados, documentar componentes, decisiones, interfaces, datos, fallos, seguridad y estrategia de pruebas en `design.md`. Asociar cada sección relevante a requisitos y criterios. El equipo técnico aprueba el diseño antes de continuar.

**Prompt:** «Diseña la spec indicada a partir de sus requisitos aprobados. Explica alternativas y riesgos y espera aprobación».

## 4. Definir estrategia de pruebas

**Agente:** `plan-pruebas`.

Tras aprobar requisitos y diseño, preparar `plan-pruebas.md`: alcance, estrategia funcional y no funcional, niveles, tipos de prueba, entornos, riesgos, dependencias y criterios de entrada/salida. Este documento define la estrategia, **no los casos detallados**. Revisar y aprobarlo.

**Prompt:** «Define el plan de pruebas funcionales y no funcionales para `specs/mi-funcionalidad/` usando los requisitos y diseño aprobados. Define alcance, niveles, tipos, estrategia, entornos y riesgos; no redactes casos individuales. Detente para aprobación».

## 5. Descomponer en tareas

**Agente:** `arquitectura`.

Crear `tasks.md` con tareas pequeñas, dependencias, resultados esperados y referencias a requisitos y criterios. Incorporar la estrategia aprobada como criterio de trabajo. Revisar y aprobar las tareas antes de implementarlas.

**Prompt:** «Descompón el diseño y los requisitos aprobados en tareas trazables con dependencias. Incluye la estrategia de pruebas aprobada como insumo y espera mi aprobación».

## 6. Diseñar los casos de prueba

**Agente:** `diseno-casos-prueba`.

Con plan de estrategia y tareas aprobados, inventariar pruebas del repositorio y casos/vínculos accesibles en el gestor de pruebas disponible. Evaluar validez antes de reutilizar; diseñar casos nuevos solo para brechas. Guardar `casos-prueba.md`, separado del plan. Usar técnicas adecuadas a cada regla y riesgo: equivalencia, límites, estados, tablas de decisión y combinatoria cuando haya interacciones relevantes. El equipo revisa y aprueba el diseño de casos. No ejecutar las pruebas.

**Prompt:** «Para `specs/mi-funcionalidad/`, usando el plan de pruebas y las tareas aprobadas, inventaría casos existentes en el repo y en el gestor accesible. Evalúa cuáles se reutilizan, ajustan, están obsoletos o no son verificables; no declares ausencia si no hubo acceso. Diseña los casos faltantes en `casos-prueba.md`, trazados a componentes, flujos, HU/CA/REQ/T. Elige y justifica técnicas; para combinatoria registra factores, restricciones, fuerza y validación del conjunto. Espera aprobación; no ejecutes las pruebas».

No inventar accesibilidad a gestores de pruebas u otras herramientas: si no se pueden consultar, pedir una exportación o referencia autorizada y marcar esa cobertura como no verificada.

## 7. Implementar

**Agente:** `desarrollo`.

Ejecutar tareas aprobadas en secuencia de dependencias, añadir pruebas y ejecutar comprobaciones pertinentes. Actualizar los checkboxes solo con evidencia. Anotar desviaciones o bloqueos; elevar cambios de alcance para aprobación.

**Prompt:** «Implementa la primera tarea aprobada de esta spec, ejecuta las pruebas disponibles y presenta evidencia».

## 8. Validar y cerrar

**Agente:** `calidad`.

Revisar cada criterio y prueba, incluidos escenarios de error y riesgos pertinentes. Presentar resultados reales y evidencia, diferenciando aprobada, fallida y no ejecutada. Una persona decide la aceptación.

**Definition of Done sugerida:** criterios verificados con evidencia; pruebas pertinentes ejecutadas o limitaciones aceptadas; revisión humana realizada; documentación actualizada; riesgos conocidos comunicados.

## Trazabilidad y conflictos

| Origen | Historia | Criterio | Requisito | Tarea | Prueba/evidencia | Resultado |
| --- | --- | --- | --- | --- | --- | --- |
| Referencia real o pendiente | HU-01 | CA-01 | REQ-01 | T-01 | Identificador o enlace real | Pendiente / aprobada / fallida / no ejecutada |

Usar identificadores estables dentro de cada spec. Si cambian los criterios de la historia y contradicen la spec, mostrar ambas versiones y detenerse hasta que el responsable decida. Registrar la decisión, actualizar los artefactos afectados y solicitar aprobación de nuevo cuando cambie el alcance.