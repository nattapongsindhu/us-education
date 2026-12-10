# BS Engineering

A minimal, black-and-white course plan for the **A.S. in Engineering at Los Angeles City College**, 2027 Winter through 2028 Fall. Total Units 49.0.

**Live site:** https://nattapongsindhu.github.io/bs-engineering/

![HTML](https://img.shields.io/badge/HTML-100%25-000000?style=flat-square)
![CSS](https://img.shields.io/badge/CSS-100%25-000000?style=flat-square)
![No JavaScript](https://img.shields.io/badge/JavaScript-0%25-000000?style=flat-square)
![No build step](https://img.shields.io/badge/build-none-000000?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-000000?style=flat-square)

## What it is

Two static pages of hand-written HTML and a single stylesheet. No framework, no bundler, no JavaScript, no tracking. Black on white, hairline rules, one typeface.

- **Terms** run 2027 Winter, Spring, Summer and Fall, then 2028 Winter, Spring and Fall. 2028 Summer is left out because it has no courses.
- **Tabs** are plain anchor links; the selected term is shown with CSS `:target`, so the page works without JavaScript.
- **Columns** are `Course`, `Title`, `Units`, `Offered` and `Prerequisite`.
- **Total Units 49.0.** The red italics mark courses taken from the source plan's highlighted rows.
- Responsive: tables become stacked, labelled rows under 760 px. Dark mode follows the OS setting.

## Plan

| Term | Courses |
| --- | --- |
| 2027 Winter | CS 116 |
| 2027 Spring | MATH 261, EGD TEK 101 |
| 2027 Summer | CHEM 101 |
| 2027 Fall | MATH 262, PHYSICS 101, MATH 275 |
| 2028 Winter | MATH 270 |
| 2028 Spring | MATH 263, PHYSICS 102, ENG ELC 220 |
| 2028 Fall | ENG GEN 131 |

Total Units 49.0 across twelve courses.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The seven term tabs and course tables |
| `about.html` | What the plan is, data source and disclaimer |
| `assets/style.css` | All styling, including the mobile card layout |

## Data

Course codes, titles, units, offered terms and prerequisites are transcribed from the 2027–2028 engineering plan supplied by the project owner. The site is static and does not update itself.

## Run locally

Open `index.html` in a browser, or serve the folder:

```sh
python -m http.server 8000
```

## Disclaimer

Unofficial planning aid. Not affiliated with Los Angeles City College. Confirm courses, units and prerequisites with the college before enrolling.

## License

[MIT](LICENSE)
