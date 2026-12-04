# MT Digital — Digital QR Menus, QR IBAN Cards, Custom Web Design & NFC/QR Solutions

> **Language / Dil:** [Türkçe](README.md) | English

This repository contains the official showcase, live portfolio, interactive product demos, and WhatsApp quote generator website for **MT Digital**. The entire project is engineered as a **single self-contained `index.html` file** with zero external runtime dependencies.

---

## 1. Purpose & Target Audience

**MT Digital** helps local businesses and merchants (cafés, restaurants, kebab/pide houses, bakeries, barbers/salons, gyms, car washes, clinics/pharmacies, and retail stores) adopt fast, zero-maintenance, contactless digital tools.

### Core Value Proposition
* **Zero Printing Costs:** Eliminate recurring print shop expenses whenever menu prices or items change; update the digital menu without reprinting QR codes.
* **Lifetime Free Static Hosting:** Built on pure HTML so sites stay online continuously without monthly server or hosting fees (e.g., via GitHub Pages).
* **A-Grade Custom Web Design:** Hand-crafted, mobile-first HTML pages that load instantaneously instead of bloated templates.
* **Higher Visibility & Social Proof:** NFC/QR smart cards drive 5-star Google Maps reviews and organic Instagram follower/engagement growth.
* **Error-Free Payments & Effortless Reach:** QR IBAN cards provide one-tap IBAN and recipient name copying, while direct WhatsApp/call links remove friction for new customers.

---

## 2. Services Offered

1. **QR-Coded HTML Digital Menus:** Categorized, mobile-first table menus that open in seconds directly in the phone browser with no app install.
2. **QR IBAN Cards:** Custom HTML payment screens where customers scan a QR code and copy the IBAN and recipient name in a single tap.
3. **Custom Business Websites & HTML Pages:** Brand-tailored, responsive websites focused on location, trust, and direct orders/contact.
4. **Google Review & Rating Cards (NFC & QR):** Contactless NFC + backup QR cards that open the business's Google Maps review screen immediately.
5. **Instagram & WhatsApp NFC/QR Cards:** Smart cards that launch the business's Instagram profile or start a WhatsApp chat without saving a phone number.
6. **QR-Coded Digital Posters:** Branded posters that connect a business, product, or campaign to a scannable QR destination.
7. **All-in-One Bundle Package:** Turnkey package combining all services at a bundled price.

---

## 3. Repository Structure

```text
MT DIGITAL/
├── index.html      # Complete application (HTML5 + CSS3 + Vanilla JS + TR/EN/DE i18n Engine + SVG Logo/Favicon + QR Generator)
├── robots.txt      # Search engine and AI crawler directive (Allow: /)
├── llms.txt        # Bilingual summary file for AI search engines (ChatGPT, Perplexity, Gemini, etc.)
├── README.md       # Turkish comprehensive project documentation
└── README.en.md    # English comprehensive project documentation (this file)
```

### Architectural Principles (Critical)
* **Single-File Core Architecture:** The entire UI and interactivity live inside `index.html` (5,241 lines, ~239 KB). No external CSS frameworks (Tailwind/Bootstrap), JS libraries, CDN scripts, or build tools (Webpack/Vite/Node) are required at runtime. `robots.txt` and `llms.txt` are lightweight root helper files for search and AI crawler discovery.
* **Zero-Effort Deployment:** Even a non-technical owner can publish the site by uploading the folder (or even `index.html` alone) to GitHub Pages or any static web host.
* **Alternating Section Rhythm:** Sections alternate cleanly between `class="section"` and `class="section section-alt"` for visual hierarchy.
* **Default Language & Language Selector:** The site always opens in **Turkish (`tr`)** by default for the primary Türkiye audience. Visitors can click **`TR | EN | DE`** (`#langSwitcher`) in the top-right header to translate the entire site into natural English (and each fresh page load starts in Turkish) and switch back to Turkish losslessly.

---

## 4. Page Sections & Flow

| Order | Selector / ID | Class | Purpose |
| :--- | :--- | :--- | :--- |
| Top | `header.navbar` | Sticky Header | Geometric SVG logo, desktop nav (`7` links), `Teklif Al` CTA, and `#mobileDrawer` mobile menu |
| 1 | `section.hero` | `hero` | Hero headline, 3 primary CTAs, and 4 highlight stats (`%100`, `Tek Tık`, `5 Yıldız`, `7/24`) |
| 2 | `#hizmetlerimiz` | `section` | 7 service cards (6 core services + `Tüm Hizmetler Tek Pakette — Özel Fiyat Al`), interactive sector strip (`.sector-strip`), and 6 live client jump chips |
| 3 | `#portfolyo` | `section section-alt` | 3 live embedded QR Menu `iframe` previews with loading spinners, full-screen modal trigger, and external link |
| 3A | `#qr-afisler` | `section` | QR-coded digital poster showcase featuring the optimized Can Pide Buca image embedded in `index.html` |
| 4 | `#iban-kartlari` | `section` | 11 live embedded QR IBAN `iframe` previews with loading spinners, full-screen modal trigger, and external link |
| 5 | `#nfc-demo` | `section section-alt` | Interactive NFC/QR smart card simulator (Google Review, Instagram, WhatsApp) |
| 6 | `#kendin-dene` | `section` | Live custom card preview studio where visitors type their business name and preview a card with a real scannable SVG QR code |
| 7 | `#nasil-calisir` | `section section-alt` | 4-step turnkey delivery workflow |
| 8 | `#paketler` | `section` | 3 popular bundle tiers (*Başlangıç*, *Esnaf Büyüme*, *Tam Dijital*) that auto-populate the quote form |
| 9 | `#sss` | `section section-alt` | 5-item accessible FAQ accordion |
| 10 | `#neden-biz` | `section` | 8 business value/savings cards + *Classic Method vs. MT Digital* comparison banner |
| 11 | `#iletisim` | `section section-alt` | One MT Digital phone card (Call, WhatsApp, Copy, `.vcf` Save Contact), fixed WhatsApp QR card, and multi-select WhatsApp quote builder |
| Bottom | `footer.footer` + Modal + Dock | Footer / Overlays | Copyright footer, full-screen preview modal (`#previewModal`), floating quick dock (`.floating-dock`), and toast notifications (`#toastNotice`) |

---

## 5. Live Customer Projects (`iframe` Embeds)

### QR Digital Menus (`#portfolyo`)
1. **Bizim Dönerci Musa Usta:** `https://murotos.github.io/bizimdonercimusaustamenu/bizim-donerci-musa-usta-menu.html`
2. **Enko'nun Yeri:** `https://murotos.github.io/enkomenu/enko-menu.html`
3. **Can Pide Buca:** `https://murotos.github.io/canpidemenu/`

### QR-Coded Digital Posters (`#qr-afisler`)
1. **Can Pide Buca — QR Menu Poster:** Optimized image embedded directly in the HTML.

### QR IBAN Cards (`#iban-kartlari`)
1. **Tolga Doğan — QR IBAN Kartı:** `https://mtdigital35.github.io/tolgadoganiban/`
2. **Perde Evi — QR IBAN Kartı:** `https://mtdigital35.github.io/perdeeviban/`
3. **Hero Gym — QR IBAN Kartı:** `https://mtdigital35.github.io/herogymiban/`
4. **Ata Midye — QR IBAN Card:** `https://mtdigital35.github.io/atamidyeiban/`
5. **Sineklik Cam Balkon Dünyası — QR IBAN Card:** `https://mtdigital35.github.io/sineklikcambalkondunyasiiban/`
6. **Emir Aktar Baharat — QR IBAN Card:** `https://mtdigital35.github.io/emiraktarbaharatiban/`
7. **Studio Neo — QR IBAN Card:** `https://mtdigital35.github.io/studioneoiban/`
8. **BATIEGE Durable Consumer Goods — QR IBAN Card:** `https://mtdigital35.github.io/batiegedayaniklituketimiban/`
9. **Mehmet Koçero Hair Club — QR IBAN Card:** `https://mtdigital35.github.io/mehmetkocerohairclubiban/`
10. **Didem Nails — QR IBAN Card:** `https://mtdigital35.github.io/didemnailsiban/`
11. **Özmen Bazaar — QR IBAN Card:** `https://mtdigital35.github.io/ozmenbazaariban/`

---

## 6. Contact Lines

* **MT Digital:** `0533 694 02 51` (`+905336940251` / `https://wa.me/905336940251`) · Email: `mtdigital35@hotmail.com`

---

## 7. Technical Details & JavaScript Architecture

### Design System (CSS `:root`)
* **Backgrounds:** `--bg-dark: #070913`, `--bg-darker: #050710`, `--bg-card: rgba(13, 17, 36, 0.82)`, `--bg-input: #0d1124`
* **Accents:** `--cyan: #00f0ff`, `--purple: #9d4edd`, `--magenta: #b5179e`, `--emerald: #10b981`, `--amber: #f59e0b`
* **Accessibility & UX:**
  * Respects `@media (prefers-reduced-motion: reduce)`.
  * Scroll-reveal transitions via `IntersectionObserver` (`.reveal-item` → `.revealed`).
  * `.iframe-loader` spinner overlays inside `.device-screen-wrap` (hidden on `load` or 6s fallback timeout).
  * `#previewModal` implements `role="dialog"`, `aria-modal="true"`, `Escape` key dismissal, backdrop click dismissal, and focus restoration (`lastFocusedElement`).

### SEO, Local/Global Traffic & Structured Data
* **Local (İzmir & Türkiye) + International SEO:**
  * Geo meta tags (`geo.region="TR-35"`, `geo.placename="İzmir, Türkiye"`) and bilingual high-intent `keywords` metadata.
  * `robots` (`index, follow, max-image-preview:large, max-snippet:-1`) directive plus root `robots.txt`.
  * Bilingual `llms.txt` for AI search engines.
* **Open Graph & Favicon:** `og:locale` (`tr_TR`), `og:locale:alternate` (`en_US`), Twitter Card tags, and inline `data:image/svg+xml` Favicon matching the geometric MT Digital brand logo.
* **Expanded JSON-LD (`@graph`):** `ProfessionalService` (İzmir, Türkiye, and Worldwide coverage + `OfferCatalog` + `Turkish`, `English`, and `German` languages) and a 5-question `FAQPage` schema for Google rich results.

### Multilingual Engine (`TR | EN | DE`) & Pure-JS Functions
* `captureTrSnapshot()` & `setLanguage(lang)`: Captures every original Turkish string/HTML/placeholder/aria/title on startup into `trSnapshot`. Clicking `EN` applies `i18nEn` across 260+ keys, updates `<title>`, `<meta name="description">`, WhatsApp links, and dynamic widgets; clicking `TR` restores original Turkish losslessly.
* **Default Load Language:** Always initializes in `'tr'` after a visitor changes it to EN or DE; fresh page loads always start in Turkish. The German dictionary covers all localized text, HTML, placeholders, accessibility labels, dynamic previews, and WhatsApp messages.
* `createQrMatrix(text)` & `renderQrSvg(containerEl, text)`: Implements ISO/IEC 18004 Byte mode for **Versions 1–5 (ECC Level L)** completely client-side (GF(256) Reed-Solomon ECC, 8-mask penalty scoring, BCH(15,5) format bits) and renders crisp `<svg>` QR codes with a white quiet zone.
* `openFullPreview(url, name, kind)` / `closeFullPreview()`: Controls the full-screen project preview modal.
* `selectServiceAndScroll(serviceKey)`, `selectPackageAndScroll(serviceKeys)`, `selectAllServicesAndScroll()`: Syncs service/package/demo/studio selections via stable `data-service-key` (`menu`, `iban`, `web`, `google`, `instagram`, `poster`) into `#whatsappQuoteForm` checkboxes and smoothly scrolls to `#iletisim`.
* `buildValidatedQuoteMessage()`: Shared validation and language-aware WhatsApp message formatter used by both form submission and `#copyQuoteBtn`.
* `renderNfcPreview(modeKey, animateTap)`: Drives the interactive `#nfc-demo` phone simulator in the active language.
* `renderStudioCard()` & `applySectorDemo(sectorKey, cardType)`: Drives the `#kendin-dene` live custom card studio and generates real `wa.me` QR codes.
* `downloadVCard()`: Generates and downloads the MT Digital `.vcf` contact file via `Blob`.
* `renderContactWaQr()`: Renders the scannable MT Digital WhatsApp QR code in `#iletisim`.
* `copyText(text, successMsg)`, `copyPhone(lineNum)` & `showToast(text)`: Clipboard writer (`navigator.clipboard` with `execCommand` fallback) and toast feedback.

---

## 8. Guidelines for Developers & AI Agents

> **MANDATORY DOCUMENTATION RULE (FOR ALL DEVELOPERS & AI AGENTS):**
> Whenever **any change, feature addition, refactor, or technical update** is made to this project, all relevant notes, new IDs/functions/files, and architectural decisions **MUST be documented in both `README.md` and `README.en.md`.** This ensures any human developer or AI assistant reading the repository always has complete, up-to-date context.

Anyone (human or AI) modifying this repository must also follow these rules:

1. **Preserve the Single-File Core:** Do not split CSS or JS out of `index.html` or introduce build pipelines unless explicitly requested (`robots.txt` and `llms.txt` are standalone crawler helper files only).
2. **Non-Destructive Changes:** Never delete existing services, live portfolio embeds, phone lines, or working interactive features unless instructed.
3. **Preserve Multilingual (`TR | EN | DE`) Coverage & Service Keys:** Tag every new visible string with `data-i18n` (or `data-i18n-html` / `data-i18n-placeholder`) and add its English and German translations to `i18nEn` and `i18nDe`. Always match form checkboxes using `data-service-key` (`menu`, `iban`, `web`, `google`, `instagram`, `poster`). The initial language on load must remain `tr`.
4. **Respect the QR Payload Limit:** `createQrMatrix` supports Versions 1–5 ECC-L (single block, maximum **106 UTF-8 bytes**). Keep dynamic QR URLs within ~102–106 bytes.
5. **Maintain Alternating Section Backgrounds:** When adding or reordering `<section>` blocks, keep `section` and `section section-alt` alternating cleanly.
6. **No Fabricated Claims & Unique IDs:** Never invent fake customer testimonials or dead external links, and ensure every HTML `id` remains unique.
7. **Post-Edit Verification & README Sync:** Validate JavaScript syntax, zero missing `i18nEn` keys, `JSON-LD` parsing, unique `id`s, and balanced HTML tags after any edit, then update both `README.md` and `README.en.md`.

---

## 9. Deployment

No build or installation step is required:
* **Local Preview:** Open `index.html` directly in any modern browser.
* **Production Hosting:** Upload `index.html` to **GitHub Pages**, **Cloudflare Pages**, or **Netlify** for zero-cost static hosting.
