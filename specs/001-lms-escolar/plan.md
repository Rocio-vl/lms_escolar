# Implementation Plan: LMS Escolar

**Branch**: `001-lms-escolar` | **Date**: 2026-05-01 | **Spec**: specs/001-lms-escolar/spec.md
**Input**: Canonical initiative spec from `.drfic/diana-sdk/projects/diana-lms-escolar/initiatives/001-lms-escolar/001-lms-spec.md`

## Summary

Construir la primera versión del LMS Escolar como una Progressive Web App con backend en Supabase y lógica sensible en Edge Functions. El plan prioriza:

- Auth segura y roles jerárquicos
- Gestión de cursos, módulos y lecciones
- Progresión y prerrequisitos
- Evaluaciones con grading seguro en servidor
- Gamificación con certificados verificables
- Tutor IA socrático sin exponer claves en el cliente
- Experiencia PWA instalable y offline básica

## Technical Context

**Language/Version**: TypeScript 5.x
**Primary Dependencies**: React, Vite, Supabase JS, Zustand, TanStack Query, Zod, React Hook Form, vite-plugin-pwa, @google/genai, Playwright, Vitest
**Storage**: PostgreSQL a través de Supabase, storage de objetos para assets privados, embeds externos para videos/PDF
**Testing**: Vitest + React Testing Library para lógica y componentes; Playwright para flujos E2E; Lighthouse para PWA
**Target Platform**: Web PWA sobre Vercel y Supabase; backend ligero en Supabase Edge Functions
**Project Type**: web-service / SPA / backend de infraestructura
**Performance Goals**: Lighthouse PWA ≥ 90; offline shell; sub-200ms navegación básica
**Constraints**: offline-capable shell y catálogo; RLS en todas las tablas; API keys secretas solo en Edge Functions; costo cercano a cero para 50–100 usuarios iniciales
**Scale/Scope**: MVP para 50–100 usuarios escolares, roles de plataforma, 1 app PWA, 10 features constitucionales

## Constitution Check

GATE: esta implementación debe alinearse con `.specify/memory/constitution.md` antes de Phase 0. En particular:

- RLS en todas las tablas desde la primera migración
- Grading seguro en servidor; ninguna lógica de corrección en el cliente
- IA solo desde Edge Functions, sin claves en bundle de cliente
- Kill-switch de IA en evaluaciones activas
- PWA instalable con soporte offline básico
- Roles y cambios de rol solo mediante Edge Function `update-user-role`

## Project Structure

### Documentation (this feature)

```text
specs/001-lms-escolar/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
└── tasks.md
```

### Source Code (repository root)

```text
frontend/
├── src/
│   ├── components/
│   ├── features/
│   │   ├── auth/
│   │   ├── courses/
│   │   ├── lessons/
│   │   ├── evaluations/
│   │   ├── gamification/
│   │   ├── ai-chat/
│   │   ├── moderation/
│   │   └── profile/
│   ├── hooks/
│   ├── lib/
│   ├── pages/
│   └── styles/
└── tests/

backend/
├── edge-functions/
│   ├── auth/
│   ├── grading/
│   ├── ai/
│   ├── roles/
│   └── certificates/
└── lib/

supabase/
├── migrations/
├── functions/
└── policies/
```

**Structure Decision**: Web application with frontend SPA y backend ligero en funciones Edge; Supabase sirve datos, auth y realtime.

## Complexity Tracking

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| Multi-tier auth/roles | Requiere seguridad y separación de permisos | Rol único no protege el control institucional ni el gobierno de agentes |
| Edge Functions para IA/grading | Necesita claves secretas y lógica sensible fuera del cliente | Cliente directo violaría la Constitución y la seguridad |

## Implementation Phases

### Phase 0: Foundation

- Establecer repositorio y CI con `pnpm`, lint y typecheck
- Crear esquema inicial de Supabase y primeras migraciones
- Configurar Vercel + Supabase + variables de entorno
- Inicializar PWA base con Vite y `vite-plugin-pwa`
- Validar creación de la primera feature branch y entorno de desarrollo

### Phase 1: Auth y roles

- Implementar auth con email/password y Google OAuth en Supabase
- Crear roles: `super_admin`, `admin`, `instructor`, `moderador`, `alumno`
- Implementar RLS y función Edge `update-user-role`
- Crear UI de login, registro y dashboard básico de perfil
- Validar políticas de acceso para cada rol

### Phase 2: Cursos y contenido

- Implementar CRUD de cursos, módulos y lecciones
- Soporte para embeds externos (video, PDF, slides, notas web)
- Crear experiencia básica de instructor para authoring
- Implementar catálogo con jerarquía institucional
- Registrar progreso de acceso y visitas

### Phase 3: Progresión y prerrequisitos

- Modelar prerrequisitos y rutas de aprendizaje
- Implementar `app.can_access_lesson()` en backend
- Registrar progreso en `progress_tracking`
- Validar acceso condicional a lecciones

### Phase 4: Evaluaciones seguras

- Construir motor de evaluaciones con preguntas y envíos
- Ejecutar grading en Supabase Edge Functions
- Asegurar que `is_correct` y lógica de corrección no se expongan al cliente
- Implementar control de intentos y reportes de resultados

### Phase 5: Gamificación y certificados

- Implementar XP, niveles, badges, trofeos y leaderboards
- Generar certificados verificables con código público
- Implementar verificación pública de certificados

### Phase 6: IA tutor socrático

- Integrar Google Gemini desde Edge Functions
- Implementar streaming SSE para tutoría
- Restringir respuestas directas en contexto de evaluaciones
- Añadir historial de conversación y kill-switch

### Phase 7: PWA y offline

- Configurar manifest, service worker y cache de shell
- Habilitar offline básico para catálogo y lecciones visitadas
- Probar experiencia con modo offline y errores de conectividad

### Phase 8: Moderación y observabilidad

- Implementar panel de flags y revisión de contenido
- Registrar eventos clave y métricas básicas
- Agregar logs de auditoría para cambios de roles y evaluaciones

### Phase 9: QA y lanzamiento

- Escribir tests unitarios y de integración críticos
- Crear flujos Playwright para E2E
- Ejecutar Lighthouse y validar PWA
- Preparar lanzamiento beta y revisión de seguridad

## Open Questions

- ¿Cuál es la prioridad inicial entre los roles de instructor y moderador?
- ¿Se requiere más de un proveedor de video externo en v1, o uno es suficiente?
- ¿Cuál es el nivel exacto de offline para lecciones visitadas: lectura completa o shell + metadata?

## Dependencies

- Supabase project and service role setup
- Google Gemini 2.5 Flash access
- Vercel deployment environment
- Content URLs for external media embebidos

## Follow-up

1. Generar `research.md` para validar la elección de stack y proveedores.
2. Generar `data-model.md` para capturar entidades, relaciones y validaciones.
3. Generar `quickstart.md` con los pasos de bootstrap para dev y despliegue.
4. Crear `tasks.md` luego de validar el plan y priorizar las fases.
