# Osama Alsmadi - Personal Portfolio

A responsive, bilingual (English / Arabic) portfolio built from scratch with **pure HTML, CSS and JavaScript** (no frameworks, templates or UI libraries).

## How to run
- **Computer:** open the [published site](https://osamaalsmadi.github.io/Personal-Portfolio/portfolio/) or open `index.html` locally.
- **Mobile:** open the published site on a phone; the layout adapts to smaller screens.

## Project structure
```
index.html     page structure (all sections)
style.css      themes, Flexbox/Grid layout, media queries, RTL support
script.js      EN / AR texts + theme, language, avatar, nav, counters, neural background, form
assets/        CV (PDF) and images/ (profile photos, project previews, og-cover.jpg)
README.md      this file
```

## Features
- Navbar with scroll-spy, mobile menu, theme switcher, language switcher, CV download, neural-background on/off
- About Me with avatar selector (changes `img.src` and `img.alt` with a CSS fade transition)
- Animated counters, experience/education timeline, skills grid, projects 00-04, hobbies
- Contact form (validation + FormSubmit delivery), footer, back-to-top button
- English / Arabic with automatic `lang` and `dir` (`ltr` / `rtl`); layout uses CSS logical properties so RTL never breaks
- Interactive neural-network canvas background that reacts to the pointer
- Accessibility: skip link, visible focus, ARIA states, reduced-motion support

## Featured project: Hack Airport
Built end-to-end by Osama Alsmadi as part of a 42 Amman team project, Hack Airport simulates flight booking and three browser-only security labs (IDOR, broken access control and coupon replay). It includes interactive 2D/3D cabin views and vulnerable/fixed comparisons. No real booking or payments are processed.
- [Live demo](https://osamaalsmadi.github.io/osamaalsmadi/)
- [Source code](https://github.com/osamaalsmadi/osamaalsmadi/tree/main/projects/hack-airport-lab)

## Interaction details
The page uses small JavaScript handlers to update the interface:
- The theme control changes `data-theme` on the body, which switches the CSS variables.
- The language control updates the page text and sets the document language and direction for English or Arabic.
- The avatar selector changes the selected photo and its alternative text, with a fade transition.
- Navigation, animated counters, the neural background and contact form each have dedicated event handlers.

## Settings you can change
| What | Where |
|---|---|
| Form delivery | `FORM_ENDPOINT` in `script.js` sends form submissions through FormSubmit to the portfolio contact email. First-time use may require email activation; avoid including sensitive information in messages. |
| Texts (EN / AR) | the `translations` object at the top of `script.js` |
| Project screenshots | replace `assets/images/projects/p0.svg ... p4.svg` (or use PNG/JPG and update the `src` in `index.html`) |
| Profile photos | `photos` array in `script.js` + `assets/images/` |
| Colours of the themes | top of `style.css` |

## Publish online (GitHub Pages)
The live site is published from the `portfolio/` directory in this repository: [Personal Portfolio](https://osamaalsmadi.github.io/Personal-Portfolio/portfolio/).

Keep `index.html`, `style.css`, `script.js` and `assets/` together under `portfolio/` when making updates. The Open Graph image uses the public URL `https://osamaalsmadi.github.io/Personal-Portfolio/portfolio/assets/images/og-cover.jpg`; update it if the Pages path changes.
