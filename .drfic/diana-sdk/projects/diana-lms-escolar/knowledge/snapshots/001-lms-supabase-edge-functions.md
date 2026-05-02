# Snapshot: Supabase Edge Functions para LMS Escolar

> **Scope**: project-specific
> **Generado**: 2026-05-01
> **Fuente**: Supabase Docs

## Resumen
Supabase Edge Functions permite ejecutar lógica de negocio sensible del LMS, como grading seguro, cambio de roles y generación de certificados.

## Puntos clave
- Ejecutar grading seguro en backend sin exponer service role keys.
- Usar Edge Functions para validaciones de RLS y lógica de permisos.
- Conectar con Supabase Auth para identidad y autorización.

## Aplicación a LMS Escolar
- Las evaluaciones deben procesarse en backend.
- El cambio de roles debe realizarse mediante una Edge Function segura.
- Los certificados verificables pueden generarse desde el backend.
