# Moon Ifso — Handmade Moon Wall Lamp Landing Page & Admin Panel

Single-product high-conversion **Laravel** landing page and password-protected **Admin Panel** for **Moon Ifso** (Dhaka, Bangladesh) — featuring **64-District Area-Based Delivery Pricing**, **Manual bKash / Nagad / Cash on Delivery**, and **WhatsApp Order Integration**.

## Start Here (For Developers & AI Agents)

Before writing any code, read these files in the repository:

1. **[`plan.md`](./plan.md)** — Complete discovery context, client Facebook page audit, locked-in **Laravel** tech stack, database schema (64 Bangladesh districts + 7 product sizes + orders + settings), GSAP/Lenis motion spec, and Meta Pixel setup.
2. **[`design-reference.pdf`](./design-reference.pdf)** — 4-page visual reference of the selected **Style #4** (`theoriginalmoonlamp.com`), Moon Ifso's real Facebook product visuals, color tokens, typography, and landing page section blueprint.
3. **Bundled Anti-AI-Slop UI/UX Skills (`.agents/skills/`):**
   - **[`.agents/skills/frontend-design/SKILL.md`](./.agents/skills/frontend-design/SKILL.md)** — Distinctive visual craft & anti-AI-slop principles.
   - **[`.agents/skills/ui-ux-pro-max/SKILL.md`](./.agents/skills/ui-ux-pro-max/SKILL.md)** — Full UI/UX design intelligence (`laravel` & `html-tailwind` stack guides, accessibility & UX rules, searchable via `scripts/search.py`).

## Quick Summary
- **Stack:** Laravel (PHP 8.2+) + Blade + Tailwind CSS + Alpine.js + MySQL / SQLite
- **Motion & Animations:** GSAP `3.12.5` + ScrollTrigger + Lenis Smooth Scroll (`blurReveal` + elastic/bouncy springs, modeled after `https://saidur289.github.io/travel-website-landing-page/`)
- **Product:** Handmade 3D Wall-Mounted Moon Lamp (7 sizes: `1 FT` ৳970 – `4 FT` ৳7,470; 3 light colors)
- **Delivery:** Searchable 64-District Bangladesh dropdown with Admin-controlled per-district delivery charges
- **Checkout:** Cash on Delivery (COD) + Manual bKash / Nagad (`TrxID`) + Pre-filled WhatsApp Order
- **Ad Tracking:** Admin-configurable **Meta (Facebook) Pixel** (+ optional CAPI, Domain Verification, TikTok Pixel, GTM) with automatic `PageView`, `ViewContent`, `InitiateCheckout`, `Purchase`, and `Contact` events
- **Language:** Bengali primary + English brand/product/pricing terms
