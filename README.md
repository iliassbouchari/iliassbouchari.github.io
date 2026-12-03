<div align="center">

<picture>
  <source media="(max-width: 640px)" srcset="assets/online-cv-banner-mobile.svg">
  <img src="assets/online-cv-banner.svg" width="100%" alt="Online CV: an animated A4 CV sheet scanned by a light band, with a PDF download badge and a blinking terminal cursor.">
</picture>

<img src="https://img.shields.io/badge/KIND-ONE%20PAGE%20CV-fbefd5?style=for-the-badge&labelColor=7d0000" alt="One-page CV">
<img src="https://img.shields.io/badge/PRINT-PDF%20READY-ffd98a?style=for-the-badge&labelColor=7d0000" alt="Print and PDF ready">
<img src="https://img.shields.io/badge/LANGUAGE-FRENCH%20%2B%20ENGLISH-fbefd5?style=for-the-badge&labelColor=7d0000" alt="French and English">
<img src="https://img.shields.io/badge/HOST-GITHUB%20PAGES-ffd98a?style=for-the-badge&labelColor=7d0000" alt="Hosted on GitHub Pages">
<img src="https://img.shields.io/badge/DEPENDENCIES-NONE-b30d0d?style=for-the-badge&labelColor=7d0000" alt="No dependencies">
<a href="https://iliassbouchari.github.io/"><img src="https://img.shields.io/badge/LIVE-ILIASSBOUCHARI.GITHUB.IO-ffd98a?style=for-the-badge&labelColor=7d0000" alt="Live CV"></a>
<a href="https://github.com/iliassbouchari"><img src="https://img.shields.io/badge/PROFILE-ILIASSBOUCHARI-fbefd5?style=for-the-badge&labelColor=7d0000" alt="Profile"></a>

</div>

---

## About this repo

The CV behind [iliassbouchari.github.io](https://iliassbouchari.github.io/): the version I send to recruiters, readable in the browser in under a minute, printable as a clean PDF, and identical to the file in my applications.

Where the [portfolio](https://github.com/iliassbouchari/cv-v2) explains the work in depth, this one is the summary: who I am, what I did, what I studied, what I can prove, how to reach me.

## What is on the page

| Section | Content |
|---|---|
| Header | Name, role, availability badge, location (studying in El Jadida, internship in Casablanca-Settat), contact |
| Counters | 850+ PCs managed, 5 interns supervised, 3 CCNA levels, 4 internships and jobs |
| Experience | CMC 2026 (systems and networks, 6 months), CMC 2025 (administration, 3 months), KAEFER 2024 (observation), retail 2024 |
| Education | L-CSCN S5 at FPSB, DTS Infrastructure Digitale at OFPPT CMC, first-year business administration, English studies, baccalaureate |
| Skills | Systems, networks, security, automation, as chips so the section scans in seconds |
| Certificates | The three Cisco CCNA course badges, each linking to its public Credly page |
| Languages | English B2, French A2 |
| Projects and labs | Six boxes: campus AD, domain join automation, GPO deployment, hardening, helpdesk and repairs, FortiGate introduction, each linked to its write-up |
| CV download | The PDF itself, French and English, embedded so it never 404s |
| Terminal | `help`, `whoami`, `skills`, `experience`, `certs`, `projects`, `contact`, `ls`, `cat cv.pdf`, `clear`, `sudo hire-me` |

Plus FR / EN and light / dark switches, remembered between visits, and a layout that prints properly (no chrome, no animation in the printed page).

### Visual walkthrough

<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 640px)" srcset="assets/wabi-motion/language-switch-static-mobile.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/wabi-motion/language-switch-static.svg">
  <source media="(max-width: 640px)" srcset="assets/wabi-motion/language-switch-mobile.svg">
  <img src="assets/wabi-motion/language-switch.svg" width="100%" alt="Two document layouts linked by a signal, one labeled FR and one EN. The original WABI character points to fr and en.">
</picture>

<details>
<summary>Two more visual guides</summary>

<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 640px)" srcset="assets/wabi-motion/print-to-pdf-static-mobile.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/wabi-motion/print-to-pdf-static.svg">
  <source media="(max-width: 640px)" srcset="assets/wabi-motion/print-to-pdf-mobile.svg">
  <img src="assets/wabi-motion/print-to-pdf.svg" width="100%" alt="A document sends a signal to a one-page PDF card. The original WABI character keys in the pdf export.">
</picture>

<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 640px)" srcset="assets/wabi-motion/recruiter-index-static-mobile.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/wabi-motion/recruiter-index-static.svg">
  <source media="(max-width: 640px)" srcset="assets/wabi-motion/recruiter-index-mobile.svg">
  <img src="assets/wabi-motion/recruiter-index.svg" width="100%" alt="Four indexed rows summarize the sections of the CV. The original WABI character checks the cv sections.">
</picture>

</details>

## Repo map

| File | Role |
|---|---|
| `index.html` | The CV page: markup, styles, copy in both languages, and the base64 payloads |
| `app.js` | **Shared engine**: language and theme, terminal, counters, writing-out of the CV PDF |
| `cv.b64`, `cv-en.b64` | The CV as base64 PDF, French and English |
| `rpt-*.b64` | Six PDF write-ups opened from the projects boxes |
| `favicon.svg` | Icon |

## How it is maintained

- **No build.** Edit `index.html`, commit to `main`, GitHub Pages serves it.
- **The engine is shared with the [cv-v2 portfolio](https://github.com/iliassbouchari/cv-v2) repo.** `app.js` and the `cv*.b64` payloads are the same file in both repos; only `index.html` differs. When one changes, copy it to the other in the same commit series.
- To update the CV: rebuild the PDF, base64-encode it, replace `cv.b64` (French) or `cv-en.b64` (English). The browser decodes it on click; nothing is fetched from a server.

## Scope and honesty

- **This is the same person and the same facts as the portfolio.** If a number differs between the two pages, the portfolio case study wins: that is where the report chapter and the file are linked.
- Real identifiers are replaced by placeholders in every public document (domain, IPs, hostnames, account names, supervisors).
- The CMC systems and networks internship was done with Mohamed Zegui; the 2025 CMC internship was administrative support, not systems, and is labelled as such.
- The counters are computed from the sections below them, not typed by hand.

## Other repos

[CMC Infrastructure Toolkit](https://github.com/iliassbouchari/cmc-infrastructure-toolkit) · [CSCN S5 timetable](https://github.com/iliassbouchari/cscn) · [cv-v2 portfolio](https://github.com/iliassbouchari/cv-v2) · [Profile](https://github.com/iliassbouchari)

---

<div align="center">

<a href="https://iliassbouchari.github.io/"><img src="https://img.shields.io/badge/OPEN%20THE-ONLINE%20CV-ffd98a?style=for-the-badge&labelColor=7d0000" alt="Open the online CV"></a>
<a href="https://github.com/iliassbouchari"><img src="https://img.shields.io/badge/MORE%20WORK-GITHUB.COM%2FILIASSBOUCHARI-fbefd5?style=for-the-badge&labelColor=7d0000" alt="More work on my profile"></a>

</div>
