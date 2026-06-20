# Lead Generation con IA — Flujo de n8n

![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-Haiku%204.5-D97757?logo=anthropic&logoColor=white)
![Automation](https://img.shields.io/badge/Automation-Pipeline-2496ED)

Pipeline **automatizado de captación de leads** construido en [n8n](https://n8n.io). Todos los días busca empresas por rubro y ciudad, encuentra su email, **redacta un correo de prospección personalizado con IA** (Claude) y lo envía — con deduplicación, control de envíos y registro en Google Sheets. Corre solo, sin intervención.

Parte del sistema de lead-gen de **[Varka](https://varka.tech)** (consultoría de IA y automatización).

> 📷 _Captura del canvas del flujo:_
>
> ![Canvas del flujo en n8n](assets/canvas.png)

## Qué hace, paso a paso

```mermaid
flowchart TD
    CRON([Cron diario]) --> READ[(Leer enviados<br/>Google Sheets)]
    READ --> NICHOS[Generar nichos<br/>rota ciudad por día]
    NICHOS --> SEARCH[Búsqueda web<br/>SearXNG]
    SEARCH --> FLAT[Aplanar + filtrar<br/>quita basura y ya-contactados]
    FLAT --> LOOP{Loop por empresa}
    LOOP --> SCRAPE[Scrapear web + /contacto]
    SCRAPE --> EMAIL{¿Tiene email?}
    EMAIL -->|sí| AI[Generar email con Claude<br/>few-shot + dedup + tope diario]
    EMAIL -->|no| LOG2[(Log: sin email)]
    AI --> SEND[Enviar email<br/>Resend]
    SEND --> LOG[(Log: enviado<br/>Google Sheets)]
    LOG --> LOOP
```

1. **Trigger diario** (cron) y lectura del historial de envíos desde Google Sheets.
2. **Generación de nichos**: 22 rubros × rotación de **ciudad por día** → empresas nuevas en cada corrida (no satura un solo mercado).
3. **Búsqueda web** (SearXNG, motores Bing/DuckDuckGo/Yahoo) de cada nicho.
4. **Filtrado**: descarta portales, agregadores y dominios **ya contactados** (dedup por dominio contra la planilla) antes de gastar tiempo scrapeando.
5. **Scraping** de la web de cada empresa + su página `/contacto`, con extracción de emails por regex (incluye `mailto:`).
6. **Generación del email con Claude**: prompt con **few-shot** (ejemplos reales) para un tono consultivo y personalizado, no plantilla genérica.
7. **Envío** vía Resend y **log** completo en Google Sheets.

## Decisiones de ingeniería destacadas

- **Personalización real con IA** — few-shot prompting + reglas de estilo estrictas (español rioplatense, framing positivo, sin promesas vacías).
- **Deduplicación en dos capas** — por dominio antes de scrapear, y por email antes de enviar (lee la planilla una sola vez al inicio para no agotar la cuota de la API de Sheets).
- **Control de envíos** — tope diario con estado persistente (`$getWorkflowStaticData`) para no quemar el dominio de email.
- **Leads siempre frescos** — la ciudad rota según el día, evitando recontactar las mismas empresas.
- **Loop resiliente** — los leads salteados (duplicados / tope alcanzado) se reenrutan al loop con un nodo IF, en vez de cortar la ejecución.
- **Scraping tolerante a fallos** — timeouts y `continueOnFail`: un sitio caído nunca tumba la corrida.

## Stack

- **n8n** (workflow) — Code nodes (JS), HTTP Request, IF, Loop (splitInBatches), Schedule Trigger
- **Claude Haiku 4.5** — generación de los emails
- **SearXNG** — meta-búsqueda self-hosted
- **Google Sheets** — historial / dedup / reporting
- **Resend** — envío de emails

## Cómo importarlo

1. En n8n: **Workflows → Import from File** → `campana-automatica.json`.
2. Completá los placeholders y credenciales:
   - `YOUR_GOOGLE_SHEET_ID` → el ID de tu planilla de Google Sheets.
   - `your-searxng-instance.example.com` → tu instancia de SearXNG.
   - Variables de entorno: `ANTHROPIC_API_KEY`, `RESEND_API_KEY`.
   - Credencial de Google (Service Account) en los nodos de Sheets.
3. Reconectá la salida **"loop"** del nodo *Loop de URLs* → *Scrapear Web* (n8n a veces la mueve al reimportar).

> ⚠️ El JSON está **sanitizado**: no contiene credenciales ni identificadores privados (n8n no exporta las claves; los IDs/hosts fueron reemplazados por placeholders).

---

Hecho por **Gonzalo** · [Varka](https://varka.tech) — Consultoría de IA y automatización.