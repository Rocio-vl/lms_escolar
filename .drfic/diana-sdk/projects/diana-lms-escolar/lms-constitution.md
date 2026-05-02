# 🎓 CONSTITUCIÓN CANÓNICA DEL PROYECTO
## diana-lms-escolar — alias `lms`

Fuente primaria: `temporal\Constitucion_LMS.md`
Modo de input: `authoritative`
Plantilla base: `.drfic/diana-sdk/sdk/diana/templates/constitution.md`

---

# 🎓 CONSTITUCIÓN DEL PROYECTO
## Plataforma LMS Escolar — Progressive Web App Asistida por Inteligencia Artificial

---

## 0. Naturaleza del Documento (Autoridad Constitucional)

Este documento constituye la **fuente de verdad primaria y superior** del proyecto LMS escolar.

Define los **principios inmutables**, **límites**, **reglas no negociables**, **gobierno de agentes**, **estándares técnicos mínimos** y **criterios rectores** bajo los cuales deberán alinearse **todas las especificaciones, tickets, agentes, skills, decisiones técnicas y código generado**.

Ninguna SPEC, ticket, agente o implementación podrá **contradecir esta Constitución** sin una **enmienda constitucional explícita y documentada**.

El blueprint técnico detallado (SQL, TypeScript, configuración) vive en `Investigacion.md`. Esta Constitución define el **por qué y los límites**; la investigación define el **cómo**.

---

## 1. Propósito Estratégico

Diseñar, construir y evolucionar una **plataforma educativa web tipo LMS (Learning Management System)** como Progressive Web App, orientada a **instituciones escolares**, que **potencie el aprendizaje humano** mediante:

- Gestión estructurada de cursos, módulos y lecciones
- Integración de contenido externo (video, PDF, slides, notas web) sin costo de hosting
- Evaluaciones con grading seguro del lado servidor
- Gamificación real (XP, badges, trofeos, certificados verificables)
- Tutoría socrática asistida por Inteligencia Artificial (Google Gemini 2.5 Flash)
- Rutas de aprendizaje estructuradas con prerrequisitos y progresión

La plataforma **no busca reemplazar al instructor**, sino **amplificar su impacto, trazabilidad y alcance** dentro de la institución.

---

## 2. Objetivo Constitucional

Desarrollar un **LMS escolar como PWA** que:

- Organice el conocimiento en **cursos → módulos → lecciones** con jerarquía institucional (áreas, departamentos, carreras, especialidades)
- Permita a los instructores **crear, publicar y gestionar** su propio contenido
- Garantice que los alumnos **progresen de forma trazable** y con **prerequisitos respetados**
- Proteja la **integridad de las evaluaciones** (grading siempre en el servidor, respuestas nunca al cliente)
- Emita **certificados y diplomas verificables públicamente**
- Integre un **tutor IA socrático** sin exponer claves de API al cliente
- Sea **instalable, funcione offline** en modo básico y sea responsive
- Opere con **costo cercano a cero** para el volumen inicial de 50–100 usuarios

Este objetivo es **independiente de variaciones de UI**, pero **sujeto a los estándares mínimos definidos en esta Constitución**.

---

## 3. Filosofía Fundamental del Sistema

### 3.1 Modelo Centrado en el Aprendizaje Humano

El sistema adopta por definición constitucional un modelo **centrado en el humano**:

- ✅ El alumno decide su ritmo, pero la progresión respeta los prerequisitos configurados
- ✅ El instructor define el contenido; el sistema lo organiza y rastrea
- ❌ No existe promoción automática sin superar evaluaciones configuradas
- ❌ No existe acceso a contenido sin cumplir los prerequisitos establecidos
- ❌ La IA nunca reemplaza la evaluación humana ni da respuestas directas de exámenes

---

### 3.2 Arquitectura por Features Desacopladas (Vertical Slice)

El sistema se compone de **features independientes**, donde cada feature:

- Representa un **dominio funcional** completo (auth, courses, lessons, evaluations, gamification, ai-chat, moderation…)
- Es **desacoplada funcional y técnicamente** (components, hooks, services, store, api, types propios)
- Puede desarrollarse, probarse y desplegarse de forma **relativamente independiente**

Features constitucionales del sistema:

- `auth` — autenticación y sesión (email/password + Google OAuth)
- `courses` — catálogo, creación y gestión de cursos
- `lessons` — reproductor de lecciones con tracking de progreso
- `evaluations` — builder y runner de evaluaciones con grading seguro
- `gamification` — XP, niveles, badges, trofeos, certificados, leaderboards
- `ai-chat` — tutor socrático con streaming SSE (proxy Edge Function)
- `admin` — panel de administración scoped por unidad organizativa
- `super-admin` — configuración global, branding, planes, gestión de admins
- `moderation` — cola de revisión de contenido para moderadores
- `profile` — perfil del usuario, avatar, estadísticas
- `notifications` — sistema de notificaciones realtime

---

### 3.3 Rol de la Inteligencia Artificial

La IA (Google Gemini 2.5 Flash):

- ✅ Es un **feature adicional de apoyo pedagógico**, no el núcleo del sistema
- ✅ Actúa como **tutor socrático**: guía con preguntas, no da respuestas directas
- ✅ Genera quizzes, resúmenes y recomendaciones de aprendizaje
- ❌ **Nunca responde directamente las respuestas de una evaluación activa**
- ❌ **Nunca se llama desde el cliente** — toda llamada pasa por Edge Function con JWT verificado
- ❌ Su API key **jamás aparece en el bundle del navegador**
- ❌ No reemplaza la lógica determinística (grading, prerequisitos, progreso)

El kill-switch de IA durante intentos de evaluación activos es **no negociable**.

---

## 4. Principio de Progresión Verificada

Un alumno solo puede avanzar cuando:

- Ha **cumplido los prerequisitos del curso** con el score mínimo configurado
- Existe una **inscripción activa** (`enrollment.status = 'active'`)
- La **lección es accesible** según `app.can_access_lesson()` (combina inscripción + prerequisitos)
- En evaluaciones: el **número de intentos no excede `max_attempts`**

No existen atajos. El progreso es **trazable, auditable y reconstruible** en todo momento a partir de los registros en `progress_tracking` y `evaluation_attempts`.

---

## 5. Roles de los Actores del Sistema

El sistema define **cinco roles jerárquicos** con responsabilidades precisas y sin solapamiento ambiguo:

| Rol | Jerarquía | Responsabilidad |
|---|---|---|
| `super_admin` | 5 (máximo) | Configura la plataforma global: branding, planes, permisos, gestión de admins |
| `admin` | 4 | Gestiona toda la plataforma (usuarios, contenido, configuración); puede estar scopeado a una o varias unidades organizativas (área, departamento, carrera, especialidad) |
| `instructor` | 3 | Crea y gestiona sus propios cursos; un curso puede tener múltiples instructores (un `owner` + N `collaborator`) |
| `moderador` | 3 | Revisa contenido, marca flags, apoya al instructor; **sin permisos de edición** sobre cursos |
| `alumno` | 1 (mínimo) | Consume cursos, progresa, participa en evaluaciones y gamificación |

**Reglas constitucionales de roles:**
- Solo `super_admin` puede promover a `admin`.
- El Edge Function `update-user-role` es el **único camino** para cambiar roles; no existe mutación directa por cliente.
- Un usuario **no puede autoasignarse un rol superior** al propio (enforced en RLS + Edge Function).
- La jerarquía numérica (super_admin=5, admin=4, instructor=moderador=3, alumno=1) determina todos los permisos.

---

## 6. Alcance Constitucional de la Versión 1.0

### Incluye

- Gestión completa de cursos, módulos y lecciones con contenido externo embebido
- Cuatro tipos de contenido: `video` (YouTube/Vimeo), `pdf` (Drive/Supabase), `pptx` (Slides/OneDrive), `web_note` (Notion/URL)
- Sistema de 5 roles con jerarquía institucional por unidades organizativas
- Evaluaciones con builder, runner, grading seguro y control de intentos
- Gamificación completa: XP, 30 niveles, 24 badges, 7 trofeos, certificados PDF verificables, diplomas, leaderboards
- Prerequisitos de cursos con detección de ciclos
- Rutas de aprendizaje secuenciales/paralelas
- Tutor IA socrático con streaming SSE, historial de conversación y kill-switch en evaluaciones
- Notificaciones realtime (Supabase Realtime)
- PWA instalable con soporte offline básico (shell + catálogo + lecciones visitadas)
- Panel de moderación con cola de flags
- Verificación pública de certificados (`/certificates/:code`)

### Excluye (diferidos a versiones futuras)

- Auto-inscripción con pago (pasarela de pagos)
- SSO/SAML institucional (diferido a venta institucional)
- Videoconferencia integrada (Zoom/Meet embed es v2)
- Auto-grading de respuestas abiertas por IA (v2)
- Foro/comunidad entre alumnos (v2)
- App móvil nativa (la PWA cubre el caso inicial)
- Multi-tenant (múltiples instituciones en un deployment) (v3)

---

## 7. Principios de Ingeniería y Calidad

El proyecto se rige por los siguientes principios no negociables:

- **Spec-Driven Development** como metodología base — no se implementa sin especificación previa
- **RLS activo en todas las tablas desde el primer migration** — no existe tabla sin política de acceso
- **Grading siempre en el servidor** — `evaluation_options.is_correct` nunca llega al cliente vía SELECT
- **API keys secretas solo en Edge Functions** — Gemini, Supabase service role y Resend nunca en el bundle
- **Videos y PDFs grandes nunca en Supabase Storage** — embeds externos para costo cero
- Arquitectura modular por features (vertical slice)
- Testing obligatorio: Vitest + RTL para lógica, Playwright para 10 flows críticos E2E
- Lighthouse PWA ≥ 90 performance, 100 PWA en cada PR (medido por GitHub Action)
- Evidencia funcional obligatoria antes de cerrar una fase
- Seguridad estricta de credenciales y Content Security Policy en producción

---

## 8. Metodología de Ejecución

El proyecto se rige por **10 fases de implementación secuenciales** con dependencias duras:

| Fase | Nombre | Duración estimada |
|---|---|---|
| 0 | Setup (repo, CI, Supabase, Vercel, lint, auth shell) | 1–2 sem |
| 1 | Auth & Users (email + Google OAuth, roles, profiles) | 1–2 sem |
| 2 | Course & Content Core (CRUD, 4 viewers, player shell) | 3–4 sem |
| 3 | Enrollment & Prerequisites (progreso, prereqs, paths) | 2–3 sem |
| 4 | Evaluations (builder, runner, grading seguro) | 2 sem |
| 5 | Gamification (XP, badges, trofeos, certificados, ranking) | 2 sem |
| 6 | AI Integration (chat SSE, summarize, quiz gen, kill-switch) | 1–2 sem |
| 7 | Notifications & Realtime | 1 sem |
| 8 | PWA & Offline (Workbox, manifest, install prompt, sync) | 1 sem |
| 9 | Admin Panel (DAU, users, moderation, feature flags) | 1–2 sem |
| 10 | QA & Launch (E2E, Lighthouse, Security Advisor, beta) | 1–2 sem |

**Dependencias duras:** F2 requiere F1; F3 requiere F2; F4 requiere F3; F5 requiere F3+F4; F6 puede paralelizar con F4–F5; F8 paralela desde F2.

**Total estimado:** 17–22 semanas-persona (4.5–5.5 meses con 1 dev; 2.5–3 meses con 2 devs).

Esta metodología **no es opcional**. Saltarse fases o implementar sin spec genera deuda técnica no recuperable.

---

## 9. Stack Tecnológico Constitucional

### 9.1 Frontend — Stack Base Obligatorio

La plataforma web (PWA) deberá construirse **obligatoriamente** sobre el siguiente stack base:

- **Vite** como bundler y entorno de desarrollo
- **React** como framework de UI
- **TypeScript** como lenguaje principal
- **shadcn/ui + Tailwind CSS + Radix UI** para componentes (código propio, a11y incluida)
- **Zustand** para estado cliente (sesión, UI flags, progreso offline)
- **TanStack Query v5** para estado servidor (cursos, perfil, notificaciones)
- **React Hook Form + Zod** para formularios (schemas compartidos cliente ↔ Edge Function)
- **vite-plugin-pwa + Workbox** para service worker y estrategias de caché
- Arquitectura vertical slice (feature-based)

### 9.2 Backend y Base de Datos — Stack Base Obligatorio

La capa de datos y lógica de negocio deberá implementarse **obligatoriamente** sobre:

- **Supabase** (PostgreSQL + RLS + Realtime + Storage + Edge Functions + Auth)
- **PostgreSQL** con schema `public` para datos y schema `app` para helpers `security definer`
- **Supabase Edge Functions** (Deno) para lógica de negocio sensible: grading, generación de certificados, tutor IA, actualización de roles
- **Row Level Security en todas las tablas** — no existe tabla sin RLS

El backend **no expone** service role key, Gemini API key ni Resend API key al cliente en ninguna circunstancia.

### 9.3 Infraestructura — Stack Base Obligatorio

- **Vercel Pro** como plataforma de hosting (Hobby prohíbe uso comercial)
- **pnpm** como package manager
- **GitHub Actions** para CI (lint + typecheck + test + Lighthouse en cada PR)
- **Sentry** (free tier) para error tracking y tracing
- **Resend + React Email** para emails transaccionales
- **Google Gemini 2.5 Flash** (SDK `@google/genai v1+`) para IA — solo en Edge Functions

---

## 10. Estándar Constitucional de Documentación de Código

Todo código generado para el proyecto, ya sea por humanos o por agentes de IA, deberá cumplir **obligatoriamente** con el siguiente estándar:

- ... [contenido pendiente de detalle en un documento asociado] ...

---

## Trazabilidad de Fuente

- Fuente primaria utilizada: `temporal\Constitucion_LMS.md`
- Input mode: `authoritative`
- Control de cambios: UCC/decision request deberá documentar cualquier modificación futura a esta Constitución
- Esta constitución respeta el contenido fuente con normalización estructural mínima y mantiene las intenciones originales del documento.
