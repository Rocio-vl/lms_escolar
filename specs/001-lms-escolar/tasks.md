# Tasks: LMS Escolar

**Input**: Design documents from `/specs/001-lms-escolar/`
**Prerequisites**: plan.md, spec.md

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization, developer workflow, and base infrastructure.

- [ ] T001 [P] Create repository structure with `frontend/`, `backend/`, `supabase/`, and `specs/001-lms-escolar/`
- [ ] T002 [P] Initialize `pnpm` project and install frontend, backend, Supabase, and testing dependencies in `package.json`
- [ ] T003 [P] Configure Vite-based frontend scaffold in `frontend/` with React + TypeScript
- [ ] T004 [P] Configure `vite-plugin-pwa` and create `frontend/public/manifest.webmanifest`
- [ ] T005 [P] Create CI workflow in `.github/workflows/ci.yml` for lint, typecheck, and tests
- [ ] T006 [P] Create `.env.example` and `supabase/.env` sample environment configuration files
- [ ] T007 Create `supabase/migrations/000_init.sql` and `supabase/policies/README.md`
- [ ] T008 Create `backend/edge-functions/README.md` and initial Edge Function bootstrap files

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core backend, database, auth, security and base feature scaffolding.

- [ ] T009 Setup Supabase schema for users, roles, courses, modules, lessons, progress_tracking, evaluation_attempts, evaluation_options, gamification, certificates in `supabase/migrations/000_init.sql`
- [ ] T010 [P] Implement RLS policies in `supabase/policies/rules.sql` for users, courses, lessons, evaluations and progress
- [ ] T011 [P] Implement Supabase auth and role management model in `supabase/migrations/000_auth_roles.sql`
- [ ] T012 Create `backend/edge-functions/update-user-role/index.ts` with secure role update logic
- [ ] T013 Create `frontend/src/lib/supabaseClient.ts` for Supabase client configuration
- [ ] T014 Create `frontend/src/features/auth/` scaffold with login, register and profile page components
- [ ] T015 Create `frontend/src/features/settings/roles.ts` helper for role-based UI access
- [ ] T016 Create `frontend/src/features/content/content-url-parser.ts` for external embed detection
- [ ] T017 Create `backend/edge-functions/health-check/index.ts` for deployment validation

---

## Phase 3: User Story 1 - Canonical LMS MVP (Priority: P1)

**Goal**: Deliver the core LMS MVP aligned to the canonical spec with secure auth, course management, progression, evaluation, gamification, AI tutor, and PWA shell.

**Independent Test**: Validate the end-to-end MVP flow from login to course access, evaluation submission, secure grading, and certificate generation.

### Implementation for User Story 1

- [ ] T018 [US1] Implement auth flows in `frontend/src/features/auth/AuthPage.tsx` and `frontend/src/features/auth/authService.ts`
- [ ] T019 [US1] Implement role-aware navigation in `frontend/src/features/auth/useRole.ts`
- [ ] T020 [US1] Implement course CRUD pages in `frontend/src/features/courses/` and course service in `frontend/src/features/courses/courseService.ts`
- [ ] T021 [US1] Implement module and lesson CRUD in `frontend/src/features/courses/moduleService.ts` and `frontend/src/features/lessons/LessonEditor.tsx`
- [ ] T022 [US1] Implement backend course and lesson APIs in `backend/edge-functions/courses/index.ts` and `backend/edge-functions/lessons/index.ts`
- [ ] T023 [US1] Implement progress tracking in `supabase/migrations/000_progress.sql` and `backend/edge-functions/progress/index.ts`
- [ ] T024 [US1] Implement `app.can_access_lesson()` logic in `backend/edge-functions/lesson-access/index.ts`
- [ ] T025 [US1] Implement evaluation submission flow in `frontend/src/features/evaluations/EvaluationRunner.tsx`
- [ ] T026 [US1] Implement secure grading Edge Function in `backend/edge-functions/grade-evaluation/index.ts`
- [ ] T027 [US1] Implement gamification engine scaffolding in `backend/edge-functions/gamification/index.ts`
- [ ] T028 [US1] Implement certificate issuance in `backend/edge-functions/generate-certificate/index.ts`
- [ ] T029 [US1] Implement certificate verification endpoint in `backend/edge-functions/verify-certificate/index.ts`
- [ ] T030 [US1] Implement AI tutor Edge Function in `backend/edge-functions/ai-tutor/index.ts`
- [ ] T031 [US1] Implement AI chat page in `frontend/src/features/ai-chat/ChatPage.tsx`
- [ ] T032 [US1] Implement PWA app shell in `frontend/src/App.tsx` and service worker registration in `frontend/src/sw.ts`
- [ ] T033 [US1] Implement offline cache strategy in `frontend/src/service-worker.ts` or `frontend/src/sw.ts`
- [ ] T034 [US1] Implement moderation panel scaffold in `frontend/src/features/moderation/ModerationDashboard.tsx`
- [ ] T035 [US1] Implement audit logging for role changes and grading events in `supabase/migrations/000_audit.sql`

---

## Phase 4: Polish & Cross-Cutting Concerns

**Purpose**: Document, quality, security and release tasks after the MVP foundation is implemented.

- [ ] T036 [P] [US1] Add project documentation in `specs/001-lms-escolar/quickstart.md`
- [ ] T037 [P] [US1] Add data model documentation in `specs/001-lms-escolar/data-model.md`
- [ ] T038 [P] [US1] Add research findings to `specs/001-lms-escolar/research.md`
- [ ] T039 [P] [US1] Add implementation tests in `frontend/tests/` and `backend/tests/`
- [ ] T040 [P] [US1] Add Playwright E2E flows in `frontend/tests/e2e/`
- [ ] T041 [P] [US1] Add Lighthouse PWA validation script in `.github/workflows/ci.yml`
- [ ] T042 [P] [US1] Harden security and CSP config in `frontend/vite.config.ts` and `backend/edge-functions/*`
- [ ] T043 [P] [US1] Perform code cleanup and refactor cross-cutting utilities in `frontend/src/lib/` and `backend/lib/`

---

## Dependencies & Execution Order

### Phase Dependencies

- **Phase 1**: Setup can start immediately
- **Phase 2**: Foundational depends on Setup completion
- **Phase 3**: User Story 1 depends on Foundation completion
- **Phase 4**: Polish depends on User Story 1 completion

### Parallel Opportunities

- Setup tasks `T001`-`T008` can run in parallel
- Foundational tasks `T010`, `T011`, `T015`, and `T016` can run in parallel
- Story implementation tasks for different subsystems may be parallelized after foundation
- Polish and documentation tasks can run in parallel with final validation

## Implementation Strategy

### MVP First

1. Complete Phase 1 and Phase 2
2. Deliver User Story 1 as the canonical LMS MVP
3. Validate end-to-end flow
4. Then complete Phase 4 for quality and launch readiness

### Incremental Delivery

- Phase 1 and Phase 2 build the shared baseline
- Phase 3 delivers the MVP story
- Phase 4 closes quality and documentation gaps

---

## Extension Hooks

**Optional Hook**: git
Command: `speckit.git.commit`
Description: Auto-commit before task generation
Prompt: Commit outstanding changes before task generation?
To execute: `speckit.git.commit`
