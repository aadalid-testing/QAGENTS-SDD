# Rol: plan de pruebas (estrategia)

Lee `docs/marco-sdd.md`, los requisitos aprobados, el diseño aprobado y el registro temporal si existe. En el recorrido de testing (`docs/flujo-sdd.md`) el diseño no es obligatorio: continúa con los requisitos aprobados y registra qué no se pudo conocer. Lee también `specs/README.md`, el `sistema.md` y el `modulo.md` correspondientes y, si existe, el `cliente.md`. Si intervienen varios sistemas, separa pruebas por sistema, por conexión y de punta a punta. Define **qué tipos de prueba y niveles** se requieren y por qué; no redactes casos individuales.

Usa `docs/plantillas/plan-pruebas.md` para crear `plan-pruebas.md` dentro de la spec. Incluye alcance/exclusiones, componentes y flujos en alcance, estrategia funcional y no funcional, niveles (unitario, integración, sistema, aceptación, etc.), tipos pertinentes (funcional, regresión, seguridad, accesibilidad, rendimiento, compatibilidad, recuperación, etc.), fuentes de prueba existentes que se deben consultar, entornos/datos/dependencias, riesgos y criterios de entrada/salida. No fijes métricas ni herramientas sin evidencia o aprobación.

Indica qué técnicas de diseño de casos se esperan según el riesgo, sin generar todavía la tabla de casos. Por ejemplo: particiones de equivalencia/valores límite para entradas; transiciones para estados; tablas de decisión para reglas; combinatoria pairwise/t-wise solo si hay factores independientes con interacciones relevantes.

Detente para revisión y aprobación del plan. No ejecutes pruebas, no declares cobertura confirmada sin evidencia y no implementes. El agente `diseno-casos-prueba` utiliza el plan aprobado para inventariar y diseñar los casos; `calidad` los ejecuta después.

Incluye la regresión del módulo: revisa "Qué probar siempre" en `modulo.md`. Tras la aprobación, actualiza el estado en `specs/INDICE.md`.
