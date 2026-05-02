# Especificación: Especificación canónica de la iniciativa LMS Escolar

**Iniciativa**: 001-lms-escolar
**Proyecto**: diana-lms-escolar
**Versión**: 1.0
**Estado**: Draft
**Fuente**: `.drfic/diana-sdk/projects/diana-lms-escolar/lms-constitution.md` + `.drfic/diana-sdk/projects/diana-lms-escolar/governance/change-requests/001-lms-ucc.md`

## Objetivo

Definir la especificación funcional y no funcional para una plataforma LMS escolar como PWA que potencie el aprendizaje humano, garantice progresión trazable, proteja la integridad de las evaluaciones y entregue una experiencia instalable y offline básica.

## Alcance Funcional

- RF-001: Gestión de cursos, módulos y lecciones con soporte de jerarquía institucional (áreas, departamentos, carreras, especialidades).
- RF-002: Creación, publicación y gestión de contenido por instructores, incluyendo recursos externos embebidos (video, PDF, slides, notas web).
- RF-003: Motor de evaluaciones con constructor de preguntas, ejecución de exámenes y envío de resultados al servidor.
- RF-004: Grading seguro en servidor para todas las evaluaciones; el cliente no recibe lógica de corrección ni respuestas de evaluación.
- RF-005: Gamificación con XP, niveles, badges, trofeos, certificados verificables y leaderboards.
- RF-006: Tutoría IA socrática con streaming SSE medido por Edge Function y sin exposición de API keys en el cliente.
- RF-007: Rutas de aprendizaje con prerequisitos y progresión condicionada.
- RF-008: Roles y permisos definidos (`super_admin`, `admin`, `instructor`, `moderador`, `alumno`) con jerarquía clara y actualización segura mediante Edge Function.
- RF-009: Panel de moderación para revisión de contenido y flags.
- RF-010: Mecanismo de verificación pública de certificados emitidos.

## Alcance No Funcional

- RNF-001: La aplicación debe ser una PWA instalable con soporte offline básico para shell, catálogo y lecciones visitadas.
- RNF-002: Todas las tablas deben tener Row Level Security (RLS) activado desde la primera migración.
- RNF-003: La IA debe ejecutarse exclusivamente desde Edge Functions; ninguna API key de Gemini o Supabase service role debe exponerse en el bundle cliente.
- RNF-004: La plataforma debe ser responsive y mantener un costo cercano a cero para 50–100 usuarios iniciales.
- RNF-005: Lighthouse PWA debe alcanzar al menos 90 en performance en cada release.
- RNF-006: Los videos y PDFs grandes no deben almacenarse en Supabase Storage; siempre usar embeds externos para costo eficiente.
- RNF-007: El sistema debe respetar políticas de seguridad estrictas de credenciales y Content Security Policy en producción.

## Restricciones

- SR-001: No se permite promoción automática de alumnos sin superar evaluaciones configuradas.
- SR-002: No se permite acceso a contenido sin haber cumplido prerequisitos establecidos.
- SR-003: La IA no debe dar respuestas directas de exámenes activos.
- SR-004: El kill-switch de IA en intentos de evaluación activos es obligatorio.
- SR-005: El cambio de roles solo puede realizarse mediante la Edge Function `update-user-role`.
- SR-006: Ninguna decisión relevante puede contradecir esta especificación sin un cambio documentado en la constitución.

## Supuestos

- El backend se implementará sobre Supabase con PostgreSQL, RLS y Edge Functions.
- El frontend se desarrollará con React, TypeScript, Vite y PWA compatible.
- La IA se integra con Google Gemini 2.5 Flash desde funciones Edge.
- El proyecto inicial está destinado a una institución escolar con 50–100 usuarios.
- El flujo de content embedding incluirá YouTube/Vimeo para video y enlaces externos para PDF/Slides.

## Criterios de Éxito

- CE-001: El sistema permite al instructor crear y gestionar cursos, módulos y lecciones.
- CE-002: Las evaluaciones se ejecutan y califican en el servidor sin filtrar respuestas al cliente.
- CE-003: La gamificación entrega XP, badges y certificados verificables.
- CE-004: El tutor IA socrático funciona por streaming SSE y no expone claves de API en el cliente.
- CE-005: La versión base es instalable como PWA y soporta navegación offline básica.
- CE-006: Se valida la jerarquía de roles y la política de cambio de roles de solo Edge Function.
- CE-007: Se mantiene trazabilidad de cada requisito con la constitución y el UCC origen.

## Trazabilidad

- Principios constitucionales reflejados:
  - Human-centered learning
  - Arquitectura por features desacopladas
  - IA como asistente socrático, no autoridad
  - Progresión verificada y prerequisitos obligatorios
  - Roles jerárquicos con cambios seguros
  - Quality gate: Spec-driven development, RLS, PWA, seguridad de credenciales
- UCC de origen: `001-lms-ucc.md`
- Constitución base: `lms-constitution.md`

## Gaps detectados

- No existe `meta.md` en la iniciativa como contexto adicional.
- No se ha definido aún una spec operativa en `specs/` para validar coherencia cruzada.
- No hay un documento de skills/knowledge completo en `knowledge/indexes/` aún.
