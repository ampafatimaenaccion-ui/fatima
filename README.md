# Gestión Escolar Interna — Pack base de trabajo

Este paquete reúne la documentación inicial para trabajar con Lovable, Claude Code, Supabase y GitHub.

## Objetivo

Desarrollar una aplicación interna, sencilla y configurable para centros educativos públicos, centrada en:

- Ficha de alumno/persona.
- Ficha de familia/unidad familiar.
- Secretaría digital interna.
- Comedor.
- Transporte.
- Actividades extraescolares como dato operativo importado por CSV.
- Cambio de curso.
- Aula de 2 años como módulo especial.
- ESO 1.º/2.º como módulo activable.
- Roles, permisos y auditoría.

## Stack previsto

- Lovable: prototipado visual y frontend inicial.
- Claude Code: refactor, arquitectura, lógica, seguridad y conexión real.
- Supabase: PostgreSQL, autenticación, Row Level Security, Storage y Edge Functions si procede.
- GitHub: control de versiones, issues, documentación y revisión.

## Orden recomendado

1. Leer `docs/functional-spec.md`.
2. Revisar `docs/data-model.md`.
3. Revisar `docs/roles-permissions.md`.
4. Usar `prompts/lovable-prompt.md` para generar la app visual.
5. Subir el proyecto a GitHub.
6. Usar `prompts/claude-code-prompt.md` para transformar el prototipo en app real.
7. Crear Supabase con `supabase/schema.sql`.
8. Revisar seguridad con `docs/privacy-security.md`.

## Regla importante

El MVP debe excluir IA, salud detallada, diagnósticos, documentos médicos, remesas SEPA, acceso del AMPA y mensajería libre.
