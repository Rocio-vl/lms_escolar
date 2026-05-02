# Skills Traceability

## Proyecto
- diana-lms-escolar

## Fuentes principales
- Constitución: `../lms-constitution.md`
- Especificación: `../initiatives/001-lms-escolar/001-lms-spec.md`
- UCC origen: `../governance/change-requests/001-lms-ucc.md`

## Skills generadas
- `001-lms-learning-paths` — fuente: constitución + spec. Cobertura: progresión verificada, prerequisitos, rutas de aprendizaje.
- `002-lms-evaluation-security` — fuente: constitución + spec. Cobertura: grading seguro, server-side evaluation, kill-switch de IA.
- `003-lms-ai-socratic-tutor` — fuente: constitución + spec. Cobertura: tutor IA como asistente, streaming SSE, seguridad de API keys.
- `004-lms-course-content-management` — fuente: constitución + spec. Cobertura: cursos, módulos, lecciones y embeddings externos.
- `005-lms-role-permissions-governance` — fuente: constitución + spec. Cobertura: roles jerárquicos y cambio seguro de permisos.
- `006-lms-pwa-offline-experience` — fuente: constitución + spec. Cobertura: requerimientos PWA y soporte offline básico.
- `007-lms-gamification-certificates` — fuente: constitución + spec. Cobertura: gamificación, certificados verificables y leaderboards.

## Gaps detectados
- Falta un `meta.md` de iniciativa para contexto adicional.
- No existen aún índices de conocimiento completos en `knowledge/indexes/` más allá del manifest y la matriz.
- No existe spec operativa en `specs/` para validación cruzada adicional.

## Observaciones
- Todos los IDs siguen la convención `<NNN>-lms-<skill-name>`.
- No se encontraron habilidades compartidas existentes en SDK para reutilizar; esta generación se hizo como capa de proyecto.
