id: 005-lms-role-permissions-governance
title: LMS Role Permissions and Governance
description: Definir la jerarquía de roles, permisos y las reglas de cambio de rol seguro para el sistema LMS.
source_of_truth:
  - lms-constitution.md
  - initiatives/001-lms-escolar/001-lms-spec.md
required_for:
  - speckit.specify
  - speckit.plan
primary_agents:
  - constitution-architect
  - plan-builder
secondary_agents:
  - knowledge-engineer

## Resumen
Esta skill establece la gobernanza de roles y la política de cambio segura, incluyendo el uso exclusivo de Edge Functions para mutaciones de rol.

## Alcance
- Roles: super_admin, admin, instructor, moderador, alumno
- Cambio de roles sólo mediante Edge Function `update-user-role`
- Jerarquía clara y sin autoasignación de roles superiores

## Gaps
- Requiere mayor detalle de políticas RLS y de administración de unit-level scopes.
