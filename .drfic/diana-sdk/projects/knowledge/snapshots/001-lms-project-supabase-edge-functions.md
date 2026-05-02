# Snapshot: Supabase Edge Functions para LMS Escolar

> **Scope**: project-general
> **Generado**: 2026-05-01
> **Fuente**: Supabase Docs

## Resumen
Supabase Edge Functions ofrece un entorno serverless para ejecutar lógica sensible, incluyendo grading de evaluaciones, gestión de roles y orquestación de IA.

## Puntos clave
- Ejecutar grading seguro en el backend sin exponer service role keys.
- Usar Edge Functions para cálculos críticos y validaciones RLS.
- Conectar con Supabase Auth para validar identidades y permisos.

## Aplicación a LMS Escolar
- Las evaluaciones deben ser procesadas en Edge Functions.
- El cambio de roles seguro debe pasar por una ruta de Edge Function.
- Los certificados verificables pueden generarse y firmarse desde backend.
