# Kline Music — Website Redesign Concept

A responsive, multi-page front-end redesign concept for Kline Music, a family-owned music store located at 2200 Sutterville Road, Sacramento, California.

This is an independent website redesign concept. It is not the official Kline Music website and is not affiliated with the business.

## 1. Live Project

- **Live Website:** https://saharrezahi34-lab.github.io/kline_music_site/
- **GitHub Repository:** https://github.com/saharrezahi34-lab/kline_music_site
- **Primary Branch:** `main`

## 2. Website Pages

| Page | File | Description |
|---|---|---|
| Home | `index.html` | Store introduction, services, business hours and review section |
| Lessons | `lessons.html` | Lesson categories, instrument helper and lesson request flow |
| Rentals | `rentals.html` | Rental rates, instrument search and rental calculator |
| Repairs | `repairs.html` | Repair information and repair request form |
| Shop in Store | `shop.html` | Instrument and accessory categories |
| About | `about.html` | Store background and story |
| FAQ | `faq.html` | Frequently asked questions |
| Visit & Contact | `visit.html` | Store address, map, hours and contact information |
| Not Found | `404.html` | Custom 404 error page |

## 3. Technologies

- HTML5
- CSS3
- Vanilla JavaScript (ES6+)
- JSON
- Git and GitHub
- GitHub Pages
- Google Fonts
- Google Maps Embed
- Google Lighthouse
- W3C Nu HTML Checker
- W3C CSS Validator

The project is a static front-end website. It does not require a JavaScript framework, build system, database, payment gateway or backend service.

## 4. Project Structure and Data Files

The project separates structured content from presentation and interaction logic.

The data files are:

- `data/hours.json` — Weekly store hours and related information.
- `data/lessons.json` — Lesson categories and instrument information.
- `data/faq.json` — Frequently asked questions and answers.
- `data/rentals.json` — Instrument rental rates used by the rental table, search and calculator.

JavaScript uses these JSON files to display the relevant information. The website should be tested to confirm that the data files load correctly and that appropriate fallback behavior is available when a request fails.

## 5. Website Features

The redesign includes the following intended functionality:

- Responsive desktop, tablet and mobile layouts.
- Responsive navigation with keyboard support.
- Home page with a dedicated hero section and store introduction.
- Instrument and accessory categories.
- Lesson category filtering.
- Instrument suggestion helper.
- Multi-step lesson request form with a review screen.
- Instrument rental rate table.
- Rental search and calculator.
- Repair request form with file validation and image previews.
- FAQ accordion.
- Store hours and open/closed status.
- Google Maps embed.
- Search-engine metadata and structured business information.
- Local image assets and descriptive alternative text.

Actual functionality should be confirmed through browser testing of the published website.

## 6. Instructor Review — Nine Reported Correction Categories

The following categories summarize the nine correction areas identified in the instructor's review.

1. **README and Project Evidence:** Maintain complete project documentation, remove unfinished notes and provide an accurate evidence index.
2. **Sitemap and robots.txt:** Use the correct GitHub Pages domain and repository path in sitemap and robots files.
3. **Photography:** Use optimized local photographs, including images for Shop in Store cards, with appropriate credits and alternative text.
4. **Lesson Request Flow:** Provide three navigable steps and a separate summary screen before confirmation.
5. **Instrument Suggestion Helper:** Provide working rental-price links for flute, clarinet and trumpet.
6. **Home Page:** Use one primary H1 heading, include the required review section, and provide the correct favicon and social-sharing metadata.
7. **SEO:** Provide page descriptions of at least 140 characters, canonical URLs, absolute HTTPS social-sharing image URLs and complete structured business information, including geographic coordinates.
8. **Data Organization:** Keep business hours, lessons, FAQs and rental information in separate JSON files.
9. **After Screenshots:** Include six final screenshots covering the Home, Shop and Rentals pages.

These categories describe the instructor's requested corrections. Their completion should be confirmed against the final source code and live website rather than assumed from this documentation alone.

The original fifteen-item project brief must also be checked separately before claiming that every original requirement has been satisfied.

## 7. Performance and Validation Evidence

### Lighthouse

Lighthouse reports are stored in:

- `Screenshot/Lighthouse/Mobile.jpeg`
- `Screenshot/Lighthouse/Desktop.jpeg`

The reports should be interpreted according to their actual capture dates and test conditions. Lighthouse scores can vary between runs and should not be treated as guaranteed results.

The latest submitted screenshots should be used as the evidence for the final version of the website.

### W3C HTML Validation

The HTML validation evidence is stored in:

- `Screenshot/W3C/1.jpeg`

The recorded Home page validation result from December 16, 2026 reported no errors or warnings.

A fresh validation should be performed after any subsequent HTML changes.

### W3C CSS Validation

The published stylesheet should be checked with the W3C CSS Validator. The result should be documented using the actual validation output.

No unverified CSS validation result is claimed here.

## 8. Screenshots and Recording

Project evidence is organized in the `Screenshot/` directory.

| Folder | Contents |
|---|---|
| `Screenshot/Befor/` | Before redesign screenshots |
| `Screenshot/After/` | Six final After screenshots |
| `Screenshot/Lighthouse/` | Desktop and mobile Lighthouse reports |
| `Screenshot/W3C/` | W3C HTML validation evidence |
| `Screenshot/Recording/` | Website demonstration recording |

The six After screenshots cover:

1. Home — Desktop
2. Home — Mobile
3. Shop — Desktop
4. Shop — Mobile
5. Rentals — Desktop
6. Rentals — Mobile

The Before folder contains four screenshots.

The Recording folder contains the website demonstration recording.

Only evidence files actually included in the repository should be considered submitted.

## 9. Photography and Credits

Website photographs are stored locally in:

`assets/images/`

Optimized WebP images are used where appropriate to reduce image file sizes and improve loading performance.

Photo sources, photographer names and applicable license information should be documented in:

`CREDITS.md`

All local image paths should be checked to ensure that no image is missing or broken.

## 10. Local Development

To run the website locally:

1. Clone or download the GitHub repository.
2. Open the project folder in Visual Studio Code.
3. Open PowerShell in the project root.
4. Start a local static server:

```powershell
python -m http.server 8000
```

5. Open the following address in your browser:

`http://localhost:8000`

The project does not require Node.js, npm installation, a backend or a database.

## 11. Forms and Functionality Limitations

This project is an independent front-end concept.

Forms operate as browser-side demonstrations. Form submissions are not transmitted to Kline Music and do not create actual appointments or repair orders.

Rental rates, lesson availability, business hours and appointment arrangements should be confirmed directly with the store.

The concept does not provide online checkout, payment processing, customer accounts, database storage or backend form delivery.

## 12. Credits and Quality Assurance

The project includes the following supporting documentation:

- `CREDITS.md` — Photograph sources, photographer attribution and licensing information.
- `QA_REPORT.md` — Project testing results, identified issues and verification notes.

The QA report should distinguish between:

- Issues fixed and verified.
- Changes implemented but not fully tested.
- Issues that remain unresolved.
- Tests that require a fresh live website check.

## 13. Final Quality Checklist

Before final submission, verify the following:

- [ ] All nine instructor correction categories have been checked against the final implementation.
- [ ] All fifteen original brief requirements have been checked against the original brief.
- [ ] No placeholder URLs remain.
- [ ] All required photographs load correctly.
- [ ] Image credits and licensing information are documented.
- [ ] The lesson request flow works through all three steps and its summary screen.
- [ ] Instrument helper rental links work correctly.
- [ ] All four JSON data files load successfully.
- [ ] SEO metadata and structured data are valid.
- [ ] All six final After screenshots are included.
- [ ] Before screenshots are included.
- [ ] Lighthouse reports are captured from the final published version.
- [ ] W3C HTML validation is completed.
- [ ] W3C CSS validation is completed.
- [ ] Desktop and mobile layouts are checked.
- [ ] No JavaScript console errors or broken internal links remain.
- [ ] The final README, CREDITS and QA report match the actual project files.

---

**Concept design prepared by Pooya Ai. Not the official Kline Music website.**