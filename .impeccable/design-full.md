---
name: Essays
description: No-build personal essay site with Caslon body text, Cabin/Lora headings, and a persisted night mode
colors:
  ink: "#222222"
  nav-text: "#000000"
  muted: "gray"
  button-hover: "#f7f7f7"
  night-background: "#292929"
  night-text: "#d6d6d6"
  night-button-hover: "#353535"
  citation-red: "red"
  citation-hover-blue: "blue"
  citation-night-red: "#ef0000"
  citation-night-hover-blue: "#0000ef"
  selection: "#b3d4fc"
  rule: "#ccc"
typography:
  display:
    fontFamily: "Cabin, sans-serif"
    fontSize: "80px"
    lineHeight: "1.2em"
  headline:
    fontFamily: "Lora, serif"
    fontSize: "40px"
    fontWeight: 600
    lineHeight: "1.2em"
  subtitle:
    fontFamily: "Cabin, sans-serif"
    fontSize: "40px"
    fontWeight: 400
    lineHeight: "1.2em"
  body:
    fontFamily: "Caslon, serif"
    fontSize: "21px"
    lineHeight: "1.5em"
  list:
    fontFamily: "Caslon, serif"
    fontSize: "19px"
    lineHeight: "1.5em"
  byline:
    fontFamily: "Caslon, serif"
    fontSize: "19px"
    fontWeight: 600
    lineHeight: "1em"
  bibliography:
    fontFamily: "Caslon, serif"
    fontSize: "17px"
    lineHeight: "1.5em"
  nav:
    fontFamily: "Cabin, sans-serif"
    fontSize: "25px"
rounded:
  sm: "4px"
components:
  button:
    backgroundColor: "transparent"
    typography: "{typography.nav}"
    rounded: "{rounded.sm}"
    padding: "6px 10px"
  button-hover:
    backgroundColor: "{colors.button-hover}"
  nav-link:
    textColor: "{colors.nav-text}"
    typography: "{typography.nav}"
  citation-link:
    textColor: "{colors.citation-red}"
  citation-link-hover:
    textColor: "{colors.citation-hover-blue}"
  citation-link-night:
    textColor: "{colors.citation-night-red}"
  citation-link-night-hover:
    textColor: "{colors.citation-night-hover-blue}"
  index-link:
    typography: "{typography.nav}"
---

# Design System: Essays

## Overview

Seed extracted from repository evidence on 2026-12-14. Qualitative direction is to be confirmed later; this document records the incumbent CSS and markup without asserting a named metaphor or aesthetic intent.

The site is a centered single-column reading layout on a default white canvas with near-black text. Long-form body copy is Caslon (local TTF) at 21px with justified alignment; the site title is 80px Cabin, section headings 40px Lora at 600 weight; navigation and index links are 25px Cabin. A night-mode toggle swaps the page to a charcoal ground with light-gray text via `.dark`/`.dark-but` classes and a 0.3s `all` transition. Citations are red with blue hover; index essay links get a random pure red, green, or blue inline colour on each load. The system is flat with no shadows.

**Key Characteristics:**
- One 700px-max column, centered, with a 40vh title offset on every page.
- Serif Caslon body (21px / 1.5em, justified) over sans-serif Cabin headings and nav links, plus Lora serif section headings.
- High-contrast flat palette with primary RGB accent colours for links and citations.
- Charcoal night mode persisted in `localStorage` across pages.
- Only one radius in the custom CSS: 4px on buttons.

## Colors

A high-contrast black-on-white/white-on-charcoal reading palette with saturated red/blue link accents.

### Neutral

- **Ink** (#222222): root `html` text colour in light mode.
- **Page theme** (#fafafa): `meta theme-color` and manifest background; light-mode `body` sets no background, so the canvas renders the browser default white.
- **Nav text** (#000000): `.nav-link` text and visited state.
- **Muted** (`gray`): `.subtitle` and visited links (`a:visited`).
- **Button hover** (#f7f7f7): light-mode `button:hover` background.
- **Night background** (#292929): `.dark` body background.
- **Night text** (#d6d6d6): `.dark` body text and `.dark-but` button text.
- **Night button hover** (#353535): `.dark-but:hover` background.
- **Selection** (#b3d4fc): `::selection` / `::-moz-selection` background (HTML5 Boilerplate default).
- **Rule** (#ccc): `hr` top border (HTML5 Boilerplate default).

### Primary

- **Citation red** (`red`): `.bib-link` default and visited colour in light mode.
- **Citation hover blue** (`blue`): `.bib-link:hover`.
- **Citation night red** (#ef0000): `.dark-bib` default and visited colour in night mode.
- **Citation night hover blue** (#0000ef): `.dark-bib:hover`.
- **Index red / green / blue** (#ff0000, #00ff00, #0000ff): random inline colour applied by `js/main.js` to each `.page-link` on the index page.
- **Index hover red** (`red`): `.page-link:hover` colour.

The separate 404 page uses its own inline style with `#888` body text and `#555` heading text; boilerplate `browserupgrade` / print rules use `#ccc`, `#000`, and `#999`.

## Typography

**Display / Body / Label-Mono Fonts:** Cabin (Google Fonts, fallback sans-serif) for the site title, subtitles, nav/index links, and buttons; Lora (Google Fonts, fallback serif) for `h2` section headings; Caslon (`@font-face` local `css/caslon.ttf`, fallback serif) for body paragraphs, list items, byline, and bibliography. Base `html` is 1em / 1.4.

### Hierarchy

- **Display** (`display`, Cabin, 80px, line-height 1.2em, default bold): page `h1`; wraps long titles.
- **Headline** (`headline`, Lora, 40px / 600, line-height 1.2em): `h2` section headings including "Bibliography"; margins 70px top / 33px bottom.
- **Subtitle** (`subtitle`, Cabin, 40px / 400, line-height 1.2em): `.subtitle` on essay2 and essay3; `gray`, margin-top 10px.
- **Body** (`body`, Caslon, 21px, line-height 1.5em): paragraphs, justified (`text-align: justify; text-justify: inter-word`).
- **List** (`list`, Caslon, 19px, line-height 1.5em): `li` items.
- **Byline** (`byline`, Caslon, 19px / 600, line-height 1em, italic): `.by` author line "By Sachith Mendis".
- **Bibliography** (`bibliography`, Caslon, 17px, line-height 1.5em): `.bib > p` entries with 1.9em hanging indent and 7px bottom margin.
- **Navigation / index links** (`nav`, Cabin, 25px): `.nav-link` buttons and `.page-link` buttons/links.

## Layout

- `.container`: width 700px, max-width 90%, centered with auto margins, `padding-top: 13px`.
- `.title-section`: `margin: 40vh 0 122px 0` on every page, pushing titles into the upper-middle of the viewport with a large gap before content.
- `.nav`: flex row with `justify-content: space-between`; Home on the left (essay pages) or dark-toggle on the right.
- Buttons: padding 6px 10px, negative side margin `0 -10px`; `.break` separator paragraph centered with `margin: 8vh auto`.
- Bibliography paragraphs: 1.9em hanging indent, 7px bottom margin.
- Galleries (`uvin.html`, `sonal.html`): `.uvin-imgs` / `.sonal-imgs` are centered flex columns; images are 100% width with 10px vertical margin. `.uvin-imgs` includes an external "A video lol" button link.
- Media queries: only HTML5 Boilerplate placeholders (`min-width: 35em` block is empty) plus print styles (transparent backgrounds, black text, link URLs in parentheses, 1px #999 borders on `pre`/`blockquote`); no active responsive breakpoints.
- `404.html`: inline table/table-cell vertical centering, centered text, 280px paragraph width, collapsing below 280px.

## Elevation & Depth

Flat. No `box-shadow`, `text-shadow`, gradients, or layered cards exist in site CSS; the print stylesheet explicitly sets `box-shadow: none !important`. Hierarchy comes from type scale, whitespace, and colour inversion in night mode. Night-mode switches animate with `transition: all 0.3s ease` on body, buttons, and `.dark-but`.

## Shapes

- Only authored corner radius: 4px on `button` (`border-radius: 4px`); links and images have square corners.
- No cards, panels, or input fields; the only rule is a 1px `#ccc` top border on `hr`.
- Links are not underlined at rest (`a { text-decoration: none }`); `a:hover` underlines, while `.bib-link`/`.dark-bib`/`.page-link` hover uses colour change instead of underline.
- Images are full-width in the column with no border or radius.

## Components

**Buttons.** All buttons share a transparent background, no border, left-aligned text, 4px radius, 6px 10px padding, `margin: 0 -10px`, pointer cursor, and `transition: all 0.3s ease`. Hover background is `#f7f7f7` in light mode and `.dark-but` swaps text to `#d6d6d6` with hover background `#353535`. `button` carries no font styles itself; `.nav-link` and `.page-link` apply Cabin 25px. `.page-link` is also placed on anchor wrappers for essay2.

**Navigation.** `.nav` flex row: `nav-link` buttons ("Home", "Toggle Night Mode") are black text in light mode, `#d6d6d6` in night mode, with no underline.

**Index links.** Three essay links on `index.html` render as `.page-link` buttons/anchors; `js/main.js` assigns each a random colour from `#ff0000`, `#00ff00`, `#0000ff` inline on load; hover turns the text `red`.

**Citation links.** In-text citation anchors (`class="bib-link"`, href starting `#`) are `red` at rest and hover `blue`, no underline. In night mode JS swaps `bib-link` for `dark-bib`, giving `#ef0000` at rest and `#0000ef` on hover.

**Bibliography.** `.bib` block at the end of each essay with an `h2` "Bibliography" and `.bib > p` entries at 17px Caslon with 1.9em hanging indent; anchors use `id` targets.

**Standalone gallery pages.** `sonal.html` and `uvin.html` reuse the container, nav, and typography with centered full-width image stacks; they are not linked from the index.

**404 page.** Self-contained inline CSS, sans-serif centered message, "Page Not Found" heading at 2em 400 weight, body text `#888`.

## Do's and Don'ts

### Do:
- **Do** keep all asset links relative (`css/main.css`, `js/main.js`, `img/`, `caslon.ttf` from within `css/`) so pages work from a subdirectory.
- **Do** copy the existing head/nav/footer boilerplate when adding a page and update `<title>`.
- **Do** preserve the 700px container (max-width 90%), Caslon 21px justified body, and the 80/40/25 type hierarchy.
- **Do** keep dark mode driven by the `.dark` / `.dark-but` class toggle and persisted in `localStorage` key `dark`.
- **Do** bump or rename assets after changing them because filenames are unhashed.

### Don't:
- **Don't** add a build step, bundler, or `package.json`; files are served as-is.
- **Don't** rely on `.htaccess` rules in production; Caddy `file_server` ignores them.
- **Don't** invent analytics IDs; the wired `UA-XXXXX-Y` is a placeholder and no live analytics is configured.
- **Don't** replace the hardcoded link colours (`red`/`blue`/`#ef0000`/`#0000ef`) or the random `#ff0000`/`#00ff00`/`#0000ff` index palette without an explicit design change.
- **Don't** introduce shadows, cards, or new corner radii; the incumbent system is flat with a single 4px button radius.
