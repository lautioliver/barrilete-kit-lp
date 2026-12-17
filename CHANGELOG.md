# Changelog

Cambios de la landing de barrilete-kit (`index.html`, `docs.html`, `probar.html` y sus versiones en `es/`). Formato: [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/). La landing no tiene número de versión: cada versión es la fecha en que se publica (`AAAA-MM-DD`).

Cada PR que cambia la landing agrega su entrada en `[Sin publicar]`. **Publicar una versión** (lo pide una persona): `[Sin publicar]` pasa a `## [AAAA-MM-DD]` y, después del merge, un agente la publica en [rls.fyi](https://rls.fyi) con la herramienta `publish_release` del servidor `rlsfyi` (`.mcp.json`; la clave sale de `RLSFYI_API_KEY` en el entorno): `project` es `barrilete-kit`, `version` es la fecha, y `summary` y `changes` salen de esa sección. Este archivo es la fuente: rls.fyi publica una copia.

## [Sin publicar]

### Agregado

- **La landing muestra el kit v2.3.0.** El badge pasa de v1.1.0 a v2.3.0 y enlaza el CHANGELOG del kit en ese tag. Secciones nuevas: el encargado (un bot de Orca por proyecto que lanza workers con tu “sí”) y Novedades, con lo de 2.0 a 2.3. Skills: de 13 a 15, con `encargado` y `/bitacora`, y `/orchestrate` comparte el tope de 3 con el encargado. En inglés y en `es/`, también en `docs.html`.
- **El changelog de la landing se publica en rls.fyi.** `.mcp.json` registra el servidor `rlsfyi` con versión fija (`@rlsfyi/mcp@0.3.0`, por `npx`) y toma la clave de `RLSFYI_API_KEY` del entorno, nunca escrita en el repo. `.claude/settings.json` pide el "sí" de la persona antes de cada herramienta de rls.fyi (`permissions.ask`: `mcp__rlsfyi`), salvo en una sesión que se salta los permisos (`bypassPermissions`). `npx` fija solo el paquete de arriba: sus dependencias se resuelven en cada arranque.

### Corregido

- **Datos viejos de la landing.** El revisor es Sonnet desde 2.1.0, no Opus (subagentes, `/orchestrate` y la tabla de `docs.html`). Lo que no alcanza para cambiar una skill se propone como regla en `barrilete-rules` y `sync-rules` la inyecta (desde 2.0.0); antes decía `docs/agents/lessons.md`.
