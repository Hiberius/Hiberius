# Hi, I'm Christian Calabrò 👋

Performance marketer turned developer, based in Italy. I build products that help small businesses sell more, then sometimes I open-source them when the market gets harder than the code.

## 🚀 Latest project

### [Rata Vera](https://github.com/Hiberius/calcolo-rata-auto) — the real cost of a car bought in instalments

"€99 a month" is the smallest number on an Italian car-finance quote. Rata Vera photographs the dealer's quote and shows the biggest one: the total you actually pay, the cost of credit, the recomputed APR and what the balloon payment (*maxi rata*) does at the end of the contract, in a three-act scene you can hold up to the salesperson. Official promotions are decoded with the same formula into a monthly index. Free, no sign-up, the photo is never stored.

- **Stack**: Astro 5 · Preact islands · Cloudflare Workers · D1 · KV · Workers AI (Llama 4 Scout) · TypeScript strictest · 2D canvas scene with no animation library
- **Guarantees**: photos processed in memory and never stored, personal data refused at extraction, no lender names next to results, no advice; every formula in pure, tested functions and on a public methodology page
- **Status**: 217 unit + 40 end-to-end tests, CI and CodeQL green, MIT, live at [ratavera.hiberius.workers.dev](https://ratavera.hiberius.workers.dev), open to acquisition, licensing or a pilot

[![Stars](https://img.shields.io/github/stars/Hiberius/calcolo-rata-auto?style=social&label=Star)](https://github.com/Hiberius/calcolo-rata-auto)

---

## 🧰 Also open source

### [CommentHide](https://github.com/Hiberius/commenthide-facebook-comment-moderation) — self-hosted Facebook comment moderation

Facebook Ads fill up with crypto bait, follower farms and WhatsApp numbers within an hour of a post performing. The tools that fix that are €30–200/month subscriptions that keep your Page token on someone else's server. CommentHide does the same job as a single Cloudflare Worker in your own account, usually for free.

It is a rule engine, not a blunt switch: seven rule kinds, a dry-run mode that records every verdict without touching Facebook, and a stated reason on every decision. Spam gets hidden. An unhappy customer does not.

- **Stack**: Cloudflare Workers · D1 · TypeScript strict · Hono · Meta Graph API · zero runtime dependencies in the UI
- **Guarantees**: Page token encrypted at rest with AES-256-GCM, never returned to the browser, never in a URL or a log
- **Status**: 299 tests passing, CI green, MIT licensed, deployable in about five minutes

[![Stars](https://img.shields.io/github/stars/Hiberius/commenthide-facebook-comment-moderation?style=social&label=Star)](https://github.com/Hiberius/commenthide-facebook-comment-moderation)

### [WhatsApp Receptionist](https://github.com/Hiberius/whatsapp-receptionist) — open-source AI receptionist

The AI receptionist that books real appointments on WhatsApp. Crafted in Italy 🇮🇹 with GDPR built-in. Multi-tenant SaaS starter kit, MIT licensed, self-hostable in 30 minutes.

- **Stack**: Next.js 15 · React 19 · TypeScript strict · Supabase EU · Anthropic Claude Opus 4.7 Max · ElevenLabs · Stripe · Upstash
- **Compliance**: GDPR Article 15/17 endpoints, Italian SDI electronic invoicing, EU-only hosting
- **Status**: 369 tests passing, production-ready, 35 frontend pages, 37 API routes, 21 RLS-isolated tables

[![GitHub](https://img.shields.io/github/stars/Hiberius/whatsapp-receptionist?style=social&label=Star)](https://github.com/Hiberius/whatsapp-receptionist)

> ⭐ Star any of these repos if it's useful — I'm a one-person team and stars are how I know what to keep building.

---

## 🛠️ What I'm good at

- **Performance marketing & growth**: paid acquisition (Meta, Google, TikTok), CRO, attribution, SaaS metrics
- **Full-stack TypeScript**: Next.js, React, Node, Supabase, Postgres
- **AI integration**: Anthropic Claude, prompt engineering, agentic workflows with Claude Code
- **European compliance**: GDPR, AGCOM, Italian SDI fiscal stack

## 🌍 What I care about

- Self-hostable SaaS for European SMBs
- AI that respects privacy by default
- Italian B2B fiscal compliance done right (no half-baked SDI integrations)
- Open source as a way to validate products before raising money

## 💬 Get in touch

- 🐙 GitHub: [@Hiberius](https://github.com/Hiberius)
- 💼 LinkedIn: [christian-calabro](https://linkedin.com/in/christian-calabro)
- 🐦 X / Twitter: [@hiberius](https://x.com/hiberius)
- 📬 Email: hello@hiberius.com

---

*"Crafted in Italy. Designed for everywhere."*
