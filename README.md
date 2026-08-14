# BaseLayerOS.ca — AIGuard Website

This repository contains the static website for **BaseLayerOS** and **AIGuard**, hosted at **https://baselayeros.ca**.  
The site provides product information, pricing, documentation, artifact delivery, and onboarding instructions for the AIGuard deterministic AI governance engine.

The website is intentionally lightweight, fast, and globally distributed through Cloudflare Pages.

## 🚀 Features

- **High‑converting landing page** for AIGuard  
- **Pricing & purchase instructions** (PayPal / Interac / Wise — no Stripe required)  
- **Documentation section** explaining installation, validation, red‑team, compliance, and dashboard usage  
- **Artifact delivery page** for paid customers  
- **Static, CDN‑accelerated hosting** via Cloudflare Pages  
- **Zero backend required** — all governance logic runs locally in the AIGuard CLI

## 📁 Project Structure

baselayeros-site/ 
├── index.html        # Main landing page 
├── styles.css        # Global styling 
└── scripts.js        # Small UX helpers (optional)

The site is fully static and can be deployed as‑is.

## 🧱 Local Development

Clone the repository:

```bash
git clone https://github.com/<your-org>/baselayeros-site
cd baselayeros-site
```

Open index.html in your browser or use a lightweight dev server:

`python3 -m http.server 8080`
