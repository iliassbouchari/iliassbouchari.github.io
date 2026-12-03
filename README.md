<div align="center">

<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 640px)" srcset="assets/wabi-cv/hero-static-mobile.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/wabi-cv/hero-static.svg">
  <source media="(max-width: 640px)" srcset="assets/wabi-cv/hero-mobile.svg">
  <img src="assets/wabi-cv/hero.svg" width="100%" alt="WABI waves beside an illustrated CV. Iliass Bouchari, systems, networks and cybersecurity. French and English; print-ready PDF.">
</picture>

<a href="https://iliassbouchari.github.io/"><img src="assets/wabi-cv/cta-cv.svg" alt="Open live CV" width="166"></a>
<a href="https://iliassbouchari.github.io/cv-v2/"><img src="assets/wabi-cv/cta-work.svg" alt="View case studies" width="166"></a>
<a href="https://github.com/iliassbouchari"><img src="assets/wabi-cv/cta-profile.svg" alt="GitHub profile" width="166"></a>

</div>

# Online CV

My one-page CV in **French and English**, with a printable PDF and links to my work.

## Visual walkthrough

<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 640px)" srcset="assets/wabi-cv/highlights-static-mobile.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/wabi-cv/highlights-static.svg">
  <source media="(max-width: 640px)" srcset="assets/wabi-cv/highlights-mobile.svg">
  <img src="assets/wabi-cv/highlights.svg" width="100%" alt="WABI checks three cards: 850+ PCs managed, five interns supervised, and three Cisco CCNA course badges.">
</picture>

<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 640px)" srcset="assets/wabi-cv/language-static-mobile.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/wabi-cv/language-static.svg">
  <source media="(max-width: 640px)" srcset="assets/wabi-cv/language-mobile.svg">
  <img src="assets/wabi-cv/language.svg" width="100%" alt="WABI points between French and English editions of the CV.">
</picture>

<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 640px)" srcset="assets/wabi-cv/pdf-static-mobile.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/wabi-cv/pdf-static.svg">
  <source media="(max-width: 640px)" srcset="assets/wabi-cv/pdf-mobile.svg">
  <img src="assets/wabi-cv/pdf.svg" width="100%" alt="WABI points along the flow from the web CV to the one-page printable PDF.">
</picture>

<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 640px)" srcset="assets/wabi-cv/terminal-static-mobile.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/wabi-cv/terminal-static.svg">
  <source media="(max-width: 640px)" srcset="assets/wabi-cv/terminal-mobile.svg">
  <img src="assets/wabi-cv/terminal.svg" width="100%" alt="WABI types on a laptop next to examples from the live CV terminal: help, projects and cat cv.pdf.">
</picture>

[Infrastructure toolkit](https://github.com/iliassbouchari/cmc-infrastructure-toolkit) · [CSCN timetable](https://github.com/iliassbouchari/cscn)

<details>
<summary>Source files and maintenance</summary>

- `index.html`: page content, layout, education, experience and links.
- `app.js`: theme, language, terminal and original PDF viewer. Shared with [the portfolio](https://github.com/iliassbouchari/cv-v2).
- `cv.b64`, `cv-en.b64`: French and English PDF payloads. `rpt-*.b64`: project write-ups.
- No build step. Update the source on `main` for GitHub Pages. Keep shared engine and CV payloads in sync with the portfolio.
- Campus systems and networks work was co-authored with Mohamed Zegui. The 2025 CMC internship was administrative. Public write-ups use placeholders for internal identifiers.

</details>
