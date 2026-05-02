# LMS PWA and Offline Experience — Diana Project-Specific Knowledge

> **ID**: 006-lms-pwa-offline-experience
> **Generado**: 2026-05-01
> **Scope**: project-specific
> **Estado**: 🟢 Completo
> **Fuente**: diana-lms-escolar constitution + initiative spec + skills manifest

## TL;DR

La plataforma LMS debe ser instalable como PWA y ofrecer soporte offline básico para shell, catálogo y lecciones visitadas.

## Conceptos Clave

- Instalabilidad: manifest, service worker y experiencia de instalación.
- Soporte offline básico: acceso a shell y contenido visitado previamente.
- Cache estratégico: prioridad a recursos críticos.

## Descripción

El PWA debe cargar una versión funcional mínima cuando no hay conectividad, manteniendo al usuario dentro de la aplicación y proporcionando acceso a contenido previamente almacenado.

## Integración con el Proyecto

- El catálogo y las lecciones visitadas deben estar accesibles offline.
- El shell de la app debe operar sin conexión para navegación básica.
- La estrategia de cache debe ser segura y coherente con la experiencia educativa.

## Decisiones de Diseño

- Usar Workbox o plugins de Vite para service worker.
- Cachear solo recursos esenciales y la lista de lecciones visitadas.
- Mostrar un estado claro de conectividad.

## Referencias y Fuentes

- diana-lms-escolar constitution
- diana-lms-escolar initiative spec

## Siguiente Paso

Definir la estrategia de cache y la lista de recursos críticos.
