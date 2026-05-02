# Snapshot: Google Gemini IA para LMS Escolar

> **Scope**: project-specific
> **Generado**: 2026-05-01
> **Fuente**: Google Gemini / Generative AI Docs

## Resumen
Google Gemini 2.5 Flash es adecuado para construir asistentes IA socráticos cuando se ejecuta desde el backend y se preservan las claves de API.

## Puntos clave
- Las llamadas IA deben procesarse desde Edge Functions.
- No exponer claves de API en el cliente.
- El modelo debe guiar sin dar respuestas directas en evaluaciones.

## Aplicación a LMS Escolar
- El tutor IA debe ser un asistente pedagógico, no un solucionador de exámenes.
- El kill-switch debe limitar a la IA durante evaluaciones activas.
- Registrar interacciones para auditoría.
