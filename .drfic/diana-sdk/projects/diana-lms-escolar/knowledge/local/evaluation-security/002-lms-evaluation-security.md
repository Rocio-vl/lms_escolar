# LMS Evaluation Security — Diana Project-Specific Knowledge

> **ID**: 002-lms-evaluation-security
> **Generado**: 2026-05-01
> **Scope**: project-specific
> **Estado**: 🟢 Completo
> **Fuente**: diana-lms-escolar constitution + initiative spec + skills manifest

## TL;DR

La seguridad de las evaluaciones en LMS Escolar garantiza que la corrección y el grading ocurran exclusivamente en el servidor, evitando exposición de respuestas y lógica de evaluación en el cliente.

## Conceptos Clave

- Grading seguro: la puntuación se calcula en el backend.
- Evaluaciones server-side: ninguna lógica de corrección vive en el cliente.
- Kill-switch de IA: desactivar sugerencias de IA durante exámenes activos.

## Descripción

El motor de evaluaciones debe diseñarse para procesar preguntas, envíos y corrección en el servidor. La respuesta del cliente solo puede incluir marcadores de selección o entradas, no reglas de corrección.

## Integración con el Proyecto

- Requiere que los formularios de examen no transmitan información de correcta/incorreta más allá del resultado final.
- Implica políticas de RLS en las tablas de resultados y evaluación.
- Debe interoperar con las capacidades de progresión verificable.

## Decisiones de Diseño

- Implementar Edge Functions para grading y evaluación crítica.
- Separar el flujo de evaluación de la experiencia de contenido.
- Crear alertas para posibles intentos de fraude o manipulación de cliente.

## Referencias y Fuentes

- diana-lms-escolar constitution
- diana-lms-escolar initiative spec

## Siguiente Paso

Crear el esquema de endpoints de evaluación y definir políticas RLS en la migración inicial.
