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

<!-- impeccable:design-map -->
Name: Essays
Colors: ink #222222, nav-text #000000, muted gray, button-hover #f7f7f7, night-background #292929, night-text #d6d6d6, night-button-hover #353535, citation-red red, citation-hover-blue blue, citation-night-red #ef0000 (+3 more in the frontmatter)
Fonts: Cabin (display, subtitle, nav); Lora (headline); Caslon (body, list, byline, bibliography)
Type sizes: display 80px, headline 40px, subtitle 40px, body 21px, list 19px, byline 19px, bibliography 17px, nav 25px
Radius: sm 4px
Don't:
- Don't add a build step, bundler, or `package.json`; files are served as-is.
- Don't rely on `.htaccess` rules in production; Caddy `file_server` ignores them.
- Don't invent analytics IDs; the wired `UA-XXXXX-Y` is a placeholder and no live analytics is configured.
- Don't replace the hardcoded link colours (`red`/`blue`/`#ef0000`/`#0000ef`) or the random `#ff0000`/`#00ff00`/`#0000ff` index palette without an explicit design change.
- Don't introduce shadows, cards, or new corner radii; the incumbent system is flat with a single 4px button radius.
Do:
- Do keep all asset links relative (`css/main.css`, `js/main.js`, `img/`, `caslon.ttf` from within `css/`) so pages work from a subdirectory.
- Do copy the existing head/nav/footer boilerplate when adding a page and update `<title>`.
- Do preserve the 700px container (max-width 90%), Caslon 21px justified body, and the 80/40/25 type hierarchy.
- Do keep dark mode driven by the `.dark` / `.dark-but` class toggle and persisted in `localStorage` key `dark`.
- Do bump or rename assets after changing them because filenames are unhashed.
Map: js/main.js
Map: css/caslon.ttf
Map: uvin.html
Map: sonal.html
Map: 404.html
Map: index.html
Map: css/main.css
Map: img/
Full: .impeccable/design-full.md (read a section when you need its detail)
