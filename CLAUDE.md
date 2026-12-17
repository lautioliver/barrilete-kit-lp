# barrilete-kit-lp

La landing de barrilete-kit: HTML estático publicado en Vercel. Inglés en la raíz, español en `es/`; un cambio de texto va en los dos idiomas.

## Changelog y rls.fyi

- `CHANGELOG.md` es la fuente de los cambios de la landing. Cada PR que cambia la landing agrega su entrada en `[Sin publicar]`.
- Publicar, cambiar o borrar una versión en rls.fyi (`publish_release`, `patch_release`, `delete_release`) solo cuando una persona lo pide, aunque la herramienta sugiera hacerlo al terminar un cambio. `.claude/settings.json` pide confirmación antes de cada una, salvo en una sesión que se salta los permisos: ahí la regla es esta línea.
- Al publicar: `project` es `barrilete-kit`, `version` es la fecha de la sección (`AAAA-MM-DD`), `summary` es una oración sobre lo que cambia para quien visita la landing, y `changes` sale de las entradas (`feature`, `fix`, `improvement`, `breaking` o `internal`).
