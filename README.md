# CRMX: CRM for high-ticket mentorship businesses

CRMX is an open source, multi-tenant CRM built for mentorship and consulting businesses that sell high-ticket programs through Meta Ads and WhatsApp. It is focused on the Brazilian market, where most of the sales conversation happens on WhatsApp.

It runs in production today for mentorship companies whose SDR teams use it daily to work leads, talk to prospects on WhatsApp and move deals through the pipeline.

## Why it exists

Most CRMs used by small sales teams in Brazil either don't integrate with WhatsApp natively or are closed, expensive SaaS. Teams end up juggling a CRM, a WhatsApp tool, Meta Ads Manager and spreadsheets. CRMX puts the whole funnel in one place: ad spend, lead qualification, WhatsApp conversations and pipeline stages.

## Features

- **Kanban pipeline** with drag and drop and multiple pipelines per business (stages like New, Contacted, Qualified, Meeting Scheduled, Meeting Held, No Show, Proposal Sent, Closed)
- **WhatsApp inside the CRM**: send and receive text, audio, images and video, with one WhatsApp session per SDR (via [WAHA](https://waha.devlike.pro/) and [n8n](https://n8n.io/))
- **Audio library and message templates** for fast, consistent follow-up
- **Lead qualification** with BANT fields (Budget, Authority, Need, Timeline) and automatic MQL/SQL classification based on application form scores
- **Lead distribution by percentage** across the SDR team
- **Dashboard and analytics**: leads, MQLs, meetings scheduled and held, no-show rate, ad spend and cost per meeting held
- **Meta Ads tracking**: ad spend per client and Pixel/Conversions API events
- **Multi-tenant**: each business sees only its own data, with per-user login via Supabase Auth
- **Tags and activity history** on every lead card

## Tech stack

- **Frontend:** React 18, Vite, Tailwind CSS, Recharts, lucide-react
- **Backend:** [Supabase](https://supabase.com/) (Postgres, Auth, Realtime, Storage)
- **WhatsApp:** WAHA, orchestrated by n8n webhooks
- **Hosting:** Netlify (frontend), Railway (n8n and WAHA)

## Getting started

### Requirements

- Node.js 18+
- A Supabase project
- For WhatsApp features: a WAHA instance and an n8n instance

### Run locally

```bash
git clone https://github.com/rubenshtx-png/crm-htx.git
cd crm-htx
npm install
cp .env.example .env   # fill in your Supabase URL and anon key
npm run dev
```

### Database

The app expects these tables in Supabase: `crm_clientes`, `crm_config`, `crm_usuarios`, `crm_equipe`, `crm_leads`, `crm_pipelines`, `crm_pipeline_stages`, `crm_funis`, `crm_funil_etapas`, `crm_atividades`, `crm_eventos`, `crm_mensagens`, `crm_templates`, `crm_audio_library`, `crm_etiquetas` and `crm_ads_spend`.

Enable Row Level Security on every table so each business can only read its own rows.

### Deploy

The repo includes a `netlify.toml`. Connect the repository to Netlify, set the environment variables from `.env.example` and deploy.

## Roadmap

- [ ] SQL migrations and seed data for one-command setup
- [ ] Automated follow-up sequences configurable per pipeline stage
- [ ] File attachments on lead cards (PDF, video, audio, image)
- [ ] Personalization variables in chat messages (for example, the lead's name)
- [ ] Configurable MQL thresholds per business
- [ ] Automated tests for WhatsApp sessions, lead distribution and MQL classification

## Contributing

Issues and pull requests are welcome. If you run a sales team on WhatsApp and something is missing, open an issue describing your workflow.

## License

[MIT](LICENSE)
