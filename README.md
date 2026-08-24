# Nexus AI — Legal Pages

Static legal pages for the Nexus AI platform, hosted on GitHub Pages.

## Live URLs

- Index: `https://mandipkafle-ria.github.io/ai-saas-legal/`
- Privacy Policy: `https://mandipkafle-ria.github.io/ai-saas-legal/privacy.html`
- Terms of Service: `https://mandipkafle-ria.github.io/ai-saas-legal/terms.html`
- Data Deletion: `https://mandipkafle-ria.github.io/ai-saas-legal/data-deletion.html`

These URLs go into the Meta App Dashboard (Settings → Basic → Privacy Policy /
Terms of Service). The data-deletion **callback** remains on the app server:
`https://devotee-silent-badly.ngrok-free.dev/api/v1/webhooks/data-deletion`

## Editing

Pages are plain HTML with inline CSS — no build step. Edit, commit, push;
GitHub Pages redeploys automatically (~1 min).

Keep content in sync with the server-rendered versions in
`apps/backend/src/routes/legal.routes.ts` (the backend copies are a fallback).
