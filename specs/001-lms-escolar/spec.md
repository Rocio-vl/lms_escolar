# Feature Specification: Especificación canónica de la iniciativa LMS Escolar

**Feature Branch**: `001-lms-escolar`
**Created**: 2026-05-01
**Status**: Draft
**Input**: Canonical initiative specification source: `.drfic/diana-sdk/projects/diana-lms-escolar/initiatives/001-lms-escolar/001-lms-spec.md`

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Canonical specification validation (Priority: P1)

Esta especificación canónica define los requisitos, el alcance y los criterios de éxito de la iniciativa LMS Escolar. No incluye narrativas de usuario detalladas en la fuente original; por ello se conserva la estructura SpecKit y se documenta la ausencia de escenarios específicos.

**Why this priority**: Esta sección preserva la autoridad del documento original y permite que el contenido se utilice como referencia fundacional dentro del flujo SpecKit.

**Independent Test**: Verificar que los requisitos funcionales y no funcionales se reflejan exactamente en la especificación y que los criterios de éxito están documentados.

**Acceptance Scenarios**:

1. **Given** que existe una especificación canónica para la iniciativa LMS Escolar, **when** se evalúa esta especificación dentro del proceso SpecKit, **then** se reconoce como la definición fundacional del sistema.
2. **Given** que un revisor necesita validar la cobertura del proyecto, **when** compara los requisitos y criterios de esta especificación con la constitución y el UCC, **then** puede determinar que la especificación es consistente con las fuentes canónicas.

---

### Edge Cases

- No se proporcionaron casos límite explícitos en la fuente canónica original.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: El sistema debe permitir la gestión de cursos, módulos y lecciones con soporte de jerarquía institucional (áreas, departamentos, carreras, especialidades).
- **FR-002**: El sistema debe permitir la creación, publicación y gestión de contenido por instructores, incluyendo recursos externos embebidos (video, PDF, slides, notas web).
- **FR-003**: El sistema debe ofrecer un motor de evaluaciones con constructor de preguntas, ejecución de exámenes y envío de resultados al servidor.
- **FR-004**: El sistema debe garantizar grading seguro en servidor para todas las evaluaciones, sin exponer al cliente la lógica de corrección ni las respuestas de evaluación.
- **FR-005**: El sistema debe proporcionar gamificación con XP, niveles, badges, trofeos, certificados verificables y leaderboards.
- **FR-006**: El sistema debe ofrecer tutoría IA socrática con streaming SSE gestionado por Edge Function y sin exponer API keys en el cliente.
- **FR-007**: El sistema debe soportar rutas de aprendizaje con prerrequisitos y progresión condicionada.
- **FR-008**: El sistema debe definir roles y permisos claros (`super_admin`, `admin`, `instructor`, `moderador`, `alumno`) con jerarquía y actualización segura mediante Edge Function.
- **FR-009**: El sistema debe incluir un panel de moderación para revisión de contenido y flags.
- **FR-010**: El sistema debe incluir un mecanismo de verificación pública de certificados emitidos.

### Non-functional Requirements

- **RNF-001**: La aplicación debe ser una PWA instalable con soporte offline básico para shell, catálogo y lecciones visitadas.
- **RNF-002**: Todas las tablas deben tener Row Level Security (RLS) activado desde la primera migración.
- **RNF-003**: La IA debe ejecutarse exclusivamente desde Edge Functions; ninguna API key de Gemini o Supabase service role debe exponerse en el bundle cliente.
- **RNF-004**: La plataforma debe ser responsive y mantener un costo cercano a cero para 50–100 usuarios iniciales.
- **RNF-005**: Lighthouse PWA debe alcanzar al menos 90 en performance en cada release.
- **RNF-006**: Los videos y PDFs grandes no deben almacenarse en Supabase Storage; siempre usar embeds externos para costo eficiente.
- **RNF-007**: El sistema debe respetar políticas de seguridad estrictas de credenciales y Content Security Policy en producción.

### Constraints

- **SR-001**: No se permite promoción automática de alumnos sin superar evaluaciones configuradas.
- **SR-002**: No se permite acceso a contenido sin haber cumplido prerrequisitos establecidos.
- **SR-003**: La IA no debe dar respuestas directas de exámenes activos.
- **SR-004**: El kill-switch de IA en intentos de evaluación activos es obligatorio.
- **SR-005**: El cambio de roles solo puede realizarse mediante la Edge Function `update-user-role`.
- **SR-006**: Ninguna decisión relevante puede contradecir esta especificación sin un cambio documentado en la constitución.

### Key Entities

- **Curso**: Representa un curso académico estructurado con módulos y lecciones.
- **Módulo**: Representa una unidad de contenido dentro de un curso.
- **Lección**: Representa un elemento formativo con seguimiento de progreso.
- **Evaluación**: Representa un examen o conjunto de preguntas con grading seguro en servidor.
- **Certificado**: Representa un comprobante verificable emitido al completar criterios de aprendizaje.
- **Usuario**: Representa a un actor del sistema con rol jerárquico.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: El sistema permite al instructor crear y gestionar cursos, módulos y lecciones.
- **SC-002**: Las evaluaciones se ejecutan y califican en el servidor sin filtrar respuestas al cliente.
- **SC-003**: La gamificación entrega XP, badges y certificados verificables.
- **SC-004**: El tutor IA socrático funciona por streaming SSE y no expone claves de API en el cliente.
- **SC-005**: La versión base es instalable como PWA y soporta navegación offline básica.
- **SC-006**: Se valida la jerarquía de roles y la política de cambio de roles de solo Edge Function.
- **SC-007**: Se mantiene trazabilidad de cada requisito con la constitución y el UCC origen.

## Assumptions

- El backend se implementará sobre Supabase con PostgreSQL, RLS y Edge Functions.
- El frontend se desarrollará con React, TypeScript, Vite y PWA compatible.
- La IA se integra con Google Gemini 2.5 Flash desde funciones Edge.
- El proyecto inicial está destinado a una institución escolar con 50–100 usuarios.
- El flujo de content embedding incluirá YouTube/Vimeo para video y enlaces externos para PDF/Slides.
