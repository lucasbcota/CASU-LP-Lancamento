# CASU — Clube CASU (Landing Page)

Página de captação de leads do **Clube CASU** — o programa de relacionamento
permanente da marca. Captura e-mail, telefone, UTMs e geolocalização por IP,
grava no Supabase via Edge Function e convida o lead para o grupo de WhatsApp.

Em produção: **https://vip.casubrasil.com.br/**

## Stack

- HTML/CSS/JS estático, arquivo único (`index.html`)
- Fontes Gotham e logo embutidos em base64 no arquivo (sem dependência externa)
- Google Tag Manager (`GTM-NLDH388D`) com evento `lead_submit` no `dataLayer`
- Backend: Supabase (Postgres + Edge Functions `submit-lead` e `track-whatsapp`)
- Hospedagem: Vercel (deploy automático via GitHub)

## Como funciona

O formulário envia o lead para a Edge Function `submit-lead` do Supabase.
Quando o lead clica no botão do grupo de WhatsApp na tela de obrigado,
a página chama a Edge Function `track-whatsapp` (atualiza `clicked_whatsapp=true`).

As Edge Functions rodam dentro do Supabase e gravam no banco com a `service_role`
interna (variável de ambiente injetada automaticamente pelo Supabase, nunca
exposta ao navegador). Por isso não há CORS nem 401 do lado-cliente, e nenhuma
chave sensível vive neste repositório.

## Estrutura

```
.
├── index.html      ← a página completa (logo + fontes + JS, tudo embutido)
├── vercel.json     ← headers de segurança + cache
├── robots.txt      ← permite indexação
├── sitemap.xml     ← uma URL (/)
├── .gitignore      ← bloqueia .env, chaves, segredos
└── README.md
```

## Deploy

Site estático. O Vercel detecta e publica a cada `git push` na branch `main`.
Sem build, sem variáveis de ambiente, sem configuração especial.

## Segurança (lado-cliente)

- Nenhuma chave de API, segredo ou variável sensível fica no HTML
- Só a URL pública do projeto Supabase é referenciada (`SUPABASE_URL`)
- `vercel.json` aplica HSTS, nosniff, X-Frame, Referrer-Policy, Permissions-Policy
- `.gitignore` bloqueia o commit acidental de `.env` ou arquivos de chave

## Analytics / GTM

- GTM container: `GTM-NLDH388D` (snippet no `<head>` e `<noscript>` no `<body>`)
- Evento disparado no `dataLayer` quando um lead é salvo com sucesso:
  ```js
  { event: 'lead_submit', lead_id: <id> }
  ```
  Use esse evento como gatilho de conversão dentro do GTM para Meta Pixel,
  GA4, Google Ads, etc.
