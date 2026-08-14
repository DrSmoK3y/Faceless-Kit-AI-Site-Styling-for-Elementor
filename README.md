# FACELESS KIT - AI SITE STYLING FOR ELEMENTOR

**AI-powered Design System & Default Kit Generator for Elementor.**

Compose accessible, mathematically balanced color palettes, typography pairings and button styles — preview them live, and apply them to Elementor's Default Kit in one click, with full rollback protection.

![Version](https://img.shields.io/badge/version-1.0.0-indigo) ![License](https://img.shields.io/badge/license-GPL--2.0%2B-green) ![WordPress](https://img.shields.io/badge/WordPress-5.8%2B-blue) ![PHP](https://img.shields.io/badge/PHP-7.4%2B-purple) ![Elementor](https://img.shields.io/badge/Elementor-Required-92003B)

---

## ✨ Why This Plugin?

Building a consistent, accessible brand theme in Elementor usually means hours of manual tweaking in the Site Settings — colors, fonts, buttons, contrast checks. **Elementor AI Kit Composer** automates the entire workflow:

1. **Describe** your brand (industry, vibe, tone) — or pick a curated preset.
2. **Generate** a complete Design Blueprint (palette + typography + buttons + viewports).
3. **Preview** it instantly in a rich live canvas — or on your *actual* front page.
4. **Apply** it to Elementor's Default Kit with one click.
5. **Roll back** anytime — every apply is automatically snapshotted.

---

## 🚀 Key Features

### 🎨 Intelligent Kit Generation
- **OpenRouter AI integration** — works with Claude, GPT-4o, Gemini, DeepSeek, Llama and more.
- **Built-in Design Intelligence Engine** — no API key? No problem. A local heuristic engine with 10 curated color tones × 6 typography pairings generates kits instantly, with zero external calls.
- **Custom Primary Color** — enter your exact brand color and the engine derives a full combination: dark shades, complementary accent, surfaces, borders, hover and button states.

### 🛡️ Accessibility First (WCAG AA)
- Every generated kit is validated against **WCAG AA contrast rules**.
- Text colors are auto-corrected when contrast falls below 4.5:1.
- Live contrast readouts (Text/BG and Button ratios) in the preview.

### 👁️ Rich Live Previews
- **Design Canvas** — full-page simulation: navbar, hero, badges, buttons, feature cards, forms and footer, all themed in real time.
- **Live Front-Page Preview** — loads your *real* website in a secure sandboxed frame and simulates the kit on top of it (Elementor global colors, fonts, headings & buttons), with desktop / tablet / mobile toggles.

### 🧩 Curated Preset Library
- Pre-engineered, contrast-certified design systems (Corporate, Luxury, Healthcare, Food & Hospitality, Creative Agency and more).
- Category filtering, palette swatches, font pairing specs and **1-Click Apply**.

### 🔄 Rollback Protection
- An automatic snapshot of your Elementor Default Kit is saved **before every apply**.
- Restore any snapshot with one click — experiment fearlessly.

### 🧰 Developer Friendly
- Export or copy the generated **JSON Blueprint** for reuse or version control.
- Drop your own presets into `/presets` as simple JSON files.
- Optional debug logging and Elementor CSS cache clearing built in.

---

## 📋 Requirements

| Requirement | Version |
|---|---|
| WordPress | 5.8+ |
| PHP | 7.4+ |
| Elementor | Free or Pro |
| OpenRouter API key | *Optional* (local engine works without it) |

---

## 📥 Installation

1. Upload the plugin folder to `/wp-content/plugins/` (or upload the ZIP via **Plugins → Add New**).
2. Activate **Elementor AI Kit Composer** through the Plugins screen.
3. Go to **Elementor → AI Kit Composer** in your admin menu.
4. *(Optional)* Add your OpenRouter API key under **Settings & API** for AI-powered generation.

---

## 🧭 Quick Usage

- **Generate a kit:** Fill in the brand questionnaire → *Generate Kit with AI* (or *Instant Smart Kit* without an API key).
- **Use your brand color:** Set a *Custom Primary Color* — the full palette is derived automatically.
- **Apply:** Hit *Apply to Elementor Default Kit* — global colors, typography, headings and buttons update site-wide.
- **Preview your real site:** *Start Live Preview* opens your front page with the kit simulated on top (admin-only, secure temporary token).
- **Undo:** Open *Snapshots & Rollback* and restore any previous state.

---

## 🔐 Security & Privacy

- All actions require administrator permissions (`manage_options`) and nonce verification.
- Live front-page previews use a short-lived (15 minute) token and are **never visible to visitors**.
- API keys are stored locally in your database and sent only to OpenRouter.
- No telemetry, no tracking, no data collection.

---

## 🗂️ Project Structure

```
faceless-kit/
├──faceless-kit.php   # Main plugin bootstrap
├── uninstall.php                   # Clean removal of plugin data
├── readme.txt
├── assets/
│   ├── css/admin-style.css         # Admin UI (solid, clean, no gradients)
│   └── js/admin-app.js             # Admin app: previews, AJAX, live simulation
├── includes/
│   ├── class-admin.php             # Menu, assets, localization
│   ├── class-rest-api.php          # Secure REST endpoints
│   ├── class-openrouter-client.php # AI client + local design engine
│   ├── class-validator.php         # Sanitization & WCAG contrast rules
│   ├── class-kit-manager.php       # Applies blueprints to Elementor kits
│   ├── class-kit-mapper.php        # Blueprint → Elementor settings mapping
│   ├── class-preset-manager.php    # Preset library loader & normalizer
│   ├── class-preview-injector.php  # Live front-page theme simulation
│   ├── class-rollback-manager.php  # Snapshots & restore
│   └── class-logger.php            # Optional debug logging
├── presets/                        # Drop-in JSON design presets
└── templates/
    └── admin-view.php              # Admin screen template
```

---

## ❓ FAQ

**Do I need an API key?**
No. Without a key, the built-in Design Intelligence Engine generates kits locally. An OpenRouter key unlocks full AI generation.

**Will it break my existing design?**
No. A snapshot is saved before every apply, and you can restore it in one click.

**Which fonts are supported?**
A curated whitelist of 20 popular Google Fonts (Inter, Montserrat, Playfair Display, Plus Jakarta Sans, Outfit, EB Garamond, and more).

**Does it work with any theme?**
Yes — kits are applied to Elementor's Default Kit (Global Colors & Typography), which Elementor widgets consume site-wide.

---

## 📄 License

GPL-2.0+ — free to use, modify and distribute.

*Elementor AI Kit Composer is an independent project and is not affiliated with, endorsed by, or sponsored by Elementor Ltd. or OpenRouter.*
