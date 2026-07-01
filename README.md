# Prácticas FCT - 2º DAM

Documentación, trabajos y guías realizados durante las prácticas de segundo curso de Desarrollo de Aplicaciones Multiplataforma (DAM) en **Triplo Mobile S.L.**

## Contenido

### `Server AWS/`
Trabajo de despliegue y administración de infraestructura en AWS:

- Guías de despliegue de servidor (`Guias/`): manual completo, versión con capturas y PDF de despliegue.
- Documentación técnica del proyecto **Wezgo** (`Wezgo/Documentación/`): arquitectura, base de datos, despliegue, backups, hardening, monitorización y referencia de conexión.
- Esquema de base de datos del proyecto Triplo (`triplo_setup.sql`, `triplo_schema_visual.html`).
- Actas de reunión y estructura de datos de la app de viajes.
- Manual de marca Wezgo y logo.

### `Trato Cliente-Documentación/`
Documentación de trato con cliente y gestión de proyecto:

- `Documentos.zip`: actas de reunión, propuestas de desarrollo, facturas y toma de requisitos.
- `Proyecto Jira (repo).zip`: estructura del proyecto **AutoWorkshop Management Platform** (AMP) gestionado en Jira, incluyendo manuales de Jira/GitLab, propuestas comerciales y documentación de cliente.
- `Triplo Mobile APP Viajes.zip`: documentación de la app de viajes Triplo (propuesta de desarrollo, toma de requisitos, mockups y presentación).

## Nota sobre seguridad

Antes de subir este repositorio se revisó el contenido y se excluyeron intencionadamente (vía `.gitignore`) los siguientes elementos por contener credenciales reales:

- Claves privadas SSH (`.pem`) de los servidores de AWS y Supabase.
- Un fichero de texto con un token de acceso personal de GitHub en claro.
- El `Proyecto Jira.zip` original (200MB, incluía un vídeo de 177MB que además supera el límite de tamaño por archivo de GitHub). Se sustituye por `Proyecto Jira (repo).zip`, la misma documentación sin el vídeo ni un `application.properties` con credenciales de base de datos de desarrollo.

Estas claves y el token deberían rotarse/revocarse si no se ha hecho ya, al haber estado guardadas en texto plano.
