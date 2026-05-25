# CASU — Landing Page Lista VIP

Página de captação de leads da Lista VIP da CASU.

## Stack

- HTML/CSS/JS estático, arquivo único (`index.html`)
- Fontes Gotham e logo embutidos no arquivo
- Backend: Supabase (Edge Functions + Postgres)

## Como funciona

O formulário envia o lead para a Edge Function `submit-lead` do Supabase.
Quando o lead clica no botão do grupo de WhatsApp na tela de obrigado,
a página chama a Edge Function `track-whatsapp`.

As Edge Functions rodam dentro do Supabase e gravam no banco de dados —
por isso não há problema de CORS nem de autenticação no navegador.

## Deploy (Vercel)

Este repositório é um site estático. O Vercel detecta e publica
automaticamente a cada `git push`. Não precisa de configuração de build.

O arquivo `vercel.json` já define os headers de segurança.

## Estrutura

```
.
├── index.html      ← a página completa (tudo embutido)
├── vercel.json     ← configuração do Vercel
└── README.md
```
