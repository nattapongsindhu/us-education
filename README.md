# US Education

A static, black-and-white course-plan site for Los Angeles City College (LACC), Glendale Community College (GCC), California State University, Los Angeles (CSULA), and the Georgia Tech online master's programs (OMSCS, OMS Cybersecurity, OMS Analytics).

**Live Website:** https://nattapongsindhu.github.io/us-education

![HTML](https://img.shields.io/badge/HTML-handwritten-000000?style=flat-square)
![CSS](https://img.shields.io/badge/CSS-one%20stylesheet-000000?style=flat-square)
![No JavaScript in plan pages](https://img.shields.io/badge/JavaScript-0%25%20in%20plan%20pages-000000?style=flat-square)
![No build step](https://img.shields.io/badge/build-none-000000?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-000000?style=flat-square)

## Tabs

The header brand is **USEducation**, and the brand link points to [LACC(Cyber) 2027 Winter](lacc-cyber.html#t-lc-2027-winter). The current navigation order is:

| # | Tab | File |
| --- | --- | --- |
| 1 | GCC(Pilot) | `gcc-pilot.html` |
| 2 | CSULA(AVIATION) | `csula-aviation.html` |
| 3 | LACC(Cyber) | `lacc-cyber.html` |
| 4 | CSULA(CIS) | `csula-cis.html` |
| 5 | LACC(EE) | `lacc-ee.html` |
| 6 | CSULA(EE) | `csula-ee.html` |
| 7 | OMSCS | `omscs.html` |
| 8 | OMS(Cyber) | `oms-cyber.html` |
| 9 | OMS(Analytics) | `oms-analytics.html` |
| 10 | About | `about.html` |

## Pages

| Page | Program | Coverage | Rows | Units | Current role |
| --- | --- | --- | --- | --- | --- |
| `gcc-pilot.html` | A.S. in Pilot Training, Glendale Community College | 2019 Fall to 2027 Fall | 21 | 75.5 | Course history, not a future plan |
| `csula-aviation.html` | B.S. in Aviation Administration, CSULA | 2027 Fall to 2029 Spring, upper-division years 3-4 only | 20 | 60.0 listed | Four-term upper-division plan with core, concentration/elective, and upper-division GE |
| `lacc-cyber.html` | A.S. in Cybersecurity, LACC | 2026 Winter to 2027 Spring | 23 | 71.0 | Six-term plan; added 2027 Winter CS 116 (3.0) and 2027 Spring MATH 261S (5.0) while retaining the original classes |
| `csula-cis.html` | B.S. in Computer Information Systems, Cybersecurity option, CSULA | 2027 Fall to 2029 Spring | 20 | 60.0 listed | Four-term upper-division plan; lower-division core assumed transferred |
| `lacc-ee.html` | A.S. in Engineering, LACC(EE) | 2027 Winter to 2028 Summer | 13 | 52.0 | Seven-term plan; ENG GEN 151 in 2028 Winter and EGD TEK 101 in 2027 Fall |
| `csula-ee.html` | B.S. in Electrical Engineering, CSULA(EE) | 2028 Fall to 2030 Spring, junior and senior year | 21 | 59.0 | Four-term transfer plan |
| `omscs.html` | M.S. in Computer Science, Georgia Tech (OMSCS) | 2027 Fall to 2029 Summer, Machine Learning specialization | 10 | 30.0 | Six-term sample sequence |
| `oms-cyber.html` | M.S. in Cybersecurity, Georgia Tech (OMS Cybersecurity) | 2027 Fall to 2029 Summer, Information Security track | 10 | 32.0 | Six-term sample sequence |
| `oms-analytics.html` | M.S. in Analytics, Georgia Tech (OMS Analytics) | 2027 Fall to 2029 Fall, Analytical Tools track | 11 | 36.0 | Seven-term sample sequence |
| `about.html` | Site description and disclaimer | n/a | n/a | n/a | Lists all nine plans with links, the design and data notes, and the transfer disclaimer |

## Current state

- All ten tabbed pages use the **USEducation** header brand and the same ten-tab navigation in the order above.
- Every plan page is hand-written HTML with one stylesheet. There is no framework, build step, or tracking, and no JavaScript in the plan pages. The only script on the site is the one-line hash-preserving redirect in the legacy `asu-pilot.html` page.
- Term tabs are plain anchor links; the selected term is shown with CSS `:target`, so the site works without JavaScript.
- Every course table includes `Course`, `Title`, `Units`, `Offered`, and `Prerequisite` columns. Empty `Offered` or `Prerequisite` cells mean the project data did not specify a value.
- Tables become stacked, labelled cards under 760 px. Dark mode follows the OS setting.
- `index.html` redirects to [LACC(Cyber) 2027 Winter](lacc-cyber.html#t-lc-2027-winter), so the site root opens that term.
- The CSULA Aviation page starts at Fall 2027 and covers only upper-division years 3-4; lower-division coursework is not shown.
- The CSULA(CIS) header summary was merged into one line: Cybersecurity option, 2027 Fall to 2029 Spring, 60.0 listed units, lower-division core assumed transferred.
- The LACC(EE) plan places EGD TEK 101 in 2027 Fall and ENG GEN 151 in 2028 Winter.
- `about.html` covers all nine plans with their term ranges and units, and its title and meta description use the site name.
- All nine plan-page footers now use the USEducation name.

## Caveats

This is a planning aid, not an official transfer or degree audit.

- GCC coursework is shown as a course history based on the project owner's records. It is not proof that CSULA, or any other institution, will award credit for it.
- The CSULA Aviation plan lists 60.0 upper-division units toward a 120-unit degree. The ASSIST links on the page are general articulation references, not a personal evaluation.
- The Aviation concentration/elective choice and future term offerings still need departmental confirmation. Winter/Summer availability, online delivery, and Fall/Spring-only offerings have not been verified for 2027-2029.
- The CSULA(CIS) plan assumes the lower-division core has transferred. The page does not itemize that block credit, so the accepted amount must be confirmed with CSULA.
- The three Georgia Tech pages are sample sequences built from the official OMSCS and Georgia Tech Professional Education curricula. They do not claim that a course is offered in the shown term; online offerings vary, summer terms offer a subset, and practicum registration is permit-only.
- Prerequisites, GE certification, transfer credit, and remaining requirements must be confirmed with the receiving institution before relying on any schedule.

## Files

| File | Purpose |
| --- | --- |
| `gcc-pilot.html` | GCC Pilot Training course history |
| `csula-aviation.html` | CSULA Aviation Administration upper-division plan |
| `lacc-cyber.html` | LACC Cybersecurity plan |
| `csula-cis.html` | CSULA Computer Information Systems (Cybersecurity option) plan |
| `lacc-ee.html` | LACC(EE) Engineering plan |
| `csula-ee.html` | CSULA(EE) Electrical Engineering transfer plan |
| `omscs.html` | Georgia Tech OMSCS sample sequence, Machine Learning specialization |
| `oms-cyber.html` | Georgia Tech OMS Cybersecurity sample sequence, Information Security track |
| `oms-analytics.html` | Georgia Tech OMS Analytics sample sequence, Analytical Tools track |
| `asu-pilot.html` | Legacy fixed-destination redirect to `csula-aviation.html` |
| `about.html` | What the site is, data source, and disclaimer |
| `assets/style.css` | All styling, including the mobile card layout |
| `index.html` | Root redirect to `lacc-cyber.html#t-lc-2027-winter` |
| `LICENSE` | MIT license |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is |

## Data

Course codes, titles, units, offered terms, and prerequisites are transcribed from plans and catalog material supplied by the project owner. The CSULA Aviation page cites the CSULA Aviation Administration curriculum (Fall 2025), CSULA course descriptions, the Aviation semester roadmap, and ASSIST articulation for LACC and GCC to CSULA Aviation. The Georgia Tech pages use the [OMSCS degree requirements](https://omscs.gatech.edu/degree-requirements), the [Machine Learning specialization](https://omscs.gatech.edu/specialization-machine-learning), the [OMSCS current course list](https://omscs.gatech.edu/current-courses), the [OMS Cybersecurity curriculum](https://pe.gatech.edu/degrees/cybersecurity/curriculum), and the [OMS Analytics curriculum](https://pe.gatech.edu/degrees/analytics/curriculum). The site is static and does not update itself.

## Run locally

Open `lacc-cyber.html#t-lc-2027-winter` in a browser, or serve the folder:

```sh
python -m http.server 8000
```

## Disclaimer

Unofficial planning aid. Not affiliated with any of the colleges or universities listed. Confirm courses, units, transfer credit, and prerequisites with the institution before enrolling.

## License

[MIT](LICENSE)
