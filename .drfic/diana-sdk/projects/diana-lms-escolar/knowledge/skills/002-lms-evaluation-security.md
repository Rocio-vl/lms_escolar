id: 002-lms-evaluation-security
title: LMS Evaluation Security
description: Garantizar que todas las evaluaciones y grading se procesen en el servidor, evitando exposición de respuestas o lógica de corrección en el cliente.
source_of_truth:
  - lms-constitution.md
  - initiatives/001-lms-escolar/001-lms-spec.md
required_for:
  - speckit.specify
  - speckit.plan
  - speckit.implement
primary_agents:
  - constitution-architect
  - plan-builder
secondary_agents:
  - knowledge-engineer

## Resumen
Esta skill asegura el diseño seguro del motor de evaluaciones y la separación de responsabilidades entre cliente y servidor.

## Alcance
- Grading exclusivo en servidor
- Control de intentos y promocion condicionada
- Kill-switch de IA durante evaluaciones activas

## Gaps
- Requiere documentación de RLS y de la lógica de Edge Functions en fases posteriores.
