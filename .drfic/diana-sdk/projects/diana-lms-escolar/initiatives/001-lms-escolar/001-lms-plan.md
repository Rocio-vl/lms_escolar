# Plan Técnico: LMS Escolar — Iniciativa 001-lms-escolar

**Iniciativa**: 001-lms-escolar
**Proyecto**: diana-lms-escolar
**Scope**: project
**Versión**: 1.0
**Estado**: Draft

## Fuentes Oficiales

- Constitución canónica: `../lms-constitution.md`
- Spec canónica: `001-lms-spec.md`
- UCC origen: `../../governance/change-requests/001-lms-ucc.md`
- Ticket relacionado: `../../governance/tickets/001-lms-tkt.md`
- Skills manifest: `../../knowledge/indexes/skills-manifest.yaml`
- Agent skill matrix: `../../knowledge/indexes/agent-skill-matrix.yaml`
- SDD engine matrix: `../../knowledge/indexes/sdd-engine-matrix.yaml`
- Project knowledge: `../../knowledge/indexes/master-index.md`
- Cross-project knowledge: `../../../knowledge/indexes/master-index.md`

## Objetivo del Plan

Entregar una ruta técnica concreta para construir la primera versión del LMS Escolar como PWA, asegurando:

- Progresión trazable y prerequisitos entre cursos, módulos y lecciones.
- Evaluaciones seguras con grading exclusivo en servidor.
- Tutoría IA socrática administrada desde Edge Functions.
- PWA instalable y soporte offline básico.
- Roles y gobernanza seguros con cambio de permisos solo por Edge Function.
- Gamificación y certificados verificables.

## Alcance del Plan

Incluye:

- Auth & roles
- Gestión de cursos, módulos y lecciones
- Evaluaciones y grading seguro
- IA tutor socrático
- PWA e infraestructura offline
- Gamificación y certificados verificables
- Moderación y observabilidad mínima

No incluye en esta fase inicial:

- Pagos y pasarela de cobros
- SSO/SAML institucional
- Videoconferencia integrada
- Foro comunitario
- Multi-tenant institucional

## Enfoque Arquitectónico

### 1. Capas principales

- Frontend PWA React + TypeScript + Vite
- API / backend ligero en Supabase Edge Functions
- Base de datos Supabase PostgreSQL con RLS estricto
- Storage externo para embeds de video/PDF/Slides
- IA en backend con Google Gemini 2.5 Flash
- Service worker + manifest para instalación y offline

### 2. Dominio y módulos

- `auth` / usuarios / roles
- `courses` / catálogo y estructura educativa
- `lessons` / reproductor y tracking de progreso
- `evaluations` / builder, runner, grading
- `gamification` / XP, badges, certificados
- `ai-chat` / tutor socrático
- `moderation` / flags y revisión
- `notifications` / eventos y alertas

### 3. Integración de seguridad

- RLS en todas las tablas desde la primera migración.
- Grading exclusivamente en servidor; ningún `is_correct` o lógica de puntuación llega al cliente.
- API keys de Gemini y service role solo en Edge Functions.
- Cambio de roles solamente a través de `update-user-role`.
- CSP estricta para producción.

## Fases del Plan

### Fase 0: Setup y fundamentos

- Configurar repositorio, CI, lint, typecheck y entorno de desarrollo.
- Provisionar Supabase y Vercel.
- Crear esquema inicial de usuarios, roles, cursos, lecciones y evaluaciones.
- Configurar `pnpm`, Vite y PWA baseline.
- Validar que el plan de despliegue es reproducible.

### Fase 1: Auth, usuarios y roles

- Implementar auth con email/password y Google OAuth.
- Modelo de roles: `super_admin`, `admin`, `instructor`, `moderador`, `alumno`.
- Implementar RLS y Edge Function `update-user-role`.
- Crear dashboard básico de administración de usuarios.

### Fase 2: Curso y contenido central

- CRUD de cursos, módulos y lecciones.
- Soporte de contenido embebido externo (video, PDF, slides, web notes).
- Estructura jerárquica por áreas, departamentos, carreras y especialidades.
- Experiencia de instructor para authoring y publicación.

### Fase 3: Progresión y prerequisitos

- Modelo de rutas de aprendizaje y prerrequisitos.
- Validación de acceso a lecciones mediante `app.can_access_lesson()`.
- Registro de progreso en `progress_tracking`.
- Soporte de rutas lineales y ramificadas.

### Fase 4: Evaluaciones seguras

- Constructor de evaluaciones y preguntas.
- Ejecución de evaluaciones con envío de resultados a backend.
- Grading server-side y reporte de resultados.
- Kill-switch de IA para evaluaciones activas.

### Fase 5: Gamificación y certificados

- Implementación de XP, badges y trofeos.
- Generación de certificados verificables.
- Leaderboards básicos.

### Fase 6: IA Tutor Socrático

- Integración con Google Gemini desde Edge Functions.
- Streaming SSE para tutoría en tiempo real.
- Reglas para no proporcionar respuestas directas en exámenes.

### Fase 7: PWA y offline

- Configurar manifest y service worker.
- Cachear shell e información de lecciones visitadas.
- Implementar experiencias de offline y error de conectividad.

### Fase 8: Moderación y observabilidad

- Panel de flags y revisión de contenido.
- Registro de eventos clave y métricas básicas.
- Logs de auditoría para cambios de rol y evaluaciones.

### Fase 9: QA y lanzamiento

- Pruebas unitarias y de integración.
- Playwright E2E para flujos críticos.
- Lighthouse PWA ≥ 90 en performance.
- Revisión de seguridad y despliegue inicial.

## Mapeo de Skills Requeridas para `speckit.plan`

### Skills necesarias

- `001-lms-learning-paths`
- `003-lms-ai-socratic-tutor`
- `005-lms-role-permissions-governance`
- `006-lms-pwa-offline-experience`

### Skills adicionales de soporte

- `002-lms-evaluation-security`
- `004-lms-course-content-management`
- `007-lms-gamification-certificates`

### Agentes principales

- `plan-builder`
- `constitution-architect`
- `knowledge-engineer`

## Riesgos Técnicos Clave

- `R1`: Exposición de credenciales IA o service role.
  - Mitigación: ejecutar IA solo desde Edge Functions y proteger claves.
- `R2`: Fuga de lógica de grading al cliente.
  - Mitigación: todo grading se realiza en backend.
- `R3`: Acceso prematuro a contenido por prerequisitos mal definidos.
  - Mitigación: bloqueos de acceso con validación en backend.
- `R4`: PWA que no funciona offline.
  - Mitigación: pruebas E2E con modo offline y cache de shell.
- `R5`: Falta de especificación operativa clara.
  - Mitigación: usar la constitución y la spec canónica; documentar gaps.

## Criterios de Validación Técnica

- CV-001: El plan cubre todos los RF y RNF de la spec canónica.
- CV-002: La arquitectura propone Supabase + Edge Functions + PWA.
- CV-003: Las fases están ordenadas con dependencias claras.
- CV-004: La seguridad de IA y evaluación está explícitamente tratada.
- CV-005: El plan es compatible con `/speckit.plan` y la matriz de skills.

## Gaps Identificados

- No existe `meta.md` en la iniciativa para contexto adicional. Recomendado: crear `meta.md`.
- No se ha definido aún una spec operativa en `specs/` para validación cruzada.
- Las fuentes `specs/001-plataforma-inversiones-ia/spec.md` y el índice operativo no están disponibles.
- No se ha documentado un roadmap de tareas granulares (Speckit puede generar esto después).

## Acciones Recomendadas

- Crear `meta.md` en la iniciativa con contexto de usuario y alcance.
- Si se desea, ejecutar `/speckit.plan` para descomponer este plan en tareas.
- Ejecutar `/diana.skills action="validate" project="diana-lms-escolar"` para confirmar consistencia de skills.
- Ejecutar `/diana.knowledge scope="project" project="diana-lms-escolar"` si se necesita más contexto en áreas aún inmaduras.
