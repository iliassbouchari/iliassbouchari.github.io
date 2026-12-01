<picture>
  <source media="(max-width: 640px) and (prefers-reduced-motion: no-preference)" srcset=".github/readme-art/mobile.gif">
  <source media="(max-width: 640px)" srcset=".github/readme-art/mobile.png">
  <source media="(prefers-reduced-motion: no-preference)" srcset=".github/readme-art/desktop.gif">
  <img src=".github/readme-art/desktop.png" width="100%" alt="Online CV. Iliass’s full-length WABI portrait beside a bilingual print record.">
</picture>

# Online CV

**Iliass Bouchari · Systems and networks · French / English**

[Open the online CV](https://iliassbouchari.github.io/) · [Explore the project write-ups](https://iliassbouchari.github.io/cv-v2/#featured)

For an application copy, open the CV, choose **FR** or **EN**, then use its PDF download. For a quick review, the browser version puts the experience, education and Cisco credentials on one page.

## About the CV

The CV behind [iliassbouchari.github.io](https://iliassbouchari.github.io/): the version I send to recruiters, readable in the browser in under a minute, printable as a clean PDF, and identical to the file in my applications.

Where the [portfolio](https://github.com/iliassbouchari/cv-v2) explains the work in depth, this one is the summary: who I am, what I did, what I studied, what I can prove, how to reach me.

## CV sections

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

## Repository guide

| File | Role |
|---|---|
| [`index.html`](index.html) | The CV page: markup, styles, copy in both languages, and the base64 payloads |
| [`app.js`](app.js) | **Shared engine**: language and theme, terminal, counters, writing-out of the CV PDF |
| [`cv.b64`](cv.b64), [`cv-en.b64`](cv-en.b64) | The CV as base64 PDF, French and English |
| `rpt-*.b64` | Six PDF write-ups opened from the projects boxes |
| [`favicon.svg`](favicon.svg) | Icon |

## Maintaining the CV

- **No build.** Edit `index.html`, commit to `main`, GitHub Pages serves it.
- **The engine is shared with the [cv-v2 portfolio](https://github.com/iliassbouchari/cv-v2) repo.** `app.js` and the `cv*.b64` payloads are the same file in both repos; only `index.html` differs. When one changes, copy it to the other in the same commit series.
- To update the CV: rebuild the PDF, base64-encode it, replace `cv.b64` (French) or `cv-en.b64` (English). The browser decodes it on click; nothing is fetched from a server.

## Scope and attribution

- **This is the same person and the same facts as the portfolio.** If a number differs between the two pages, the portfolio case study wins: that is where the report chapter and the file are linked.
- Real identifiers are replaced by placeholders in every public document (domain, IPs, hostnames, account names, supervisors).
- The CMC systems and networks internship was done with Mohamed Zegui; the 2025 CMC internship was administrative support, not systems, and is labelled as such.
- The counters are computed from the sections below them, not typed by hand.

## Related repositories

[CMC Infrastructure Toolkit](https://github.com/iliassbouchari/cmc-infrastructure-toolkit) · [CSCN S5 timetable](https://github.com/iliassbouchari/cscn) · [cv-v2 portfolio](https://github.com/iliassbouchari/cv-v2) · [Profile](https://github.com/iliassbouchari)
