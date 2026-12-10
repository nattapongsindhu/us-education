# US Education

A static, black-and-white course-plan site for Los Angeles City College (LACC), Glendale Community College (GCC), and California State University, Los Angeles (CSULA).

**Live site:** https://nattapongsindhu.github.io/us-education/

![HTML](https://img.shields.io/badge/HTML-handwritten-000000?style=flat-square)
![CSS](https://img.shields.io/badge/CSS-one%20stylesheet-000000?style=flat-square)
![No JavaScript](https://img.shields.io/badge/JavaScript-0%25-000000?style=flat-square)
![No build step](https://img.shields.io/badge/build-none-000000?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-000000?style=flat-square)

## Tabs

The header brand is **USEducation**, and the brand link points to `lacc.html`. The current navigation order is:

| # | Tab | File |
| --- | --- | --- |
| 1 | GCC(Pilot) | `gcc-pilot.html` |
| 2 | CSULA(AVIATION) | `csula-aviation.html` |
| 3 | LACC(Cyber) | `lacc-cyber.html` |
| 4 | CSULA(CIS) | `csula-cis.html` |
| 5 | LACC(EE) | `lacc.html` |
| 6 | CSULA(EE) | `csula.html` |
| 7 | About | `about.html` |

`csula-aviation.html` is the CSULA Aviation plan page, renamed from the old ASU-era filename. The old `asu-pilot.html` path is kept as a small redirect page so existing links keep working.

## Pages

| Page | Program | Coverage | Rows | Units | Current role |
| --- | --- | --- | --- | --- | --- |
| `gcc-pilot.html` | A.S. in Pilot Training, Glendale Community College | 2019 Fall to 2026 Spring | 22 | 88.5 | Course history, not a future plan |
| `csula-aviation.html` | B.S. in Aviation Administration, CSULA | 2027 Fall to 2029 Spring, upper-division years 3-4 only | 20 | 60.0 listed | Four-term upper-division plan with core, concentration/elective, and upper-division GE |
| `lacc-cyber.html` | A.S. in Cybersecurity, LACC | 2026 Winter to 2027 Spring | 21 | 63.0 | Six-term plan |
| `csula-cis.html` | B.S. in Computer Information Systems, Cybersecurity option, CSULA | 2027 Fall to 2029 Spring | 20 | 60.0 listed | Four-term upper-division plan; lower-division core assumed transferred |
| `lacc.html` | A.S. in Engineering, LACC | 2027 Winter to 2028 Spring | 12 | 49.0 | Six-term plan and the site's default page |
| `csula.html` | B.S. in Electrical Engineering, CSULA | 2028 Fall to 2030 Spring, junior and senior year | 21 | 59.0 | Four-term transfer plan |
| `about.html` | Site description and disclaimer | n/a | n/a | n/a | Still uses legacy "BS Engineering" wording and describes only the LACC Engineering and CSULA Electrical Engineering plans |

## Current state

- All seven pages use the **USEducation** header brand and the same seven-tab navigation in the order above.
- Every page is hand-written HTML with one stylesheet. There is no framework, build step, JavaScript, or tracking.
- Term tabs are plain anchor links; the selected term is shown with CSS `:target`, so the site works without JavaScript.
- Tables become stacked, labelled cards under 760 px. Dark mode follows the OS setting.
- `index.html` redirects to `lacc.html`, so the site root opens the LACC Engineering plan.
- The CSULA Aviation page is the former ASU(Pilot) tab. It now starts at Fall 2027 and covers only upper-division years 3-4; lower-division coursework is not shown.
- The CSULA(CIS) header summary was merged into one line: Cybersecurity option, 2027 Fall to 2029 Spring, 60.0 listed units, lower-division core assumed transferred.
- `about.html` has not been updated for the full seven-tab site, the Aviation plan, or the current unit totals. Its page title, meta description, and footer still use the older "BS Engineering" wording.
- Five of the six plan-page footers still contain the older "BS Engineering" label; the CSULA Aviation footer uses USEducation.

## Caveats

This is a planning aid, not an official transfer or degree audit.

- GCC coursework is shown as a course history based on the project owner's records. It is not proof that CSULA, or any other institution, will award credit for it.
- The CSULA Aviation plan lists 60.0 upper-division units toward a 120-unit degree. The ASSIST links on the page are general articulation references, not a personal evaluation.
- The Aviation concentration/elective choice and future term offerings still need departmental confirmation. Winter/Summer availability, online delivery, and Fall/Spring-only offerings have not been verified for 2027-2029.
- The CSULA(CIS) plan assumes the lower-division core has transferred. The page does not itemize that block credit, so the accepted amount must be confirmed with CSULA.
- Prerequisites, GE certification, transfer credit, and remaining requirements must be confirmed with the receiving institution before relying on any schedule.

## Files

| File | Purpose |
| --- | --- |
| `gcc-pilot.html` | GCC Pilot Training course history |
| `csula-aviation.html` | CSULA Aviation Administration upper-division plan |
| `asu-pilot.html` | Legacy path, redirects to `csula-aviation.html` |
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

Course codes, titles, units, offered terms, and prerequisites are transcribed from plans and catalog material supplied by the project owner. The CSULA Aviation page cites the CSULA Aviation Administration curriculum (Fall 2025), CSULA course descriptions, the Aviation semester roadmap, and ASSIST articulation for LACC and GCC to CSULA Aviation. The site is static and does not update itself.

## Run locally

Open `lacc.html` in a browser, or serve the folder:

```sh
python -m http.server 8000
```

## Disclaimer

Unofficial planning aid. Not affiliated with any of the colleges or universities listed. Confirm courses, units, transfer credit, and prerequisites with the institution before enrolling.

## License

[MIT](LICENSE)
