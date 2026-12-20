# MedSite Studio — Healthcare Web Agency

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Responsive](https://img.shields.io/badge/Responsive-Yes-34C47C?style=flat)
![RTL](https://img.shields.io/badge/Arabic_RTL-Yes-34C47C?style=flat)

A healthcare web agency website for physicians, clinics and hospitals, built as a portfolio project. The agency sells bilingual clinic websites with appointment booking and local SEO, and the site proves it with a fully working clinic demo inside the page: visitors can search doctors, pick a department, book an appointment and switch the whole experience between English and Arabic right-to-left.

**Live demo:** [View the live site](https://muse.ai/s/medsite-studio-healthcare-agency-xpxm6xyxozkxpuxzxp/CFKeCsOejnjEQFPqK6aCEey3GzrDQO2dg8FHNbRNx9Y) | **Live Site:** https://kinzaliaqat80.github.io/medsite-studio-healthcare-agency/

> Demo note: MedSite Studio, Al Noor Family Clinic, the doctors, prices and results shown are sample portfolio content. Booking, forms and the quote calculator run in the browser only; no data is sent anywhere and nothing is charged.

## Screenshots

| Home | Work |
| --- | --- |
| ![Home page with layered hero collage and working booking preview](screenshots/01-home.png) | ![Work page with clinic project filter and search](screenshots/02-work.png) |

| Live Clinic Demo | Arabic RTL |
| --- | --- |
| ![Live clinic demo with doctor search and booking](screenshots/03-live-clinic-demo.png) | ![Home page switched to Arabic right-to-left layout](screenshots/04-arabic-rtl.png) |

| Pricing | Mobile |
| --- | --- |
| ![Pricing packages with one-time and monthly care toggle](screenshots/05-pricing.png) | ![Mobile home page with sticky call to action bar](screenshots/06-mobile-home.png) |

## Key features

- **English / Arabic RTL toggle** — one switch mirrors the whole layout right-to-left with Arabic navigation, headings and buttons set in IBM Plex Sans Arabic.
- **Live clinic demo** — a complete clinic website inside the page: doctor search and department filter, doctor profiles with availability, appointment booking with date and time selection and a confirmation reference, insurance checker and a WhatsApp panel.
- **Working hero booking preview** — the clinic preview card on the home page takes a real date and time selection and confirms with a reference.
- **Work portfolio** — 8 clinic projects with specialty filter (Dental, Dermatology, Pediatrics, Family, Hospital), search and project detail modals showing results.
- **Specialty templates** — reusable template designs per specialty, with preview modals.
- **Pricing and quote calculator** — three packages with one-time build / monthly care plan toggle, plus a calculator that estimates a quote from pages, languages and booking needs.
- **Services, results and process** — numbered services index, results chart, process timeline and testimonials.
- **Contact / book a call** — validated form with call date and time selection and confirmation reference.
- **Accessibility touches** — large-text toggle, focus states, aria labels and a sticky mobile call to action bar.

## Pages

| Page | What it does |
| --- | --- |
| Home | Layered hero collage with working booking preview, stats, services index, selected work, templates strip, process, testimonials, FAQ |
| Work | 8 clinic projects, specialty filter, search, result modals |
| Services | English/Arabic RTL, appointment booking, SEO and maintenance in detail |
| Specialty Templates | Template gallery per specialty with previews |
| Live Clinic Demo | Working clinic site: doctor search, departments, booking, insurance check, WhatsApp |
| Pricing | Packages with billing toggle and quote calculator |
| About / Results | Results chart, team, timeline, testimonials |
| Contact | Book a call form with validation and confirmation |

## How the bilingual RTL works

The EN / عربي toggle sets the document direction and swaps the interface strings. Layout uses logical CSS properties, so navigation, hero collage, cards and forms mirror correctly instead of being repositioned by hand. Main interface text, navigation, headings and buttons are translated; longer body copy remains in English in this demo.

## Design system

- **Colours:** white and warm bone backgrounds, charcoal ink `#141C18`, mint green `#34C47C` as the primary accent, coral `#FF7A5C` used sparingly for highlights.
- **Typography:** Bricolage Grotesque for display headlines, Inter for body and interface, IBM Plex Mono for labels and numbers, IBM Plex Sans Arabic for Arabic text.
- **Layout:** asymmetric editorial grids, layered image collage hero, numbered section labels, ruled index rows, alternating large work rows, dark data bands and a giant outlined footer wordmark.
- **Logo:** custom M-pulse SVG mark with coral dot, used in the header, footer and favicon.

## Tech stack

| Layer | Choice |
| --- | --- |
| Markup | HTML5, semantic sections |
| Styling | CSS3, custom properties, logical properties for RTL, responsive breakpoints |
| Behaviour | Vanilla JavaScript, central `data-action` event delegation, no inline handlers |
| Fonts | Google Fonts (Bricolage Grotesque, Inter, IBM Plex Mono, IBM Plex Sans Arabic) |
| Images | Real clinic photography embedded in the file |

## Run locally

No build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Project structure

```
.
├── index.html          # the complete site (markup, styles, scripts, embedded images)
├── README.md
├── LICENSE
├── .gitignore
└── screenshots/        # checked screenshots used above
```

The site is a single self-contained HTML file (about 6.2 MB with embedded photography), so it can be hosted on any static host, including GitHub Pages, with no build step.

## Author

**Kinza L.** — WordPress Developer specialising in Elementor, WooCommerce and SEO.
Top Rated on Upwork · 100% Job Success.

Services: custom WordPress websites, Elementor design, WooCommerce stores, landing pages, website migration, speed optimisation and bug fixes.

## License

MIT — see [LICENSE](LICENSE).
