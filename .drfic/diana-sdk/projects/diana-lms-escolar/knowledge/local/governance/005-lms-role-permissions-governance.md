# LMS Role Permissions and Governance — Diana Project-Specific Knowledge

> **ID**: 005-lms-role-permissions-governance
> **Generado**: 2026-05-01
> **Scope**: project-specific
> **Estado**: 🟢 Completo
> **Fuente**: diana-lms-escolar constitution + initiative spec + skills manifest

## TL;DR

La gobernanza de roles define la jerarquía y permisos del LMS, asegurando que los cambios de rol sean seguros y gestionados únicamente por una Edge Function autorizada.

## Conceptos Clave

- Roles jerárquicos: super_admin, admin, instructor, moderador, alumno.
- Cambio seguro de roles: solo mediante Edge Function `update-user-role`.
- RLS: políticas de acceso basadas en rol.

## Descripción

El sistema debe mantener una jerarquía de roles clara y evitar que los usuarios se autopromuevan. La administración de permisos se delega a funciones backend y no debe dejarse al cliente.

## Integración con el Proyecto

- Los administradores globales y scopeados deben poder gestionar usuarios según unidades organizativas.
- Moderadores pueden revisar contenido, pero no editar cursos.
- Los permisos se traducen en políticas RLS y UI/UX de administración.

## Decisiones de Diseño

- Modelar roles y scopes en la tabla de usuarios.
- Implementar API de cambio de roles con validaciones de jerarquía.
- Auditar cada cambio de rol.

## Referencias y Fuentes

- diana-lms-escolar constitution
- diana-lms-escolar initiative spec

## Siguiente Paso

Especificar los endpoints y políticas RLS correspondientes.
