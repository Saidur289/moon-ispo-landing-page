# Moon Ifso — Landing Page & Admin Panel Master Plan

> **For Any AI Agent / Developer Picking Up This Repo:**
> Before writing any code, you **MUST** read:
> 1. This entire `plan.md`
> 2. [`./design-reference.pdf`](./design-reference.pdf) (visual Style #4 & Moon Ifso Facebook audit)
> 3. **Both bundled anti-AI-slop UI/UX skills in `.agents/skills/`:**
>    - [`.agents/skills/frontend-design/SKILL.md`](./.agents/skills/frontend-design/SKILL.md)
>    - [`.agents/skills/ui-ux-pro-max/SKILL.md`](./.agents/skills/ui-ux-pro-max/SKILL.md)

---

## 1. Project & Session Context

- **Project Name:** Moon Ifso — Single-Product Landing Page + Area-Based Delivery & Admin Panel
- **Workspace / Repo Root:** `moon-ispo` (Note: brand spelling is **Moon Ifso**)
- **Primary Visual Reference File:** [`./design-reference.pdf`](./design-reference.pdf) (located in the repo root)
- **Current Project Status:** Discovery & planning complete. **No application code has been written yet.** This repository currently holds `plan.md` and `design-reference.pdf` ready for implementation.

### How We Got Here (Session History Summary)
1. Connected to the user's live Chrome browser and thoroughly audited the client's Facebook page (**Moon Ifso** — Home, About, Reels, and all Photos).
2. Confirmed the business currently sells **one single core product** in **7 sizes** and **3 lighting colors**.
3. Aligned with the user on client-specific requirements:
   - **Area-based delivery pricing** via a **64-district Bangladesh dropdown** (each district can have its own delivery fee).
   - **Admin Panel** so the client can independently control district delivery fees, product size prices/discounts/stock, WhatsApp & payment numbers, and view orders.
   - **WhatsApp order flow** + **Manual Payment System** (`Cash on Delivery`, `bKash`, `Nagad`).
   - **Primary Bengali UI** with English brand/product/size/payment terms.
   - **Placeholder / AI-generated visuals** initially (easily replaceable once the client supplies final studio photos).
4. Explored 4 live lighting & moon lamp reference websites (*Occhio*, *Luminaire Authentik*, *Buster + Punch*, and *The Original Moon Lamp*).
5. The user selected **Style #4 (`https://www.theoriginalmoonlamp.com/`)** — a clean, bright, high-conversion D2C moon lamp storefront — documented visually in [`./design-reference.pdf`](./design-reference.pdf).
6. User confirmed the backend stack is **Laravel (PHP)**.
7. Inspected the user's animation reference site (`https://saidur289.github.io/travel-website-landing-page/`) and locked in its **GSAP 3.12.5 + ScrollTrigger + Lenis Smooth Scroll** choreography (`blurReveal` + elastic/bouncy springs) for the Moon Ifso landing page.
8. User requested **Meta (Facebook) Pixel & Ad Tracking setup** built in and controllable from `/admin/settings` so the client can paste their Pixel ID and run Facebook Ads anytime without touching code.
9. User added two bundled UI/UX skills into `.agents/skills/` (`frontend-design` from Anthropic + `ui-ux-pro-max` from `nextlevelbuilder/ui-ux-pro-max-skill`) specifically to **eliminate AI slop** and guarantee bespoke, production-grade visual polish.

---

## 2. Client Brand & Product Audit (From Facebook Page)

- **Brand Name:** **Moon Ifso**
- **Facebook Page URL:** `https://www.facebook.com/profile.php?id=61597168545547`
- **Category:** Shopping & Retail — *Premium Handmade Home Decor*
- **Followers:** `2.2K followers`
- **Location:** Dhaka, Bangladesh
- **Brand Taglines & Official Copy:**
  - Bio: `"Bring Life to your room's wall with MOON IFSO...🌕"`
  - Cover Photo: `"Handmade Moon Lamp"` • `"Bring the Moon Home ♡"`
  - Trust Pillars on Cover: **Handmade with Love** | **Premium Quality** | **Perfect Gift**
  - Price List Slogan: `"MOON IFSO — Your Satisfaction Here.."`
  - Official Bengali Copy from Posts:
    - *"শুধু একটি ল্যাম্প নয়, আপনার ঘরের সৌন্দর্যে এক নতুন মাত্রা!"*
    - *"চাঁদের মায়াবী আলোয় সাজিয়ে তুলুন আপনার প্রিয় জায়গাটি।"*
    - *"আপনার ঘরেও থাকুক এক টুকরো চাঁদ!"*
    - *"আপনার ঘরকে দিন চাঁদের মতো সৌন্দর্য!"*

### Important Product Clarification (Do Not Confuse!)
- **What the product actually is:** A **flat circular, wall-mounted, handmade 3D crater-textured Moon Lamp** surrounded by a sleek **matte black circular frame**, illuminated by a **soft LED halo backlight** (plug-in wire).
- **What it is NOT:** Do NOT depict it as a small spherical 3D-printed table ball on a wooden stand (even though Style #4's reference site sells spherical table lamps, **Moon Ifso's actual product is a wall-mounted flat 3D moon wall lamp** — see Page 3 of `design-reference.pdf`).

### Core Product Specifications & Default Price List
> **Important Override:** One Facebook graphic mentions "Delivery Charge FREE", **but the client explicitly instructed us to replace free delivery with an Area-Based (District Dropdown) Delivery Charge system controlled from the Admin Panel.**

| Size | Diameter | Default Regular Price (BDT) | Default Offer Price (Optional) | Suggested Placement |
| :--- | :--- | ---: | ---: | :--- |
| **1 FT** | 12 inch | ৳970 | — | Desk corner, bedside nook, gift |
| **1.5 FT** | 18 inch | ৳1,570 | — | Small bedroom wall, reading corner |
| **2 FT** | 24 inch | ৳2,370 | — *(Most Popular)* | Standard bedroom wall |
| **2.5 FT** | 30 inch | ৳3,370 | — | Master bedroom, study backdrop |
| **3 FT** | 36 inch | ৳4,570 | — | Living room centerpiece, sofa wall |
| **3.5 FT** | 42 inch | ৳5,970 | — | Large living room, studio / cafe |
| **4 FT** | 48 inch | ৳7,470 | — | Grand statement wall, office / lounge |

### Lighting Color Variants
1. **Warm Golden / Amber** (সোনালি ওয়ার্ম আলো — Default / Most Popular)
2. **Soft Moonlight White** (সাদা চাঁদের আলো)
3. **Cool Icy Blue** (হালকা নীলচে কুল আলো)

### Key Selling Points to Highlight
- 100% Handmade 3D Realistic Lunar Crater Texture (হাতে তৈরি বাস্তবসম্মত ৩ডি চাঁদের টেক্সচার)
- Sleek Matte Black Frame + Soft Halo LED Backlight
- Energy Saving & Long-Lasting LED
- Easy Wall Installation (সহজেই দেয়ালে লাগানো যায়)
- Perfect for Bedroom, Living Room, Office & Gifting (জন্মদিন, বিবাহবার্ষিকী বা হাউসওয়ার্মিং গিফট)

---

## 3. Design Direction — Style #4 Adaptation

Full visual screenshots and tokens are preserved in [`./design-reference.pdf`](./design-reference.pdf).

- **Reference Website:** `https://www.theoriginalmoonlamp.com/`
- **Aesthetic Philosophy:** Bright, high-trust, high-conversion D2C storefront tailored for Bangladeshi Facebook ad traffic (mobile-first!).
- **Color Palette:**
  - Page Background: `#FFFFFF` (Crisp White)
  - Subtle Card / Section Surface: `#F8FAFC` / `#FFFBEB`
  - Top Announcement Bar & Dark Accent: `#111111` (Charcoal / Pitch Black)
  - Primary Conversion CTA: `#F59E0B` (Warm Lunar Amber) / hover `#EA580C` (Vibrant Orange)
  - Discount / Popular Pills: `#EA580C` with white bold text
  - Primary Text: `#111827`, Secondary Text: `#4B5563`
  - WhatsApp Brand Accent: `#25D366`
  - bKash Accent: `#E2136E`, Nagad Accent: `#F6921E`
- **Typography:**
  - Bengali Primary: `Hind Siliguri` or `Noto Sans Bengali` (loaded via Google Fonts in `resources/views/layouts/app.blade.php`)
  - English Brand, Sizes & Pricing: `Plus Jakarta Sans` or `Inter` (with `tabular-nums` for prices)
- **Visual Assets Strategy:**
  - Generate or include high-resolution, studio-grade **wall-mounted 3D Moon Lamp** images stored cleanly in `public/images/`:
    - `hero-moon-wall.jpg` — Cozy modern dark-accent bedroom wall with glowing warm Moon Wall Lamp
    - `moon-warm.jpg`, `moon-white.jpg`, `moon-blue.jpg` — 3 lighting color preview visuals
    - `texture-closeup.jpg` — Macro close-up of handmade 3D lunar craters
    - `gallery-living.jpg`, `gallery-bedroom.jpg`, `gallery-gift.jpg` — Room decor showcase
  - Document exact image paths in `config/moonifso.php` so the client can swap in their real photos in 1 minute without touching Blade templates.

---

## 3.5. Motion & Animation System (From User's Reference Site)

- **Animation Reference URL:** `https://saidur289.github.io/travel-website-landing-page/`
- **Core Motion Libraries:**
  - **GSAP `3.12.5`** + **`ScrollTrigger`** plugin (`gsap.registerPlugin(ScrollTrigger)`)
  - **Lenis Smooth Scroll `1.1.13`** synced directly to GSAP's ticker:
    - `duration: 1.2`, `easing: (t) => Math.min(1, 1.001 - Math.pow(2, -10 * t))` (`easeOutExpo`), `smoothWheel: true`
    - `lenis.on('scroll', ScrollTrigger.update)` + `gsap.ticker.add((time) => lenis.raf(time * 1000))` + `gsap.ticker.lagSmoothing(0)`
    - Route all in-page anchor links (`#sizes`, `#order`, `#faq`, etc.) through `lenis.scrollTo(target, { offset: -80, duration: 1.4 })`
- **Accessibility Guard (Mandatory):**
  - Check `window.matchMedia('(prefers-reduced-motion: reduce)').matches` — if `true`, disable Lenis and skip entrance/scroll animations cleanly so content remains immediately visible.
- **Signature Preset — `blurReveal` (Blur-to-Clear + Bouncy/Elastic Springs):**
  - Animate from `{ opacity: 0, filter: 'blur(14px)', ...from }` to `{ opacity: 1, filter: 'blur(0px)', clearProps: 'filter', ...to }` with `ScrollTrigger` (`start: 'top 85%'`). Always set `clearProps: 'filter'` on completion to avoid permanent GPU compositing layers.
- **Section-by-Section Choreography Adapted for Moon Ifso:**
  1. **Navbar Drop-in & Scroll Glass Transition:**
     - Nav items drop in on load (`y: -24 → 0`, blur-to-clear, `duration: 0.9`, `stagger: 0.08`, `ease: 'back.out(1.8)'`).
     - On `window.scrollY > 40`, smoothly toggle translucent backdrop blur (`backdrop-blur-md` + `shadow-lg`).
  2. **Hero Entrance Timeline (`gsap.timeline()`):**
     - Hero visual settles from subtle zoom & blur (`scale: 1.18, filter: 'blur(10px)'` → `scale: 1, blur(0px)`, `duration: 2.4`, `ease: 'power3.out'`).
     - Hero copy lines stagger upward (`.hero-stagger`, `y: 44 → 0`, `blur(14px) → 0`, `duration: 1.05`, `stagger: 0.12`, `ease: 'back.out(1.7)'`).
     - **Hand-drawn SVG Underline Draw** (`strokeDashoffset: 240 → 0`, `duration: 1.1`, `ease: 'power2.inOut'`) under the key Bengali highlight phrase (e.g., *"এক টুকরো চাঁদ"*).
     - Hero highlight / quick-order card elastic spring-in from right (`x: 70, y: 20, scale: 0.88, rotate: 2, blur(18px)` → settled, `duration: 1.6`, `ease: 'elastic.out(1, 0.65)'`) + staggered inner elements (`stagger: 0.06`, `back.out(2)`).
  3. **Trust Strip & Icon Spin-Pop:**
     - Trust badges stagger up (`y: 30 → 0`, `stagger: 0.12`, `back.out(1.7)`).
     - Icons spin & pop in (`scale: 0, rotate: -45` → `scale: 1, rotate: 0`, `duration: 1.2`, `ease: 'elastic.out(1, 0.45)'`).
  4. **Automatic Section Headings Reveal:**
     - Every section's eyebrow badge + `h2` + subtitle animates in together via `blurReveal` (`y: 36 → 0`, `duration: 1`, `stagger: 0.1`, `ease: 'back.out(1.6)'`).
  5. **7-Size Pricing Cards Elastic Entrance + Click-to-Order Feedback:**
     - Cards pop in with slight tilt settle (`y: 70, scale: 0.9, rotate: 3` → `y: 0, scale: 1, rotate: 0`, `duration: 1.5`, `stagger: 0.12`, `ease: 'elastic.out(1, 0.7)'`).
     - Clicking any size card selects that size, triggers a **Lenis smooth scroll** to `#order`, fires an **elastic highlight pulse** on the Order Form card (`scale: 0.97 → 1`, `duration: 0.6`, `ease: 'elastic.out(1, 0.5)'`), and displays a sleek slide-down **Toast notification** (e.g., *"2 FT (৳2,370) সিলেক্ট করা হয়েছে — এখন অর্ডার ফর্ম পূরণ করুন"*).
  6. **Continuous Yoyo Floating Badges + Animated Number Counters:**
     - Key floating proof badges (e.g., `2.2K+ Followers`, `64 Districts`, `100% Handmade`) pop in with `elastic.out(1, 0.45)` and then continuously bob gently (`y: ±6px to ±8px`, `duration: 2.2s–2.6s`, `repeat: -1, yoyo: true, ease: 'sine.inOut'`).
     - Scroll-triggered numeric counters (`0 → 2200+`, `0 → 64`, `0 → 7`) animating smoothly (`duration: 2`, `ease: 'power2.out'`).
  7. **Why Moon Ifso Checklist & Tilted Polaroid Room Gallery:**
     - Checklist items slide in from left (`x: -34 → 0`, `duration: 0.9`, `stagger: 0.09`, `ease: 'back.out(2)'`).
     - Room decor gallery cards drop in tilted (`rotate: -22 → -6` and `24 → 6`, `scale: 0.85 → 1`, `elastic.out(1, 0.5)`) and smoothly straighten on hover (`hover:rotate-0`).
  8. **Feature Icons, Reviews, CTA Banner & Micro-Interactions:**
     - Feature card icons spin-pop (`scale: 0, rotate: -90` → `scale: 1, rotate: 0`, `elastic.out(1.1, 0.4)`).
     - Review cards stagger up (`y: 50, scale: 0.94 → 1`, `back.out(1.5)`), CTA banner elastic scales up (`scale: 0.88 → 1`, `elastic.out(1, 0.65)`), footer columns stagger in (`y: 24 → 0`).
     - Subtle CSS accents: animated dashed SVG path (`@keyframes dashFlow`), `animate-ping` / `animate-pulse` status dots on WhatsApp/Live Stock, and smooth card lift hovers (`hover:-translate-y-1.5`, `hover:shadow-xl`).
  9. **Production Cleanup Note:**
     - **Do NOT** include the reference demo's floating `"Replay GSAP / Inspect Motion"` debug bar in the production Moon Ifso website.

---

## 3.6. Mandatory UI/UX Skills & Anti-AI-Slop Standards

To prevent generic "AI slop" layouts, **both skills are bundled directly inside this repository under `.agents/skills/`** and MUST be applied during design & implementation:

1. **Anthropic `frontend-design` Skill** — [`.agents/skills/frontend-design/SKILL.md`](./.agents/skills/frontend-design/SKILL.md)
   - **Avoid AI-slop tells:** No generic identical SaaS card grids with uniform grey drop-shadows, no purple/neon gradient washes, no tracked-out `ALL-CAPS` eyebrows above every single heading, no arbitrary `01 / 02 / 03` decorative numbers on non-sequential content, no `→` arrows stuffed onto every button, and no cliché copywriting filler.
   - **Intentional visual identity:** Ground every layout choice in **Moon Ifso's real subject matter** (handmade 3D lunar wall-mounted lighting for Bangladeshi homes), work in a deliberate token-plan -> build -> screenshot-critique loop, and keep chrome quiet so the glowing Moon Lamp visuals and the conversion order form command attention.
2. **UI/UX Pro Max Skill** — [`.agents/skills/ui-ux-pro-max/SKILL.md`](./.agents/skills/ui-ux-pro-max/SKILL.md)
   - Includes searchable design intelligence (`scripts/search.py`), **`data/stacks/laravel.csv`**, **`data/stacks/html-tailwind.csv`**, `data/motion.csv`, `references/pro-rules.md`, and `references/quick-reference.md`.
   - Before coding Blade views, agents can run:
     ```bash
     python .agents/skills/ui-ux-pro-max/scripts/search.py "ecommerce lighting landing page" --design-system -p "Moon Ifso"
     python .agents/skills/ui-ux-pro-max/scripts/search.py "blade form validation" --stack laravel
     python .agents/skills/ui-ux-pro-max/scripts/search.py "checkout mobile form" --domain ux
     ```
   - **Non-negotiable quality floor (`pro-rules.md`):**
     - **SVG icons only** (Lucide / Heroicons) for UI controls — never use raw emojis as UI icons (emojis may only appear inside brand copy where authentic).
     - **Accessibility:** WCAG `4.5:1` text contrast, visible keyboard focus rings, proper `<label>` elements (never placeholder-only inputs), inline field-level error messages next to invalid inputs.
     - **Mobile Touch & Performance:** Minimum `44×44px` tap targets, `8px+` spacing between interactive pills, explicit image aspect ratios (`CLS < 0.1`), zero horizontal overflow at `375px` viewport width.
- **Brief Precedence Rule:** Whenever a general skill default conflicts with an explicit user decision in this `plan.md` (specifically: **Style #4 bright D2C aesthetic** from `design-reference.pdf` and the **Section 3.5 GSAP + ScrollTrigger + Lenis choreography**), **this brief always wins** — apply both skills to execute the chosen Style #4 + GSAP direction at studio-grade quality with zero AI slop.

---

## 4. Tech Stack & Laravel Architecture (Locked In)

> **Explicit User Requirement:** This project **MUST be built with Laravel (PHP)** — NOT Next.js/React.

### Stack
- **Backend Framework:** **Laravel 11 / 12 (PHP 8.2+)**
- **Frontend & Interactivity:** **Laravel Blade + Tailwind CSS (via Vite) + Alpine.js** (or **Livewire 3** if preferred for reactive admin tables & order form — Alpine.js + Blade is ultra-fast, lightweight, and ideal for mobile Facebook ad traffic)
- **Motion & Smooth Scroll:** **GSAP `3.12.5` + ScrollTrigger + Lenis `1.1.13`** (bundle via npm/Vite or CDN, structured cleanly in `resources/js/motion.js` for the public landing page only — keep `/admin` crisp and instant without heavy scroll choreography)
- **Database:** **MySQL** (for production / cPanel / VPS hosting) or **SQLite** (zero-config local dev — works identically via Laravel Eloquent & Migrations)
- **Icons:** Lucide icons (inline SVG / Blade components) or Heroicons
- **Admin Authentication:** Laravel built-in session authentication (e.g., `auth` middleware + custom `/admin/login` controller or Breeze) with an `is_admin` flag on `users` and a seeded default Admin account (`AdminSeeder`).

### Recommended Laravel Folder & File Map
```text
app/
├── Http/
│   ├── Controllers/
│   │   ├── LandingPageController.php        # GET / (loads sizes, 64 districts, settings)
│   │   ├── OrderController.php              # POST /orders (validates, computes totals server-side, saves order, returns WhatsApp URL)
│   │   └── Admin/
│   │       ├── AdminAuthController.php      # GET/POST /admin/login, POST /admin/logout
│   │       ├── DashboardController.php      # GET /admin (KPIs + Orders management)
│   │       ├── OrderAdminController.php     # PATCH /admin/orders/{order}/status
│   │       ├── DistrictController.php       # GET/PUT /admin/districts + POST /admin/districts/bulk-update
│   │       ├── ProductSizeController.php    # GET/PUT /admin/sizes
│   │       └── SettingController.php        # GET/PUT /admin/settings (WhatsApp, bKash, Nagad, COD, Announcement)
│   └── Requests/
│       └── StoreOrderRequest.php            # Strict server-side FormRequest validation (BD phone, TrxID when bKash/Nagad)
├── Models/
│   ├── ProductSize.php
│   ├── District.php
│   ├── Order.php
│   └── StoreSetting.php
database/
├── migrations/
│   ├── xxxx_create_product_sizes_table.php
│   ├── xxxx_create_districts_table.php
│   ├── xxxx_create_store_settings_table.php
│   └── xxxx_create_orders_table.php
└── seeders/
    ├── DatabaseSeeder.php
    ├── AdminUserSeeder.php
    ├── ProductSizeSeeder.php                # Seeds 7 sizes (1 FT ৳970 – 4 FT ৳7,470)
    ├── DistrictSeeder.php                   # Seeds all 64 Bangladesh districts (EN + BN + Division + default fees)
    └── StoreSettingSeeder.php               # Seeds default announcement, WhatsApp, COD, bKash, Nagad settings
resources/
├── views/
│   ├── layouts/
│   │   ├── app.blade.php                    # Public landing page layout (Hind Siliguri + Plus Jakarta Sans)
│   │   └── admin.blade.php                  # Clean Admin dashboard layout
│   ├── landing/
│   │   ├── index.blade.php                  # Full Style #4 Landing Page
│   │   └── partials/                        # hero, light-preview, size-cards, gallery, order-form, faq, footer
│   └── admin/
│       ├── login.blade.php
│       ├── orders/index.blade.php
│       ├── districts/index.blade.php        # 64-district searchable editor + bulk update tools
│       ├── sizes/index.blade.php            # 7-size price/offer/stock editor
│       └── settings/index.blade.php         # WhatsApp, bKash, Nagad, COD, Announcement editor
public/
└── images/                                  # Placeholder / generated wall-mounted Moon Lamp images (easily replaceable later)
```

---

## 5. Feature-by-Feature Functional Specification

### A. Public Landing Page (`/`)

1. **Top Announcement Bar (Black `#111111`):**
   - Admin-editable announcement text (default: *"🌕 হাতে তৈরি প্রিমিয়াম ৩ডি মুন ওয়াল ল্যাম্প • সারা বাংলাদেশে হোম ডেলিভারি!"*).
2. **Social Proof Micro-Bar (White, thin bottom border):**
   - `2.2K+ Facebook Followers` • `Dhaka, Bangladesh` • `100% Handmade Craftsmanship`
3. **Sticky Clean White Navbar:**
   - **MOON IFSO** lunar badge logo (inline SVG crescent/full-moon crest)
   - Smooth-scroll links: `বৈশিষ্ট্য`, `সাইজ ও দাম`, `লাইট প্রিভিউ`, `অর্ডার করুন`, `FAQ`
   - Prominent Amber/Orange button: **`অর্ডার করুন`**
4. **Hero Section (Above the Fold):**
   - Left column: Trust pill (*"PREMIUM HANDMADE HOME DECOR"*), bold Bengali headline (*"আপনার ঘরেও থাকুক এক টুকরো চাঁদ"*), concise subtitle (*"শুধু একটি ল্যাম্প নয়—চাঁদের মায়াবী আলোয় সাজিয়ে তুলুন আপনার বেডরুম বা লিভিং রুমের দেয়াল।"*), dynamic price range badge (`৳970 – ৳7,470`), primary CTA (**`এখনই অর্ডার করুন`**) + secondary **`WhatsApp-এ কথা বলুন`** button.
   - Right column: Large high-impact wall-mounted Moon Lamp hero visual with subtle ambient golden glow + floating "Handmade in BD" / "7 Sizes Available" callout pill.
5. **Interactive 3-Color Lighting Preview Section:**
   - Toggle buttons for **Warm Golden**, **Moonlight White**, and **Cool Icy Blue**.
   - Live visual frame updates glow color & lamp preview image + concise mood description so customers can pick their preferred light before ordering.
6. **7-Size Pricing Grid (`আমাদের মুন লাইট সাইজ ও দাম` — Style #4 Signature Section):**
   - Clean responsive cards (all 7 sizes `1 FT` through `4 FT`, dynamically fetched from Admin config).
   - Displays:
     - Warm orange discount badge (e.g., `-15%` if offer price is set) or **`জনপ্রিয় (Most Popular)`** badge on `2 FT`
     - Size label (`2 FT / 24 inch`), recommended room note, stock status (`In Stock` / `Out of Stock`)
     - Price (with strikethrough regular price if an offer price is active)
     - 1-click **`এই সাইজ সিলেক্ট করুন`** button that selects the size in the Order Form and smoothly scrolls down to `#order`.
7. **Why Moon Ifso & Room Decor Gallery:**
   - 6 crisp feature cards (Handmade 3D Texture, Matte Black Halo Frame, Energy Saving LED, Easy Wall Mount, Safe Packaging, Perfect Gift).
   - Clean room inspiration photo grid (Bedroom, Living Room, Gift Setup, 3D Texture Close-up).
8. **Area-Based Smart Order Form (`#order` — Core Conversion Engine):**
   - **Step 1 — Product Configuration:**
     - Size selector (all 7 sizes with live prices; out-of-stock sizes disabled)
     - Light Color selector (`Warm Golden`, `Moonlight White`, `Cool Icy Blue`)
     - Quantity stepper (`-` / `+`)
   - **Step 2 — Customer & Area-Based Delivery Info:**
     - Full Name (`আপনার নাম`)
     - Mobile Number (`মোবাইল নম্বর` — Bangladeshi `01XXXXXXXXX` validation)
     - **Searchable 64-District Dropdown (`আপনার জেলা সিলেক্ট করুন`):**
       - Supports searching in **both English and Bengali** (e.g., typing `"Dhaka"` or `"ঢাকা"`, `"Chattogram"` or `"চট্টগ্রাম"`).
       - Shows each district's live delivery charge right inside the dropdown option (e.g., `ঢাকা (Dhaka) — ৳80`).
       - Selecting a district immediately updates the live Order Summary card!
     - Full Delivery Address (`সম্পূর্ণ ঠিকানা — থানা, এলাকা, বাসা/রোড নম্বর`)
   - **Step 3 — Payment Method (Manual Setup):**
     - **Cash on Delivery (COD)** — *"পণ্য হাতে পেয়ে টাকা পরিশোধ করুন"*
     - **bKash (Manual)** — When selected, expands a clean pink-bordered instruction box displaying:
       - Admin-configured bKash Number + Account Type (e.g., Personal / Merchant) + **1-Click Copy Button**
       - Step-by-step Bengali Send Money instruction + exact payable amount
       - Required inputs: **আপনার bKash নম্বর** (`senderPhone`) and **Transaction ID (`TrxID`)**
     - **Nagad (Manual)** — Same clean orange-bordered instruction box with Admin-configured Nagad Number, 1-Click Copy Button, and required **আপনার Nagad নম্বর** + **`TrxID`** inputs.
   - **Live Order Summary Box (Sticky on Desktop):**
     - Selected Size × Quantity = **Subtotal**
     - Selected District = **Delivery Charge** (dynamically loaded from Admin Panel config)
     - **সর্বমোট (Grand Total)** in bold tabular numerals
   - **Submit Flow:**
     - Validates all fields (`POST /orders` via Laravel `StoreOrderRequest` with CSRF protection) -> saves order to database with unique Order Code (e.g. `MI-1001`).
     - Returns/shows a crisp **Order Confirmation Modal/Card** with Order Code AND automatically prepares a pre-filled **WhatsApp Order Button** (`https://wa.me/<adminWhatsapp>?text=<encodedOrderSummary>`) with a 1-click launch containing:
       - Order ID, Customer Name, Phone, District, Full Address
       - Product Size, Light Color, Quantity
       - Subtotal, District Delivery Charge, Grand Total
       - Payment Method (+ Sender Number & TrxID if bKash/Nagad)
9. **Customer Reviews, FAQ Accordion, Clean Footer & Floating WhatsApp Button:**
   - FAQ answering installation, plug/wire length, delivery timeline (Dhaka vs Outside Dhaka), safe packaging, and custom sizes.
   - Floating bottom-right **WhatsApp** quick-chat button (mirroring Style #4's floating chat button).

---

### B. Password-Protected Admin Panel (`/admin`)

Clean, modern dashboard accessible via `/admin` (with login screen at `/admin/login` or inline gate):

1. **Tab 1 — Orders (`অর্ডার ম্যানেজমেন্ট`):**
   - Summary KPI cards: Total Orders, Pending Orders, Confirmed/Delivered Orders, Total Revenue (BDT).
   - Search & filter by status (`All`, `Pending`, `Confirmed`, `Shipped`, `Delivered`, `Cancelled`).
   - Full order table showing: Order ID, Date/Time, Customer Name & Phone, District & Address, Size + Light Color + Qty, Payment Method (`COD` / `bKash` / `Nagad` + Sender Phone & `TrxID`), Subtotal + Delivery + Grand Total, and inline Status dropdown + 1-click "Message on WhatsApp" button.
2. **Tab 2 — 64 Districts Delivery Pricing (`জেলা-ভিত্তিক ডেলিভারি চার্জ`):**
   - Complete list of all **64 Districts of Bangladesh** (English + Bengali names + Division tag).
   - Instant search bar + Division filter.
   - **Bulk Update Tools:**
     - Quick-set **Dhaka** charge
     - Quick-set **Dhaka Sub-urban** (Gazipur, Narayanganj, Munshiganj, Manikganj, Narsingdi)
     - Quick-set **All Outside Dhaka** districts in 1 click
   - Individual numeric input for every single district + Enable/Disable delivery toggle per district + **Save Changes** button with toast confirmation.
3. **Tab 3 — Product Pricing (`প্রোডাক্ট ও সাইজ প্রাইসিং`):**
   - Edit all 7 sizes (`1 FT` – `4 FT`): Regular Price (`৳`), Optional Offer/Sale Price (`৳`, auto-calculates `% OFF` badge on landing page), Popular Badge toggle, and In Stock / Out of Stock toggle.
4. **Tab 4 — Payment, Contact & Marketing Pixel Settings (`পেমেন্ট, কন্টাক্ট ও পিক্সেল সেটিংস`):**
   - **Contact & Announcement:**
     - WhatsApp Order Number (with country code e.g. `8801XXXXXXXXX`)
     - Facebook Page / Messenger URL
     - Top Announcement Bar text editor
   - **Payment Methods (Manual):**
     - **bKash Settings:** Enable/Disable toggle, Number, Account Type (`Personal` / `Merchant` / `Agent`), Custom Bengali Instructions
     - **Nagad Settings:** Enable/Disable toggle, Number, Account Type (`Personal` / `Merchant` / `Agent`), Custom Bengali Instructions
     - **COD Settings:** Enable/Disable toggle + optional note (e.g., advance delivery charge note if needed)
   - **Marketing & Ad Tracking Pixels (Ready for Client Ads):**
     - **Meta (Facebook) Pixel:** Enable/Disable toggle, **Meta Pixel ID** input, optional **Facebook Domain Verification** meta tag content, and optional **Conversions API (CAPI) Access Token** + **Test Event Code** (for server-side `Purchase` deduplication when the client scales ads).
     - **Optional Extra Tracking:** Optional **TikTok Pixel ID** and **Google Tag Manager (`GTM-XXXX`)** fields so the client never needs a developer to add ad tracking later.

### C. Meta Pixel & Ad Conversion Event Tracking Specification

- **Conditional Injection (Public Landing Page Only):**
  - Inject the official Meta Pixel base script inside `<head>` of `resources/views/layouts/app.blade.php` **only when `meta_pixel_enabled` is true and `meta_pixel_id` is non-empty**.
  - **Never** load ad pixels on `/admin/*` routes.
  - Render `<meta name="facebook-domain-verification" content="...">` when configured in Admin Settings.
- **Safe Frontend Tracking Helper (`window.moonIfsoTrack(event, params, eventId)`):**
  - Safely calls `fbq('track', event, params, { eventID: eventId })` only if `typeof fbq === 'function'` (zero JS errors when Pixel is not yet configured).
- **Standard Meta E-Commerce Events Mapped to Moon Ifso:**
  1. **`PageView`** — Fired automatically on landing page load.
  2. **`ViewContent`** — Fired on landing page load (and when switching sizes/light colors) with `{ content_name: 'Moon Ifso Handmade Moon Wall Lamp', content_category: 'Home Decor', currency: 'BDT', value }`.
  3. **`InitiateCheckout`** — Fired once when the customer clicks a size card (`এই সাইজ সিলেক্ট করুন`) or selects a district in the Order Form (`{ content_ids: [sizeSlug], num_items: qty, currency: 'BDT', value: grandTotal }`).
  4. **`Purchase`** — Fired **strictly after `POST /orders` succeeds on the server**, using `eventID: order.order_code` (enabling clean browser + CAPI deduplication) and exact server-calculated `{ value: order.grand_total, currency: 'BDT', content_ids: [order.size_slug], content_type: 'product', num_items: order.quantity }`.
  5. **`Contact`** — Fired when the visitor clicks any WhatsApp CTA / floating WhatsApp button.
- **Optional Server-Side CAPI Hook (`app/Services/MetaConversionsService.php`):**
  - If `meta_capi_token` is filled in `/admin/settings`, `OrderController@store` dispatches a non-blocking server-side `Purchase` event (with matching `event_id = order.order_code` and SHA-256 hashed phone/name) so iOS/ad-blocker conversions are still captured accurately. Failure to reach Meta API must **never** block or fail an order.

---

## 6. Database Schema (Laravel Migrations) & Web Routes

### Database Tables

#### 1. `product_sizes`
| Column | Type | Notes |
| :--- | :--- | :--- |
| `id` | `bigIncrements` | Primary key |
| `slug` | `string` (unique) | `1ft`, `1-5ft`, `2ft`, `2-5ft`, `3ft`, `3-5ft`, `4ft` |
| `label` | `string` | `1 FT`, `1.5 FT`, ..., `4 FT` |
| `inches` | `string` | `12 inch`, `18 inch`, ..., `48 inch` |
| `regular_price` | `unsignedInteger` | Default `970` – `7470` |
| `offer_price` | `unsignedInteger` (nullable) | If set & `< regular_price`, shows `% OFF` badge |
| `recommended_for` | `string` | Bengali room placement note |
| `is_popular` | `boolean` (default `false`) | `true` on `2 FT` |
| `in_stock` | `boolean` (default `true`) | Disables out-of-stock sizes on landing page |
| `sort_order` | `unsignedTinyInteger` | Display order (`1`–`7`) |
| `timestamps` | `timestamps` | `created_at`, `updated_at` |

#### 2. `districts` (All 64 Districts of Bangladesh)
| Column | Type | Notes |
| :--- | :--- | :--- |
| `id` | `bigIncrements` | Primary key |
| `slug` | `string` (unique) | `dhaka`, `chattogram`, `sylhet`, ... |
| `name_en` | `string` | `Dhaka`, `Chattogram`, ... |
| `name_bn` | `string` | `ঢাকা`, `চট্টগ্রাম`, ... |
| `division` | `string` | `Dhaka`, `Chattogram`, `Rajshahi`, `Khulna`, `Barishal`, `Sylhet`, `Rangpur`, `Mymensingh` |
| `delivery_charge` | `unsignedInteger` | Editable per district from `/admin/districts` |
| `is_active` | `boolean` (default `true`) | Enable/disable delivery to this district |
| `timestamps` | `timestamps` | `created_at`, `updated_at` |

#### 3. `store_settings` (Key-Value or Single-Row JSON Config)
| Column | Type | Notes |
| :--- | :--- | :--- |
| `id` | `bigIncrements` | Primary key |
| `key` | `string` (unique) | e.g., `announcement_text`, `whatsapp_number`, `facebook_page_url`, `cod_enabled`, `cod_note_bn`, `bkash_enabled`, `bkash_number`, `bkash_type`, `bkash_instructions_bn`, `nagad_enabled`, `nagad_number`, `nagad_type`, `nagad_instructions_bn`, `meta_pixel_enabled`, `meta_pixel_id`, `meta_domain_verification`, `meta_capi_token`, `meta_test_event_code`, `tiktok_pixel_id`, `gtm_id` |
| `value` | `text` (nullable) | Setting value |
| `timestamps` | `timestamps` | `created_at`, `updated_at` |

#### 4. `orders`
| Column | Type | Notes |
| :--- | :--- | :--- |
| `id` | `bigIncrements` | Primary key |
| `order_code` | `string` (unique) | e.g., `MI-1001` |
| `customer_name` | `string` | Required |
| `customer_phone` | `string` | Required (BD `01XXXXXXXXX`) |
| `district_id` | `foreignId` (`districts`) | FK to `districts` |
| `district_name_en` | `string` | Snapshot at order time |
| `district_name_bn` | `string` | Snapshot at order time |
| `full_address` | `text` | Thana, area, house/road |
| `product_size_id` | `foreignId` (`product_sizes`) | FK to `product_sizes` |
| `size_label` | `string` | Snapshot (e.g., `2 FT`) |
| `light_color` | `string` | `warm-golden` \| `moonlight-white` \| `cool-blue` |
| `quantity` | `unsignedTinyInteger` | Default `1` |
| `unit_price` | `unsignedInteger` | Computed server-side from `product_sizes` |
| `subtotal` | `unsignedInteger` | `unit_price * quantity` (server-side) |
| `delivery_charge` | `unsignedInteger` | Computed server-side from `districts` |
| `grand_total` | `unsignedInteger` | `subtotal + delivery_charge` (server-side) |
| `payment_method` | `string` | `cod` \| `bkash` \| `nagad` |
| `sender_phone` | `string` (nullable) | Required when `payment_method` is `bkash` or `nagad` |
| `transaction_id` | `string` (nullable) | Required `TrxID` when `payment_method` is `bkash` or `nagad` |
| `status` | `string` (default `pending`) | `pending` \| `confirmed` \| `shipped` \| `delivered` \| `cancelled` |
| `timestamps` | `timestamps` | `created_at`, `updated_at` |

### Laravel Routes (`routes/web.php`)
- **Public Routes:**
  - `GET /` — `LandingPageController@index` (renders landing page with live DB sizes, active 64 districts, and settings)
  - `POST /orders` — `OrderController@store` (validates request, calculates `unit_price`, `subtotal`, `delivery_charge`, and `grand_total` **server-side** from DB, stores `Order`, returns JSON/view with `order_code` + pre-filled `whatsapp_url`)
- **Admin Routes (`prefix('admin')`):**
  - `GET /admin/login` & `POST /admin/login` — `AdminAuthController`
  - `POST /admin/logout` — `AdminAuthController@logout`
  - Protected by `auth` + `admin` middleware:
    - `GET /admin` — `DashboardController@index` (KPIs + Orders table)
    - `PATCH /admin/orders/{order}/status` — `OrderAdminController@updateStatus`
    - `GET /admin/districts` & `PUT /admin/districts` — `DistrictController@index` / `update`
    - `POST /admin/districts/bulk-update` — `DistrictController@bulkUpdate`
    - `GET /admin/sizes` & `PUT /admin/sizes` — `ProductSizeController@index` / `update`
    - `GET /admin/settings` & `PUT /admin/settings` — `SettingController@index` / `update`

---

## 7. Complete 64 Districts Seed Requirement

Seed all **64 Districts of Bangladesh** in `database/seeders/DistrictSeeder.php` across all 8 divisions (`Dhaka`, `Chattogram`, `Rajshahi`, `Khulna`, `Barishal`, `Sylhet`, `Rangpur`, `Mymensingh`) with both English (`name_en`) and Bengali (`name_bn`) labels so the searchable dropdown works effortlessly in either language.

Recommended default seed delivery charges (100% editable via `/admin/districts`):
- **Dhaka (`ঢাকা`):** `৳80`
- **Dhaka Sub-urban (`গাজীপুর`, `নারায়ণগঞ্জ`, `মুন্সীগঞ্জ`, `মানিকগঞ্জ`, `নরসিংদী`):** `৳100`
- **All Other 58 Districts:** `৳130`

---

## 8. Implementation Roadmap (For the Executing Agent)

When the user instructs to start building:

1. **Scaffold Laravel Project:** Initialize Laravel (`composer create-project laravel/laravel .` or scaffold cleanly while preserving `plan.md`, `design-reference.pdf`, and `README.md`), configure Tailwind CSS + Alpine.js via Vite, and set up `.env` (SQLite for instant local setup or MySQL per user preference).
2. **Generate Placeholder Visuals:** Create high-resolution, studio-quality **wall-mounted 3D Moon Lamp** images (Warm Golden, Moonlight White, Cool Blue, Hero Room, Texture Close-up, Living Room Gallery) in `public/images/` and map them in `config/moonifso.php`.
3. **Database Migrations, Models & Seeders:**
   - Create migrations & Eloquent models for `ProductSize`, `District`, `StoreSetting`, `Order`, and admin user column.
   - Write `DistrictSeeder` (all 64 districts EN + BN), `ProductSizeSeeder` (7 sizes `৳970`–`৳7,470`), `StoreSettingSeeder`, and `AdminUserSeeder`.
   - Run `php artisan migrate --seed`.
4. **Build Style #4 Landing Page (`/`) + Motion Engine (`resources/js/motion.js`):**
   - Implement Announcement Bar, Social Proof Strip, Sticky Navbar, Hero Banner, Interactive 3-Color Light Preview (Alpine.js), 7-Size Dynamic Pricing Cards, Craftsmanship Features, Room Gallery, **Area-Based 64-District Searchable Order Form (COD / Manual bKash / Manual Nagad + WhatsApp)**, Reviews, FAQ, Footer, Toast notifications, and Floating WhatsApp button.
   - Wire up **GSAP `3.12.5` + ScrollTrigger + Lenis `1.1.13`** (`resources/js/motion.js`) implementing every animation preset in Section 3.5 (`blurReveal`, Hero timeline + hand-drawn SVG underline, elastic size cards + click-to-order pulse, floating yoyo badges + counters, tilted polaroid room gallery, and `prefers-reduced-motion` guard).
5. **Build Admin Panel (`/admin`):**
   - Admin login gate + 4 clean navigation tabs: Orders Management, 64-District Delivery Pricing (with Search + Division Filter + Bulk Update), 7-Size Product Pricing, and Payment / WhatsApp / **Meta Pixel & Ad Tracking Settings**.
6. **Verify End-to-End:**
   - Run `npm run build` and `php artisan serve` (plus feature tests via `php artisan test`).
   - Test locally in browser (Desktop + Mobile `375px` viewport):
     - Verify GSAP + ScrollTrigger + Lenis animations play smoothly on load & scroll (no stuck `opacity: 0` or persistent blur filters, smooth anchor scroll to `#order`, elastic card pulse + toast on size click).
     - Verify Meta Pixel integration: when disabled/empty -> zero console errors; when test Pixel ID is saved in `/admin/settings` -> base pixel script & `PageView`/`ViewContent`/`InitiateCheckout`/`Purchase`/`Contact` hooks fire cleanly on `/` and are NOT injected on `/admin`.
     - Select different districts from the 64-district searchable dropdown (both EN & BN queries) and confirm live Delivery Charge & Grand Total updates.
     - Test COD, bKash (copy number + TrxID validation), and Nagad order submission + WhatsApp URL generation.
     - Log into `/admin`, update a district's delivery fee and a size's price, reload `/`, and verify the live landing page reflects the new values immediately.
     - Confirm submitted orders appear in `/admin` and status updates persist across reload.

---

## 9. Important Notes & Constraints for Future Agents

- **Laravel Only:** The user explicitly confirmed: *"আমি কিন্তু এটা Laravel দিয়ে করবো।"* — build the entire application in Laravel (PHP + Blade + Tailwind CSS + Alpine.js/Livewire + Eloquent).
- **Do NOT fabricate real client contact numbers as final:** Use clearly marked placeholder numbers in `StoreSettingSeeder` (e.g., `8801700000000` for WhatsApp/bKash/Nagad) and highlight to the user that the client should update them from `/admin/settings`.
- **Keep `design-reference.pdf` and `plan.md` intact** in the repository root unless the user explicitly asks to remove them.
- **Server-side price calculation is mandatory:** Never trust `subtotal`, `delivery_charge`, or `grand_total` sent from the browser—always compute them in `OrderController@store` from the live `product_sizes` and `districts` tables.
- **Mobile-first UX:** 85%+ of Bangladeshi Facebook ad traffic orders from mobile phones; test the 64-district searchable dropdown and payment boxes carefully at `375px` width.
