# US Education

A static, black-and-white course-plan site for several college programs: Los Angeles City College (LACC), Glendale Community College (GCC), California State University, Los Angeles (CSULA), and Arizona State University (ASU).

**Live site:** https://nattapongsindhu.github.io/us-education/

![HTML](https://img.shields.io/badge/HTML-handwritten-000000?style=flat-square)
![CSS](https://img.shields.io/badge/CSS-one%20stylesheet-000000?style=flat-square)
![No JavaScript](https://img.shields.io/badge/JavaScript-0%25-000000?style=flat-square)
![No build step](https://img.shields.io/badge/build-none-000000?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-000000?style=flat-square)

## Tabs

The header brand is **USEducation**. The navigation order is:

| # | Tab | File |
| --- | --- | --- |
| 1 | GCC(Pilot) | `gcc-pilot.html` |
| 2 | ASU(Pilot) | `asu-pilot.html` |
| 3 | LACC(Cyber) | `lacc-cyber.html` |
| 4 | CSULA(CIS) | `csula-cis.html` |
| 5 | LACC(EE) | `lacc.html` |
| 6 | CSULA(EE) | `csula.html` |
| 7 | About | `about.html` |

## Pages

| Page | Program | Coverage | Units | Current state |
| --- | --- | --- | --- | --- |
| `gcc-pilot.html` | A.S. in Pilot Training, Glendale Community College | 2019 Fall to 2026 Spring course history | 88.5 | Completed coursework history, not a future plan |
| `asu-pilot.html` | B.S. in Professional Flight, Arizona State University | 2027 Fall to 2030 Spring, six terms | 66.0 listed | Remaining-plan draft; not an official ASU audit |
| `lacc-cyber.html` | A.S. in Cybersecurity, Los Angeles City College | 2026 Winter to 2027 Spring | 63.0 | Six-term plan |
| `csula-cis.html` | B.S. in Computer Information Systems, Cybersecurity option, CSULA | 2027 Fall to 2029 Spring | 60.0 | Four-term upper-division plan; lower-division core assumed transferred |
| `lacc.html` | A.S. in Engineering, Los Angeles City College | 2027 Winter to 2028 Spring | 49.0 | Six-term plan; also the site's default page |
| `csula.html` | B.S. in Electrical Engineering, CSULA | 2028 Fall to 2030 Spring, junior and senior year | 59.0 | Four-term transfer plan |
| `about.html` | Site description and disclaimer | n/a | n/a | Still uses legacy "BS Engineering" wording and describes only the LACC and CSULA plans |

## Current state

- The site brand in the header of all six plan pages is **USEducation**. Some page titles and footers still contain the older "BS Engineering" label.
- Every page is hand-written HTML with one stylesheet. There is no framework, build step, JavaScript, or tracking.
- Term tabs are plain anchor links; the selected term is shown with CSS `:target`, so the site works without JavaScript.
- Tables become stacked, labelled cards under 760 px. Dark mode follows the OS setting.
- `index.html` redirects to `lacc.html`, so the site root opens the LACC Engineering plan.
- `asu-pilot.html` is a planning draft. Its 66.0 units are listed ASU requirement units, not an official remaining-credit total or degree audit. Transfer credit, GE completion, prerequisites, and specific equivalencies still require ASU evaluation.
- A local, unpublished draft adds transfer-review annotations and a MyPath2ASU transfer-guide link to `asu-pilot.html`. Those annotations are not on the live site and are not part of the committed page.
- A proposed conversion of the ASU(Pilot) tab into an SJSU(Pilot) plan was cancelled before any site files were changed. There is no SJSU page or SJSU course data in this repository.
- `about.html` has not been updated for the full seven-tab site or the current unit totals.

## Files

| File | Purpose |
| --- | --- |
| `gcc-pilot.html` | GCC Pilot Training course history |
| `asu-pilot.html` | ASU Professional Flight remaining plan and transfer notes |
| `lacc-cyber.html` | LACC Cybersecurity plan |
| `csula-cis.html` | CSULA Computer Information Systems (Cybersecurity option) plan |
| `lacc.html` | LACC Engineering plan and default page |
| `csula.html` | CSULA Electrical Engineering transfer plan |
| `about.html` | What the site is, data source, and disclaimer |
| `assets/style.css` | All styling, including the mobile card layout |
| `index.html` | Root redirect to `lacc.html` |
| `LICENSE` | MIT license |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is |

## Data

Course codes, titles, units, offered terms, and prerequisites are transcribed from plans and catalog material supplied by the project owner. The ASU plan was checked against an ASU checksheet and the MyPath2ASU transfer guide; its remaining uncertainties still require ASU evaluation. The site is static and does not update itself.

## Run locally

Open `lacc.html` in a browser, or serve the folder:

```sh
python -m http.server 8000
```

## Disclaimer

Unofficial planning aid. Not affiliated with any of the colleges or universities listed. Confirm courses, units, transfer credit, and prerequisites with the institution before enrolling.

## License

[MIT](LICENSE)
