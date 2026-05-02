# LMS Learning Paths — Diana Project-Specific Knowledge

> **ID**: 001-lms-learning-paths
> **Generado**: 2026-05-01
> **Scope**: project-specific
> **Estado**: 🟢 Completo
> **Fuente**: diana-lms-escolar constitution + initiative spec + skills manifest

## TL;DR

Las rutas de aprendizaje en LMS Escolar definen el camino estructurado que sigue un estudiante a través de cursos, módulos y lecciones, respetando prerequisitos y habilitando progresión verificable.

## Conceptos Clave

- Rutas de aprendizaje: secuencias de cursos y lecciones con dependencias.
- Prerrequisitos: condiciones que deben cumplirse antes de acceder a contenido posterior.
- Progresión verificable: estado auditado que registra avance y cumplimiento.

## Descripción

El sistema debe soportar rutas lineales y ramificadas, permitiendo que un alumno avance solo cuando cumple los prerequisitos configurados y la inscripción está activa. Esta capa es crítica para evitar accesos prematuros y asegurar coherencia curricular.

## Integración con el Proyecto

- Se aplica a cursos organizados por áreas, departamentos, carreras y especialidades.
- Implica validar `app.can_access_lesson()` antes de renderizar contenido.
- Debe integrarse con los requisitos de evaluación y progreso definidos en la constitución.

## Decisiones de Diseño

- Usar un modelo de prerequisitos declarativos en el backend.
- Registrar progreso en `progress_tracking` y `evaluation_attempts` para auditoría.
- Mantener la experiencia de usuario clara al mostrar bloqueos de acceso.

## Referencias y Fuentes

- diana-lms-escolar constitution
- diana-lms-escolar initiative spec

## Siguiente Paso

Generar el modelo de datos exacto y el flujo de acceso de lecciones en la especificación técnica.
