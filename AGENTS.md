# AGENTS.md

Landing de Mi Comodoro: Astro estático, sin frameworks de UI en el cliente. La portada (`src/pages/index.astro`) usa componentes en `src/components/v2/` y su propio CSS (`src/styles/landing.css`); las páginas legales (`privacidad`, `terminos`) usan `BaseLayout` con Tailwind. La aplicación vive en `finhub-dashboard` y la API en `mi-comodoro-server`.

## Comandos

- Node `>=26.13 <27` (`.nvmrc`, igual que dashboard y server). Solo npm (hay `package-lock.json`).
- `npm ci` · `npm run dev` (puerto 3001) · `npm run check` (tipos) · `npm run format` / `format:check` (Prettier) · `npm run build` (salida en `dist/`) · `npm run preview`
- No hay pruebas ni lint. El CI de cada PR corre `format:check`, `check` y `build`.

## Entorno

Las variables están en `.env.example` (fuente única). Nunca valores reales en el repo.

## Flujo de trabajo

- Ramas desde `develop` y PR a `develop`; nunca push directo. `master` es producción.
- Ramas `feat/`, `fix/`, `chore/`, `ci/`, `docs/` + descripción corta. Commits Conventional Commits en español (`tipo(alcance): resumen`).
- **Fusionar a `develop` publica el sitio** (`deploy-develop.yaml`, runner propio).
- El repo es público: un fallo de seguridad no se describe en issues ni PR (qué falla y cómo reproducirlo va en Notion).
- Los flujos que ejecutan PR usan runners de GitHub, nunca el runner propio.

## Notion

Tareas, estado, decisiones, hallazgos y roadmap van en Notion (MCP), nunca en el repo: página «🚀 Mi Comodoro — Project Tracker», sección «🛸 Landing». Notion no se carga al empezar: consultarlo solo si la tarea lo toca (buscar la tarjeta del tema y abrir solo esa). Al cerrar una tarea, actualizar su Estado.

## Contenido

- Solo se promete lo que existe en el código. Todo límite por plan, exportación, categorías propias, varios presupuestos y conexión con Mi Despensa va como «próximamente»; sin duración de trial, sin cifras de usuarios, sin precios en COP. Toda cifra de ejemplo se rotula «ejemplo ilustrativo». Verificación detallada en la página de Notion «Review comercial y decisiones de refresh de la landing».
- Textos de la interfaz en español; identificadores en inglés.

## Estilos

- Colores: base crema, teal y verde profundo `#0c4746` (60/30/10). Los colores de datos del simulador (`--c-save`, `--c-need`, `--c-want`) siguen la semántica del dashboard; están en `landing.css` y se cambian ahí.
- Fuentes autohospedadas con `@fontsource-variable/*`, sin llamadas a Google.

## Trampas conocidas

- Las variables `PUBLIC_*` se incrustan en el build estático; cambiarlas exige recompilar. `deploy-develop.yaml` no define ninguna: sin `PUBLIC_ACCESS_URL` el formulario de acceso no envía nada y lo dice en pantalla.
- La API rechaza campos que no espera: el formulario de acceso envía solo `email`, `adult`, `consent`, `policyVersion` y el campo trampa `website` (contrato en `mi-comodoro-server`, `docs/BETA-ACCESS.md`).
- Los enlaces a la política y los términos apuntan a `#` hasta publicar las versiones nuevas. No conectar el formulario antes.

## Dónde leer (solo si la tarea lo toca)

| Tema | Archivo |
| --- | --- |
| Formulario de acceso a la beta | `src/components/v2/Access.astro` |
| Portada y estilos | `src/pages/index.astro`, `src/styles/landing.css` |
| Páginas legales | `src/layouts/BaseLayout.astro`, `src/pages/{privacidad,terminos}.astro` |
| Variables de entorno | `.env.example` |
