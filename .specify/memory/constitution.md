# LMS Escolar Constitution

## Core Principles

### 1. Primacía de la Constitución

La Constitución del proyecto LMS Escolar es la fuente de verdad primaria y superior.
Ninguna SPEC, ticket, agente, skill o implementación puede contradecirla sin una enmienda constitucional explícita y documentada.

### 2. Propósito Estratégico

El proyecto desarrolla una plataforma educativa web tipo LMS como Progressive Web App para instituciones escolares, que potencie el aprendizaje humano mediante:

- Gestión estructurada de cursos, módulos y lecciones
- Integración de contenido externo sin costo de hosting
- Evaluaciones con grading seguro en servidor
- Gamificación real con XP, badges, trofeos y certificados verificables
- Tutoría socrática asistida por Inteligencia Artificial
- Rutas de aprendizaje estructuradas con prerrequisitos y progresión

El sistema no reemplaza al instructor; lo amplifica.

### 3. Objetivo Constitucional

Construir un LMS escolar como PWA que:

- organice cursos → módulos → lecciones con jerarquía institucional
- permita a instructores crear, publicar y gestionar contenido
- garantice que el alumno progrese de forma trazable y con prerrequisitos respetados
- proteja la integridad de las evaluaciones con grading siempre en servidor
- emita certificados verificables públicamente
- integre tutor IA socrático sin exponer claves al cliente
- sea instalable y funcione offline en modo básico
- opere con costo cercano a cero para 50–100 usuarios

### 4. Modelo Centrado en el Aprendizaje Humano

El sistema adopta un modelo constitucional centrado en el humano:

- El alumno decide su ritmo, pero la progresión respeta los prerrequisitos configurados.
- El instructor define el contenido; el sistema lo organiza y rastrea.
- No existe promoción automática sin superar evaluaciones configuradas.
- No existe acceso a contenido sin cumplir prerrequisitos establecidos.
- La IA nunca reemplaza la evaluación humana ni da respuestas directas de exámenes.

### 5. Arquitectura por Features Desacopladas

El sistema se compone de features independientes, donde cada feature:

- representa un dominio funcional completo
- es desacoplada funcional y técnicamente
- puede desarrollarse, probarse y desplegarse de forma relativamente independiente

Features constitucionales:

- auth
- courses
- lessons
- evaluations
- gamification
- ai-chat
- admin
- super-admin
- moderation
- profile
- notifications

### 6. Rol de la Inteligencia Artificial

La IA es un feature de apoyo pedagógico y no el núcleo del sistema.

- Actúa como tutor socrático: guía con preguntas y no da respuestas directas.
- Genera quizzes, resúmenes y recomendaciones de aprendizaje.
- Nunca responde directamente a respuestas de evaluaciones activas.
- Nunca se llama desde el cliente; toda llamada pasa por Edge Function con JWT verificado.
- Su API key nunca aparece en el bundle del navegador.
- No reemplaza la lógica determinística de grading, prerrequisitos o progreso.

El kill-switch de IA durante intentos de evaluación activos es innegociable.

### 7. Progresión Verificada

Un alumno solo puede avanzar cuando:

- ha cumplido los prerrequisitos del curso con el score mínimo configurado
- existe una inscripción activa
- la lección es accesible según `app.can_access_lesson()`
- en evaluaciones, el número de intentos no excede `max_attempts`

El progreso es trazable, auditable y reconstruible desde registros en `progress_tracking` y `evaluation_attempts`.

### 8. Roles del Sistema

Se definen cinco roles jerárquicos con responsabilidades precisas:

- `super_admin`: configura la plataforma global y gestiona admins
- `admin`: gestiona plataforma, usuarios y contenido
- `instructor`: crea y gestiona sus propios cursos
- `moderador`: revisa contenido y marca flags sin editar cursos
- `alumno`: consume cursos, progresa y participa en evaluaciones

Reglas constitucionales de roles:

- Solo `super_admin` puede promover a `admin`.
- El Edge Function `update-user-role` es el único camino para cambiar roles.
- Un usuario no puede autoasignarse un rol superior al propio.
- La jerarquía numérica determina permisos y accesos.

### 9. Alcance Constitucional de la Versión 1.0

Incluye:

- gestión completa de cursos, módulos y lecciones con contenido externo embebido
- cuatro tipos de contenido: video, pdf, pptx y web_note
- sistema de 5 roles con jerarquía institucional
- evaluaciones con builder, runner, grading seguro y control de intentos
- gamificación con XP, niveles, badges, trofeos, certificados y leaderboards
- prerrequisitos de cursos con detección de ciclos
- rutas de aprendizaje secuenciales y paralelas
- tutor IA socrático con streaming SSE y kill-switch en evaluaciones
- notificaciones realtime
- PWA instalable con soporte offline básico
- panel de moderación con cola de flags
- verificación pública de certificados

Excluye:

- auto-inscripción con pagos
- SSO/SAML institucional
- videoconferencia integrada
- auto-grading abierto por IA
- foro comunitario
- app móvil nativa
- multi-tenant

### 10. Principios de Ingeniería y Calidad

El proyecto se rige por principios no negociables:

- Spec-Driven Development obligatorio
- RLS activo en todas las tablas desde el primer migration
- Grading siempre en el servidor
- API keys secretas solo en Edge Functions
- Videos y PDFs grandes nunca en Supabase Storage
- Arquitectura modular por features
- Testing obligatorio con Vitest, RTL y Playwright
- Lighthouse PWA ≥ 90 en cada PR
- Evidencia funcional obligatoria antes de cerrar fases
- Seguridad estricta de credenciales y CSP en producción

### 11. Metodología de Ejecución

Se usa un flujo de 10 fases secuenciales con dependencias duras:

1. Setup
2. Auth & Users
3. Course & Content Core
4. Enrollment & Prerequisites
5. Evaluations
6. Gamification
7. AI Integration
8. Notifications & Realtime
9. PWA & Offline
10. QA & Launch

Saltarse fases o implementar sin spec bloquea el avance.

### 12. Stack Tecnológico Constitucional

Frontend obligatorio:

- Vite
- React
- TypeScript
- shadcn/ui + Tailwind CSS + Radix UI
- Zustand
- TanStack Query
- React Hook Form + Zod
- vite-plugin-pwa + Workbox

Backend obligatorio:

- Supabase
- PostgreSQL con schema `public` y `app`
- Supabase Edge Functions
- RLS en todas las tablas

Infraestructura:

- Vercel Pro
- pnpm
- GitHub Actions
- Sentry
- Resend + React Email
- Google Gemini 2.5 Flash

### 13. Estándar Constitucional de Documentación de Código

Todo código debe cumplir con:

- comentarios con prefijo `🎓LMS:` y emojis de contexto
- documentación en inglés y español

Esto aplica especialmente a Edge Functions, hooks públicos, RLS, grading y Gemini.

### 14. Integraciones de Contenido Externo

El sistema debe funcionar con proveedores obligatorios:

- YouTube
- Vimeo
- Google Drive
- Google Slides
- OneDrive / SharePoint
- Notion

La integración es manual sin OAuth; el instructor pega la URL y el sistema la parsea.

### 15. Gobierno Constitucional de Agentes de IA

Los agentes son roles documentados y no entidades autónomas.

Reglas obligatorias:

- declarar el skill activo
- mostrar cabecera de actividad
- dejar evidencia verificable
- respetar el estándar de comentarios
- no ejecutar trabajo fuera de fase asignada
- no generar código sin spec previa aprobada

El flujo operativo es:

Picoro → (Goku ∥ Krilin) → (Vegeta ∥ Bulma) → Aprobación

### 16. Seguridad — Principios No Negociables

- RLS en todas las tablas desde el primer migration
- `evaluation_options.is_correct` nunca llega al cliente
- Gemini API key nunca en el bundle
- Supabase service role key nunca en el cliente
- La jerarquía de roles se aplica en Edge Functions + RLS
- CSP en producción
- Signed URLs con TTL corto
- Rate limit en IA y kill-switch en evaluaciones
- Certificados verificables por RPC público
- PITR activado y backup nightly encriptado

### 17. Escalabilidad del Ecosistema

Los principios aplican a futuras expansiones: LMS empresariales, certificación profesional, IA Copilot pedagógica, PWA + Supabase.

### 18. Evolución y Enmiendas

Cualquier cambio que altere:

- el control humano sobre el aprendizaje
- el rol socrático de la IA
- la prohibición de auto-promoción sin evaluación
- la exposición de datos sensibles de menores

requiere enmienda constitucional explícita y documentada.

### 19. Declaración Final

Esta Constitución define qué es y qué no es la plataforma LMS escolar.
Toda SPEC, ticket, agente, skill o línea de código deberá respetar, reflejar y reforzar esta Constitución.

## Governance

La Constitución supersede todas las demás prácticas del proyecto.

- Las enmiendas requieren documentación explícita.
- Todos los PRs y revisiones deben verificar cumplimiento constitucional.
- Las violaciones a la Constitución bloquean el avance de tickets y fases.
- El blueprint técnico vive en `Investigacion.md`; esta Constitución define límites y principios.

**Version**: 1.0 | **Ratified**: 2026-05-01 | **Last Amended**: 2026-05-01


---

## Enmienda 001

**Fecha:** 2026-05-01
**Sección modificada:** 6. Alcance Constitucional v1.0
**Justificación:** Se evalúa incorporar auto-grading de respuestas abiertas por IA en v2. La constitución v1.0 lo excluye explícitamente.
**Impacto:** Afecta el módulo de evaluaciones y el rol socrático de la IA.
**Aprobación:** Rocío Vázquez Landaverde
