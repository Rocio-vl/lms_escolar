# LMS Course Content Management — Diana Project-Specific Knowledge

> **ID**: 004-lms-course-content-management
> **Generado**: 2026-05-01
> **Scope**: project-specific
> **Estado**: 🟢 Completo
> **Fuente**: diana-lms-escolar constitution + initiative spec + skills manifest

## TL;DR

La gestión de contenido del LMS cubre la creación, organización y entrega de cursos, módulos y lecciones con soporte para recursos externos embebidos.

## Conceptos Clave

- Jerarquía institucional: áreas, departamentos, carreras, especialidades.
- Contenido embebido: video, PDF, slides y web notes.
- Administración de cursos: creación y publicación por instructores.

## Descripción

El sistema permite a los instructores gestionar cursos y lecciones, asociar contenido multimedia embebido y estructurar materiales dentro de una jerarquía educativa. La organización debe ser transparente y reutilizable.

## Integración con el Proyecto

- El catálogo de cursos debe ser visible tanto para instructores como para alumnos.
- Las lecciones deben respetar el flujo de rutas de aprendizaje.
- El contenido embebido externo debe manejarse sin subir archivos grandes a Supabase Storage.

## Decisiones de Diseño

- Usar metadatos para vincular módulos, lecciones y prerequisitos.
- Soportar recursos externos con enlaces seguros.
- Manejar estados de borrador, publicado y archivado.

## Referencias y Fuentes

- diana-lms-escolar constitution
- diana-lms-escolar initiative spec

## Siguiente Paso

Definir el modelo de datos de cursos y la UI de autor.
