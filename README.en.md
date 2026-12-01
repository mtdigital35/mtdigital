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
6. **All-in-One Bundle Package:** Turnkey package combining all services at a bundled price.

---

## 3. Repository Structure

```text
MT DIGITAL/
├── index.html      # Complete application (HTML5 + CSS3 + Vanilla JS + SVG Logo/Favicon + QR Generator)
├── README.md       # Turkish comprehensive project documentation
└── README.en.md    # English comprehensive project documentation (this file)
```

### Architectural Principles (Critical)
* **Single-File Architecture:** Everything lives inside `index.html` (4,530 lines, ~190 KB). No external CSS frameworks (Tailwind/Bootstrap), JS libraries, CDN scripts, or build tools (Webpack/Vite/Node) are required at runtime.
* **Zero-Effort Deployment:** Even a non-technical owner can publish the entire site by uploading `index.html` alone to GitHub Pages or any static web host.
* **Alternating Section Rhythm:** Sections alternate cleanly between `class="section"` and `class="section section-alt"` for visual hierarchy.

---

## 4. Page Sections & Flow

| Order | Selector / ID | Class | Purpose |
| :--- | :--- | :--- | :--- |
| Top | `header.navbar` | Sticky Header | Geometric SVG logo, desktop nav (`6` links), `Teklif Al` CTA, and `#mobileDrawer` mobile menu |
| 1 | `section.hero` | `hero` | Hero headline, 3 primary CTAs, and 4 highlight stats (`%100`, `Tek Tık`, `5 Yıldız`, `7/24`) |
| 2 | `#hizmetlerimiz` | `section` | 6 service cards (5 core services + `Tüm Hizmetler Tek Pakette — Özel Fiyat Al`), interactive sector strip (`.sector-strip`), and 6 live client jump chips |
| 3 | `#portfolyo` | `section section-alt` | 3 live embedded QR Menu `iframe` previews with loading spinners, full-screen modal trigger, and external link |
| 4 | `#iban-kartlari` | `section` | 3 live embedded QR IBAN `iframe` previews with loading spinners, full-screen modal trigger, and external link |
| 5 | `#nfc-demo` | `section section-alt` | Interactive NFC/QR smart card simulator (Google Review, Instagram, WhatsApp) |
| 6 | `#kendin-dene` | `section` | Live custom card preview studio where visitors type their business name and preview a card with a real scannable SVG QR code |
| 7 | `#nasil-calisir` | `section section-alt` | 4-step turnkey delivery workflow |
| 8 | `#paketler` | `section` | 3 popular bundle tiers (*Başlangıç*, *Esnaf Büyüme*, *Tam Dijital*) that auto-populate the quote form |
| 9 | `#sss` | `section section-alt` | 5-item accessible FAQ accordion |
| 10 | `#neden-biz` | `section` | 8 business value/savings cards + *Classic Method vs. MT Digital* comparison banner |
| 11 | `#iletisim` | `section section-alt` | 2 phone cards (Call, WhatsApp, Copy, `.vcf` Save Contact), switchable live WhatsApp QR card (`Hat 1` / `Hat 2`), and multi-select WhatsApp quote builder |
| Bottom | `footer.footer` + Modal + Dock | Footer / Overlays | Copyright footer, full-screen preview modal (`#previewModal`), floating quick dock (`.floating-dock`), and toast notifications (`#toastNotice`) |

---

## 5. Live Customer Projects (`iframe` Embeds)

### QR Digital Menus (`#portfolyo`)
1. **Bizim Dönerci Musa Usta:** `https://murotos.github.io/bizimdonercimusaustamenu/bizim-donerci-musa-usta-menu.html`
2. **Enko'nun Yeri:** `https://murotos.github.io/enkomenu/enko-menu.html`
3. **Can Pide Buca:** `https://murotos.github.io/canpidemenu/`

### QR IBAN Cards (`#iban-kartlari`)
1. **Tolga Doğan — QR IBAN Kartı:** `https://mtdigital35.github.io/tolgadoganiban/`
2. **Perde Evi — QR IBAN Kartı:** `https://mtdigital35.github.io/perdeeviban/`
3. **Hero Gym — QR IBAN Kartı:** `https://mtdigital35.github.io/herogymiban/`

---

## 6. Contact Lines

* **MT Digital Line 1:** `0533 694 02 51` (`+905336940251` / `https://wa.me/905336940251`)
* **MT Digital Line 2:** `0553 983 76 25` (`+905539837625` / `https://wa.me/905539837625`)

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

### SEO & Metadata
* Open Graph (`og:type`, `og:locale`, `og:site_name`, `og:title`, `og:description`) and Twitter Card meta tags.
* Inline `data:image/svg+xml` Favicon matching the geometric MT Digital brand logo.
* JSON-LD (`ProfessionalService`) structured data block.

### Pure-JS QR Encoder & Key Functions
* `createQrMatrix(text)` & `renderQrSvg(containerEl, text)`: Implements ISO/IEC 18004 Byte mode for **Versions 1–5 (ECC Level L)** completely client-side (GF(256) Reed-Solomon ECC, 8-mask penalty scoring, BCH(15,5) format bits) and renders crisp `<svg>` QR codes with a white quiet zone.
* `openFullPreview(url, title)` / `closeFullPreview()`: Controls the full-screen project preview modal.
* `selectServiceAndScroll(serviceValue)`, `selectPackageAndScroll(serviceValues)`, `selectAllServicesAndScroll()`: Syncs service/package/demo/studio selections directly into `#whatsappQuoteForm` checkboxes and smoothly scrolls to `#iletisim`.
* `buildValidatedQuoteMessage()`: Shared validation and WhatsApp message formatter used by both form submission and the "Copy Message" (`#copyQuoteBtn`) action.
* `renderNfcPreview(modeKey, animateTap)`: Drives the interactive `#nfc-demo` phone simulator.
* `renderStudioCard()` & `applySectorDemo(sampleName, cardType)`: Drives the `#kendin-dene` live custom card studio and generates real `wa.me` QR codes.
* `downloadVCard(label, phone)`: Generates and downloads a `.vcf` vCard contact file via `Blob`.
* `renderContactWaQr(lineNumber)`: Renders the scannable Line 1 / Line 2 WhatsApp QR code in `#iletisim`.
* `copyText(text, successMsg)` & `showToast(text)`: Clipboard writer (`navigator.clipboard` with `execCommand` fallback) and toast feedback.

---

## 8. Guidelines for Developers & AI Agents

Anyone (human or AI) modifying this repository should follow these rules:

1. **Preserve the Single-File Architecture:** Do not split CSS or JS into external files or introduce build pipelines unless explicitly requested by the owner.
2. **Non-Destructive Changes:** Never delete existing services, live portfolio embeds, phone lines, or working interactive features unless instructed.
3. **Keep Service Value Strings Synchronized:** The `value` attributes on `input[name="selectedServices"]` inside `#servicesCheckboxGroup` must match the exact strings passed to `selectServiceAndScroll(...)`, `selectPackageAndScroll(...)`, `nfcModes[...].serviceValue`, and `studioMeta[...].service`.
4. **Respect the QR Payload Limit:** `createQrMatrix` supports Versions 1–5 ECC-L (single block, maximum **106 UTF-8 bytes**). Keep dynamic QR URLs within ~102–106 bytes.
5. **Maintain Alternating Section Backgrounds:** When adding or reordering `<section>` blocks, keep `section` and `section section-alt` alternating cleanly.
6. **No Fabricated Claims & Unique IDs:** Never invent fake customer testimonials or dead external links, and ensure every HTML `id` remains unique.
7. **Post-Edit Verification:** Validate JavaScript syntax, `JSON-LD` parsing, unique `id`s, and balanced HTML tags after any edit.

---

## 9. Deployment

No build or installation step is required:
* **Local Preview:** Open `index.html` directly in any modern browser.
* **Production Hosting:** Upload `index.html` to **GitHub Pages**, **Cloudflare Pages**, or **Netlify** for zero-cost static hosting.
