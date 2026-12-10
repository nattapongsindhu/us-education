# BS Engineering

A minimal, black-and-white course plan for the **A.S. in Engineering at Los Angeles City College**, 2027 Winter through 2028 Spring, Total Units 49.0, plus the **B.S. in Electrical Engineering at CSULA** for junior and senior year, Total Units 59.0.

**Live site:** https://nattapongsindhu.github.io/bs-engineering/

![HTML](https://img.shields.io/badge/HTML-100%25-000000?style=flat-square)
![CSS](https://img.shields.io/badge/CSS-100%25-000000?style=flat-square)
![No JavaScript](https://img.shields.io/badge/JavaScript-0%25-000000?style=flat-square)
![No build step](https://img.shields.io/badge/build-none-000000?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-000000?style=flat-square)

## What it is

Four HTML files and one stylesheet: three content pages, plus a root page that redirects to `lacc.html`. No framework, no bundler, no JavaScript, no tracking. Black on white, hairline rules, one typeface.

- **Terms** run 2027 Winter, Spring, Summer and Fall, then 2028 Winter and Spring. 2028 Summer and Fall are left out because they have no courses.
- **Tabs** are plain anchor links; the selected term is shown with CSS `:target`, so the page works without JavaScript.
- **Columns** are `Course`, `Title`, `Units` and `Offered` on the CSULA page, plus `Prerequisite` on the LACC page.
- **Total Units 49.0.** The red italics mark courses taken from the source plan's highlighted rows.
- Responsive: tables become stacked, labelled rows under 760 px. Dark mode follows the OS setting.

## LACC

| Term | Courses |
| --- | --- |
| 2027 Winter | CS 116 |
| 2027 Spring | MATH 261, EGD TEK 101 |
| 2027 Summer | CHEM 101 |
| 2027 Fall | MATH 262, PHYSICS 101, MATH 275, ENG GEN 131 |
| 2028 Winter | MATH 270 |
| 2028 Spring | MATH 263, PHYSICS 102, ENG ELC 220 |

Total Units 49.0 across twelve courses.

## CSULA

`csula.html` carries the junior and senior year of the **B.S. in Electrical Engineering at California State University, Los Angeles**, from the CSULA transfer roadmap.

| Term | Courses | Units |
| --- | --- | --- |
| 2028 Fall | CE/EE/ME 3000, EE 3020, EE 3810, EE 3450, EE 3300, EE 3001 | 16.0 |
| 2029 Spring | ENGR 3010, EE 3030, EE 3200, EE 3700, EE 3600 | 15.0 |
| 2029 Fall | EE 4xxx, EE 4961, EE 3040, EE 4xxx, EE 3050 | 15.0 |
| 2030 Spring | EE 4xxx, EE 4962, EE 4xxx, EE 4xxx, EE Spec Lab | 13.0 |

Total Units 59.0 across four terms. The roadmap lists no prerequisites, so that column is left out there.

## Files

| File | Purpose |
| --- | --- |
| `lacc.html` | The LACC plan: six term tabs and course tables |
| `csula.html` | The four CSULA term tabs and course tables |
| `about.html` | What the plan is, data source and disclaimer |
| `assets/style.css` | All styling, including the mobile card layout |
| `index.html` | Root redirect to `lacc.html`, so the site URL keeps working |

## Data

Course codes, titles, units, offered terms and prerequisites are transcribed from the 2027–2028 engineering plan supplied by the project owner, and the CSULA page from the CSULA transfer roadmap for 2022–2023. The site is static and does not update itself.

## Run locally

Open `lacc.html` in a browser, or serve the folder:

```sh
python -m http.server 8000
```

## Disclaimer

Unofficial planning aid. Not affiliated with Los Angeles City College. Confirm courses, units and prerequisites with the college before enrolling.

## License

[MIT](LICENSE)
