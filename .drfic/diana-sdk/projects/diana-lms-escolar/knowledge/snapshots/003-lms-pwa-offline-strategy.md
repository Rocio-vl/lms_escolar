# Snapshot: PWA Offline Strategy para LMS Escolar

> **Scope**: project-specific
> **Generado**: 2026-05-01
> **Fuente**: MDN Web Docs PWA

## Resumen
Las PWA deben ser instalables y brindar soporte offline básico para shell, catálogo y lecciones visitadas, con degradación suave cuando la conexión falla.

## Puntos clave
- Manifest y service worker son componentes críticos.
- Cachear recursos esenciales con cuidado para minimizar riesgos.
- Informar al usuario sobre el estado de conexión.

## Aplicación a LMS Escolar
- El shell de la aplicación debe funcionar sin conexión.
- El catálogo y las lecciones visitadas deben ser accesibles offline.
- No cachear datos sensibles sin validación adicional.
