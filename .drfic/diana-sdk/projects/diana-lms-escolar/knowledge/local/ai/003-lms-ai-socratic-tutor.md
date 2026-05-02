# LMS AI Socratic Tutor — Diana Project-Specific Knowledge

> **ID**: 003-lms-ai-socratic-tutor
> **Generado**: 2026-05-01
> **Scope**: project-specific
> **Estado**: 🟢 Completo
> **Fuente**: diana-lms-escolar constitution + initiative spec + skills manifest

## TL;DR

El tutor IA debe actuar como asistente socrático: guiar mediante preguntas y recomendaciones sin entregar respuestas directas en contextos evaluativos.

## Conceptos Clave

- Tutor socrático: IA que promueve reflexión, no soluciones.
- Streaming SSE: comunicación en tiempo real desde Edge Functions.
- Seguridad de API keys: claves protegidas del cliente.

## Descripción

La integración de IA para tutoría se apoya en Google Gemini 2.5 Flash ejecutado desde Edge Functions. El cliente recibe solo texto y estados, mientras que la lógica y las credenciales permanecen en el servidor.

## Integración con el Proyecto

- La IA se usa para sugerencias de estudio, resúmenes y ayuda pedagógica.
- En contextos de evaluación, el tutor debe ser desactivado o limitado por el kill-switch.
- La experiencia debe mostrar claramente cuándo el asistente IA está activo.

## Decisiones de Diseño

- Normalizar prompts en Edge Functions.
- Registrar interacciones para auditoría y mejora.
- No usar IA para corregir exámenes activos.

## Referencias y Fuentes

- diana-lms-escolar constitution
- diana-lms-escolar initiative spec

## Siguiente Paso

Especificar la arquitectura de la Edge Function de IA y los parámetros de seguridad.
