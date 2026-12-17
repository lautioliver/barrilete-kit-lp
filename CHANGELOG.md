# Changelog

Cambios de la landing de barrilete-kit (`index.html`, `docs.html`, `probar.html` y sus versiones en `es/`). Formato: [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/). La landing no tiene número de versión: cada versión es la fecha en que se publica (`AAAA-MM-DD`).

Cada PR que cambia la landing agrega su entrada en `[Sin publicar]`. **Publicar una versión** (lo pide una persona): `[Sin publicar]` pasa a `## [AAAA-MM-DD]` y, después del merge, un agente la publica en [rls.fyi](https://rls.fyi) con la herramienta `publish_release` del servidor `rlsfyi` (`.mcp.json`; la clave sale de `RLSFYI_API_KEY` en el entorno): `project` es `barrilete-kit`, `version` es la fecha, y `summary` y `changes` salen de esa sección. Este archivo es la fuente: rls.fyi publica una copia.

## [Sin publicar]

### Agregado

- **El changelog de la landing se publica en rls.fyi.** `.mcp.json` registra el servidor `rlsfyi` con versión fija (`@rlsfyi/mcp@0.3.0`, por `npx`) y toma la clave de `RLSFYI_API_KEY` del entorno, nunca escrita en el repo. `.claude/settings.json` pide el "sí" de la persona antes de cada herramienta de rls.fyi (`permissions.ask`: `mcp__rlsfyi`), salvo en una sesión que se salta los permisos (`bypassPermissions`). `npx` fija solo el paquete de arriba: sus dependencias se resuelven en cada arranque.
