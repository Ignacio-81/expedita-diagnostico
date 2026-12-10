# Expedita — Panel de Diagnóstico

Panel de uso interno (solo Ignacio) para ver, de un vistazo, el estado de
Staging: salud del sistema (n8n, DB, Meta/WhatsApp, infraestructura) y
negocio/costos. Sin historial — solo snapshot del momento.

Frontend estático (`src/`) que consume vía `fetch()` un webhook JSON
expuesto por n8n. Dos páginas con la misma barra superior:

| Página | URL | Contenido |
|---|---|---|
| Diagnóstico | `/` (`index.html`) | Salud operativa (n8n, DB, Meta, infra, Groq), semáforo, turnos/negocio, tendencia. Botón "Resetear medición" de Turnos/Negocio. |
| Costos y mensajes | `/costos` (`costos.html`) | Costos de Meta medidos y estimados, cupo gratuito de service, estadística de mensajes, "Cómo se calcula". Botón "Resetear medición" de Costos. |

Para desarrollar sin backend: servir la raíz del repo (`python3 -m http.server`)
y abrir `http://localhost:8000/src/costos.html?mock=staging`. Los fixtures
(`fixtures/`, ver su README) se eligen con `?mock=staging|cupo-agotado|cupo-se-agota|cupo-null|estimado-null|legacy`.

## ⚠️ El backend no vive acá

El backend (WF5, el workflow de n8n que arma y expone el JSON de
diagnóstico) vive en el repo **`dental-clinic-bot`**, junto a los demás
workflows (WF1-WF4) y su tooling de export/import/validate. Este repo
(`expedita-diagnostico`) contiene **solo** el frontend, su documentación y
la configuración de CI/deploy.

## Documentación

La especificación técnica completa está en [docs/SPEC.md](docs/SPEC.md).

---

## Deploy

Sitio estático, sin build step: `src/` se sirve tal cual. Corre como
**Cloudflare Worker** `expedita-diagnostico` (con assets estáticos), **no** como
proyecto de Pages. *Corregido el 2026-12-09: este README decía Pages y
`expedita-diagnostico.pages.dev`; ese hostname no existe (relevado para el
ADR-017 de `dental-clinic-bot`).*

Configuración vigente (dashboard de Cloudflare → **Workers & Pages** →
`expedita-diagnostico` → **Domains**, al 2026-12-09):

| Qué | Estado |
|---|---|
| Custom domain `diag.expedita.com.ar` (zona `expedita.com.ar`) | activo, es la única entrada |
| `expedita-diagnostico.<cuenta>.workers.dev` (Production) | **apagado** el 2026-12-09 (verificado: 404) |
| Preview URLs `*-expedita-diagnostico.<cuenta>.workers.dev` | **apagadas** el 2026-12-09 |

No se vuelven a encender: una URL `workers.dev` o una preview es otra entrada
pública al mismo panel. Si alguna vez hace falta una preview, va con Access
(ADR-017 de `dental-clinic-bot`).

**Cómo se dispara el deploy:** Workers Builds conectado a GitHub (verificado
el 2026-12-10). Un push o merge a `main` **publica el panel**; las otras ramas
suben una versión sin publicarla (`wrangler versions upload`). La configuración
vive en `wrangler.jsonc` (assets en `./src`, `workers_dev` y `preview_urls` en
`false`): sin ese archivo, los builds de ramas fallaban con "Missing entry-point".
No sacar `workers_dev: false` ni `preview_urls: false`: si no se declaran,
wrangler los vuelve a encender en el deploy.

**No toca `staging.expedita.com.ar`.** Ese hostname lo expone el Cloudflare
Tunnel de `dental-clinic-bot` (`agente-server` → n8n); el panel solo lo llama
desde el navegador.

### Qué NO cambia acá

El deploy del backend (WF5) sigue el loop manual ya establecido en
`dental-clinic-bot` (`export-workflows.ps1` → `validate-json.py` → commit →
`import-workflows.ps1 -Env staging`), con autorización explícita de
Ignacio en cada ambiente — este repo no introduce ninguna automatización
sobre eso.

### Cloudflare Access (diferido)

El panel se protege con `DIAG_TOKEN` manual vía `prompt()` (§8 de
`docs/SPEC.md`). El ADR-017 de `dental-clinic-bot` (2026-12-09) decidió poner
`diag.expedita.com.ar` detrás de Cloudflare Access, pero quedó **diferido**
(P-384): Access requiere activar Zero Trust, que pide tarjeta de crédito aun
en el plan Free. Riesgo bajo mientras tanto: el token no está en el código
público y los datos lo siguen exigiendo.
