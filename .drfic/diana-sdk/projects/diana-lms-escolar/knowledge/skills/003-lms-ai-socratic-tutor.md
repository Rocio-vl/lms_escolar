id: 003-lms-ai-socratic-tutor
title: LMS AI Socratic Tutor
description: Diseñar la experiencia de tutoría asistida por IA enfocada en guiar al alumno mediante preguntas, sin entregar respuestas directas en evaluaciones.
source_of_truth:
  - lms-constitution.md
  - initiatives/001-lms-escolar/001-lms-spec.md
required_for:
  - speckit.specify
  - speckit.plan
primary_agents:
  - knowledge-engineer
  - constitution-architect
secondary_agents:
  - plan-builder

## Resumen
Esta skill define el comportamiento del asistente IA y las garantías de seguridad que evitan respuestas directas en contextos de evaluación.

## Alcance
- Tutor socrático con streaming SSE
- Ejecución de IA solo desde Edge Functions
- No exposición de API keys en el cliente

## Gaps
- Necesita laterales de diseño de prompts y control de permisos para el AI tutor.
