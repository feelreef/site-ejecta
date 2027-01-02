---
name: ejecta
gd-bg: #f5fcfb
gd-surface: #ffffff
gd-text: #1a2a3a
gd-muted: #52707a
gd-accent: #14a3b3
gd-accent-ink: #ffffff
gd-border: #d7ece9
gd-font: Nunito, "Nunito Fallback", ui-sans-serif, system-ui, -apple-system, "PingFang TC", "Noto Sans TC", sans-serif
gd-radius: 20px
gd-gap: clamp(1.5rem, 4vw, 3.25rem)
gd-btn-radius: 999px
gd-accent-deep: #0d7883
gd-head: #12212f
gd-hair: #eaf6f4
gd-fg: #12151b
gd-nav-panel: #eef9f8
gd-nav-panel-ink: #1a2a3a
gd-brand-font: "Young Serif", "Young Serif Fallback", "Noto Serif TC", Georgia, serif
gd-soft: #e8f6f5
gd-line: 1.6
gd-heading-weight: 400
gd-bg@dark: #0c1822
gd-surface@dark: #14242f
gd-text@dark: #dcebee
gd-muted@dark: #94b5bc
gd-accent@dark: #3cc3d0
gd-accent-ink@dark: #06222a
gd-border@dark: #223746
gd-accent-deep@dark: #7fd6df
gd-head@dark: #fdf6ee
gd-hair@dark: #182a37
gd-fg@dark: #fdf6ee
gd-nav-panel@dark: #14242f
gd-nav-panel-ink@dark: #dcebee
gd-soft@dark: #142633
header: translucent
header-width: full-bleed
header-sticky: true
button: rect
band: contained
card: flat
cell-cta: off
corner: round
fonts: https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800&family=Young+Serif&display=swap
announce: New: everything a page draws from plain markdown
announce-href: /markdown
surface-shore: #fdeee7
surface-shore@dark: #33201b
surface-tide: #e4f5f3
surface-tide@dark: #0f2c35
---

## Custom CSS (leaves born-valid — the structured vocabulary could not express this)

```css
/* Stand-in faces sized to the web fonts, so text does not jump when the real fonts arrive. */
@font-face { font-family: "Nunito Fallback"; src: local("Arial"); size-adjust: 101.4%; }
@font-face { font-family: "Young Serif Fallback"; src: local("Georgia"); size-adjust: 110.8%; }

/* Hero: a night dive. Deep ink, a teal glow from above and the logo's coral rising from below. */
.st-hero {
  position: relative; overflow: hidden; isolation: isolate;
  background:
    radial-gradient(ellipse 60% 90% at 0% 0%, rgba(20, 163, 179, 0.36), transparent 70%),
    radial-gradient(ellipse 50% 80% at 100% 100%, rgba(198, 71, 42, 0.32), transparent 70%),
    #0f1e2b;
  color: #dcebee;
}
.st-hero h1 {
  color: #fdf6ee; text-wrap: balance; max-width: 20ch; letter-spacing: -0.01em;
  font-size: clamp(2.3rem, 4.8vw, 3.7rem); line-height: 1.06;
}
.st-hero p { color: #bcd2d7; }
.st-hero > p { max-width: 58ch; margin-inline: auto; font-size: 1.125rem; text-wrap: pretty; }
.st-hero .st-hero-eyebrow { color: #ff9d7d; letter-spacing: 0.16em; margin-bottom: 1rem; }
.st-hero a:not(.st-hero-cta) { color: #7fd6df; }
.st-hero-cta { background: #fdf6ee; color: #0f1e2b; font-weight: 800; transition: transform 0.15s ease, background 0.15s ease; }
.st-hero-cta:hover { background: #ffffff; transform: translateY(-2px); }

/* Two actions in a hero: the first in cream, the second an outline of it. */
.st-hero .st-hero-btn { font-weight: 800; transition: transform 0.15s ease, background 0.15s ease; }
.st-hero a.st-hero-btn.st-hero-btn-primary { background: #fdf6ee; color: #0f1e2b; border-color: #fdf6ee; }
.st-hero a.st-hero-btn.st-hero-btn-secondary { background: transparent; color: #fdf6ee; border: 1.5px solid rgba(253, 246, 238, 0.55); }
.st-hero .st-hero-btn:hover { transform: translateY(-2px); }
.st-hero .st-hero-btn-primary:hover { background: #ffffff; }
.st-hero .st-hero-btn-secondary:hover { border-color: #fdf6ee; }

/* A layered hero is a band, not a full screen: the words sit in the middle and the layers drift behind them. */
.st-hero.st-hero-layered { min-height: clamp(22rem, 56vh, 30rem); height: auto; padding: 0; background: #0f1e2b; }
.st-hero-layered .st-hero-overlay {
  position: absolute; inset: 0; display: grid; place-content: center; justify-items: center; text-align: center;
  padding: 2rem clamp(1rem, 4vw, 3rem); background: none;
}
.st-hero-layered .st-hero-overlay > p { max-width: 52ch; margin-top: 1rem; }
/* On a phone the drifting files would sit on top of the words, so only the water stays. */
@media (max-width: 48rem) { .st-hero-layered .st-hero-layer[data-depth="1"] { display: none; } }

/* The split hero fills the band and lines up with the page frame below it. */
.st-hero[data-layout="split"] {
  max-width: none;
  padding-inline: max(clamp(1rem, 4vw, 3rem), calc((100% - 64rem) / 2 + 3rem));
  padding-block: clamp(3rem, 8vw, 6rem);
}
.st-hero-text > h1 + p { margin-top: 1.25rem; font-size: 1.1rem; text-wrap: pretty; }
.st-hero-text > .st-hero-cta { margin-top: 1.75rem; }
.st-hero-art img { width: 100%; max-width: 30rem; height: auto; }

/* Behind the hero, the file names of an exported site, as faint texture. */
.st-hero-marquee {
  z-index: -1; opacity: 0.055; color: #ffffff; gap: 0.15em;
  font: 700 clamp(2.4rem, 6vw, 4.4rem) / 1.12 ui-monospace, SFMono-Regular, Menlo, "Roboto Mono", monospace;
}
.st-hero-marquee-track { display: flex; gap: 2.5rem; white-space: nowrap; width: max-content; animation-duration: 120s; }
.st-hero-marquee-row[data-dir="rev"] .st-hero-marquee-track { margin-left: -7rem; }

/* One page frame: every section shares a left edge, and running text keeps a readable measure inside it. */
.rf-main section[class^="st-"]:not(.st-full-bleed) { max-width: 64rem; }
.st-prose > :where(p, ul, ol, h2, h3, blockquote) { max-width: 72ch; }
.st-prose > pre { max-width: 52rem; }
.st-form { max-width: 40rem; }

/* Links in running text use the deeper teal, which is readable on the pale page. */
.st-prose a, .st-cell a, .st-gal-cell a, .st-car-cell a, .st-person a, .st-tl-body a { color: #0d7883; }

/* A short coral rule opens each written section. */
.st-prose > h2::before, .st-grid > h2:first-child::before, .st-gallery > h2:first-child::before, .st-carousel > h2:first-child::before, .st-timeline > h2:first-child::before, .st-people > h2:first-child::before, .st-form > h2:first-child::before, .st-faq-head > h2::before, .st-links > h2:first-child::before {
  content: ""; display: block; width: 2.5rem; height: 4px; border-radius: 2px;
  background: #c6472a; margin-bottom: 1rem;
}

/* Header: the call to action is a button in the logo's coral, and the wordmark makes room for it on a phone. */
.rf-header-cta {
  background: #c6472a; color: #ffffff; text-decoration: none; font-weight: 700;
  padding: 0.45rem 1.05rem; border-radius: 999px;
}
.rf-header-cta:hover { background: #a83a20; }
@media (max-width: 40rem) {
  /* Sized with room to spare, so the header stays on one row while the web font is still arriving. */
  .rf-logo-img { height: 22px; width: auto; }
  .rf-header { gap: 0.5rem; }
  .rf-header-cta { margin-left: auto; padding: 0.3rem 0.7rem; font-size: 0.8rem; white-space: nowrap; }
  .st-hero > p { font-size: 1rem; }
  .st-hero-art img { max-width: 21rem; }
  .st-hero-marquee { opacity: 0.03; }
  .st-cta { border-radius: 0; }
}

@media (max-width: 21rem) { .rf-header-cta { display: none; } }

/* Code: dark blocks give the page rhythm; inline code gets a quiet tint. */
pre.st-code {
  background: #12212f; color: #dcebee; border-color: #12212f; border-radius: 14px;
  font-family: ui-monospace, SFMono-Regular, Menlo, "Roboto Mono", monospace;
  font-size: 0.875rem; line-height: 1.65;
  box-shadow: 0 18px 40px -24px rgba(15, 30, 43, 0.55);
}
pre.st-code code { font-size: inherit; line-height: inherit; }
pre.st-code .st-com { opacity: 1; color: #8fb3bb; }
pre.st-code .st-str { color: #7fd6df; }
pre.st-code .st-mk { color: #8fb3bb; }
pre.st-code .st-num { color: #f2b79f; }
pre.st-code:has(code.language-markdown) { white-space: pre-wrap; overflow-wrap: anywhere; }
:not(pre) > span.st-code {
  font-family: ui-monospace, SFMono-Regular, Menlo, "Roboto Mono", monospace;
  font-size: 0.88em; background: rgba(20, 163, 179, 0.11); padding: 0.1em 0.38em; border-radius: 6px;
}

/* Shell commands sit in a terminal window. */
pre.st-code:has(code.language-sh) { position: relative; padding-top: 2.9rem; }
pre.st-code:has(code.language-sh)::before {
  content: ""; position: absolute; top: 1.05rem; left: 1.15rem;
  width: 0.7rem; height: 0.7rem; border-radius: 50%;
  background: #ff8a66; box-shadow: 1.15rem 0 #f3c969, 2.3rem 0 #5ccfb0;
}

/* Cards sit on white with a soft shadow, so they read as objects on the tinted page. */
.st-cell, .st-gal-cell, .st-car-cell {
  background: #ffffff;
  box-shadow: 0 1px 2px rgba(26, 42, 58, 0.04), 0 10px 28px -16px rgba(26, 42, 58, 0.18);
}

/* Two ledgers: what leaves with you on a teal band, what stays on a coral one, each card ticked or crossed. */
.rf-main section[data-surface] { padding-block: 4rem; }
section[data-surface] .st-grid-eyebrow {
  display: inline-block; padding: 0.22rem 0.8rem; border-radius: 999px;
  color: #ffffff; letter-spacing: 0.14em; margin-bottom: 0.9rem;
}
section[data-surface="tide"] .st-grid-eyebrow { background: #0c6b76; }
section[data-surface="shore"] .st-grid-eyebrow { background: #b23d22; }
section[data-surface] .st-cell h3::before {
  display: inline-grid; place-items: center; width: 1.55em; height: 1.55em; border-radius: 50%;
  margin-right: 0.55em; vertical-align: 0.12em; color: #ffffff;
  font: 700 0.72em / 1 ui-sans-serif, system-ui, sans-serif;
}
section[data-surface="tide"] .st-cell h3::before { content: "\2713"; background: #0c6b76; }
section[data-surface="shore"] .st-cell h3::before { content: "\2715"; background: #b23d22; }
section[data-surface="tide"] .st-cell { border-top: 3px solid #14a3b3; }
section[data-surface="shore"] .st-cell { border-top: 3px solid #c6472a; }

/* A one-column grid is a reading list, not a wall of cards: numbered entries separated by a hairline. */
.st-grid[data-cols="1"] .st-cells { counter-reset: entry; gap: 0; max-width: 46rem; }
.st-grid[data-cols="1"] .st-cell {
  counter-increment: entry; background: none; box-shadow: none; border: 0; border-radius: 0;
  border-top: 1px solid var(--gd-border); padding: 2rem 0 2rem 4.5rem; position: relative;
}
.st-grid[data-cols="1"] .st-cell:last-child { border-bottom: 1px solid var(--gd-border); }
.st-grid[data-cols="1"] .st-cell::before {
  content: counter(entry, decimal-leading-zero); position: absolute; left: 0; top: 1.9rem;
  font-family: var(--gd-brand-font); font-size: 1.9rem; line-height: 1; color: #c6472a;
}
.st-grid[data-cols="1"] .st-cell h3 { font-size: 1.35rem; line-height: 1.25; margin-bottom: 0.6rem; }
.st-grid[data-cols="1"] .st-cell p { color: var(--gd-text); font-size: 1.0625rem; max-width: 62ch; }
@media (max-width: 40rem) {
  .st-grid[data-cols="1"] .st-cell { padding: 1.6rem 0 1.6rem 3rem; }
  .st-grid[data-cols="1"] .st-cell::before { font-size: 1.4rem; top: 1.7rem; }
}

/* The closing call to action is a band in the logo's coral, so it does not melt into the dark footer. */
.st-cta { background: #c6472a; color: #ffffff; padding-block: 4rem; }
.st-cta h2 { color: #ffffff; }
.st-cta p { color: #ffffff; margin-top: 1.25rem; }
.st-cta p a { color: #ffffff; }
.st-cta .st-cta-btn, .st-cta .st-cta-btn-primary { background: #fdf6ee; color: #0f1e2b; font-weight: 800; }
.st-cta .st-cta-btn:hover { background: #ffffff; }

/* Footer: the same deep ink as the hero, so the page opens and closes under water. */
.rf-footer { background: #0f1e2b; color: #bcd2d7; border-top: 0; padding-top: 3rem; text-align: center; }
.rf-footer-nav { justify-content: center; gap: 0.6rem 1.75rem; max-width: 64rem; margin-inline: auto; }
.rf-footer-meta { max-width: 64rem; margin: 1.5rem auto 0; padding-top: 1.25rem; border-top: 1px solid rgba(255, 255, 255, 0.12); }
.rf-footer .rf-copy { margin: 0; }
.rf-footer a { color: #e6f1f3; }
.rf-footer a:hover { color: #7fd6df; }
.rf-footer .rf-copy, .rf-footer .rf-footer-meta { color: #8fb3bb; border-color: rgba(255, 255, 255, 0.12); }

/* The grouped collection keeps the same frame as every other section. */
.st-collection-head-inner, .st-collection-belt-inner { max-width: calc(64rem - 2 * clamp(1rem, 4vw, 3rem)); }

/* On a phone a carousel shows one card and a peek of the next, instead of three slivers. */
@media (max-width: 40rem) { .st-carousel .st-car-cell { flex-basis: 82%; } }

/* Callouts: a tinted panel per kind, with the title set as a label. */
.st-quote[class*="st-callout-"] {
  border-left-width: 4px; border-radius: 0 12px 12px 0; padding: 0.9rem 1.15rem;
  color: var(--gd-text); background: #e4f5f3; border-left-color: #14a3b3;
}
.st-quote[class*="st-callout-"] > p:first-child { font-weight: 800; margin-bottom: 0.2rem; color: #0c6b76; }
.st-quote[class*="st-callout-"] > p:last-child { margin-bottom: 0; }
.st-quote.st-callout-tip { background: #e9f6ee; border-left-color: #2f9e6b; }
.st-quote.st-callout-tip > p:first-child { color: #1f7a50; }
.st-quote.st-callout-warning { background: #fdeee7; border-left-color: #c6472a; }
.st-quote.st-callout-warning > p:first-child { color: #b23d22; }

/* A conversation: the first speaker on white, the reply in the hero's ink. */
.st-dialogue { max-width: 46rem; margin: 1.5rem 0; display: grid; gap: 0.9rem; }
.st-turn-who { background: #c6472a; color: #ffffff; border: 0; font-weight: 800; }
.st-turn[data-side="right"] .st-turn-who { background: #0d7883; }
.st-bubble { box-shadow: 0 10px 28px -18px rgba(26, 42, 58, 0.25); }
.st-turn[data-side="right"] .st-bubble { background: #0f1e2b; color: #fdf6ee; border-color: #0f1e2b; }
/* The bubble's tail is two small triangles; they take the bubble's colour, or the tail shows up as a white notch. */
.st-turn[data-side="right"] .st-bubble::before, .st-turn[data-side="right"] .st-bubble::after { border-left-color: #0f1e2b; }
.st-bubble { border-radius: 14px; }

/* Tables keep a readable width; the header row is tinted. */
.st-prose > .st-table { max-width: 52rem; }
.st-table th { background: #e4f5f3; text-align: left; font-weight: 800; }
.st-task input { accent-color: #0d7883; }
/* File names in a table never break mid-word; on a phone the table scrolls sideways instead. */
.st-table:not([data-headless]) .st-code { white-space: nowrap; }
.st-table[data-headless] .st-code { overflow-wrap: anywhere; }
@media (max-width: 40rem) { .st-prose > table.st-table { display: block; overflow-x: auto; } }

/* Numbered sections: one number each, in the display face, and a heading sized for a list. */
ol:has(> .st-ord-item) { list-style: none; padding-left: 0; margin: 1.25rem 0 0; max-width: 46rem; }
.st-ord-item { display: grid; grid-template-columns: 3.25rem 1fr; padding: 1.1rem 0; border-top: 1px solid var(--gd-border); }
.st-ord-num { font-family: var(--gd-brand-font); font-size: 1.6rem; line-height: 1.2; color: #c6472a; }
.st-ord-body :where(h2, h3) { font-size: 1.25rem; line-height: 1.3; margin: 0 0 0.3rem; }
.st-ord-body p { margin: 0; }

/* The image wall shows each picture whole, at its own height. */
.st-grid .st-cell :where(figure, .st-img) { aspect-ratio: auto; height: auto; }
.st-grid .st-cell .st-img { width: 100%; object-fit: contain; display: block; }

/* The image wall's columns keep the same gap down as across. */
.st-cells[data-pack="masonry"] { gap: 1.5rem; }
.st-cells[data-pack="masonry"] > div { display: flex; flex-direction: column; gap: 1.5rem; }

/* Links inside the page land below the sticky header. */
html { scroll-padding-top: 5.5rem; }

/* Motion, only for visitors who have not asked for less: pages cross-fade, sections rise as they
   scroll into view, and a thin bar under the header shows how far down the page you are. */
@media (prefers-reduced-motion: no-preference) {
  html { scroll-behavior: smooth; }
  @view-transition { navigation: auto; }
  @supports (animation-timeline: view()) {
    .rf-main section[class^="st-"]:not(.st-hero) {
      animation: ej-rise linear both; animation-timeline: view(); animation-range: entry 0% entry 30%;
    }
    .rf-header::after {
      content: ""; position: absolute; left: 0; bottom: -1px; width: 100%; height: 3px;
      background: #c6472a; transform-origin: 0 50%;
      animation: ej-progress linear both; animation-timeline: scroll(root);
    }
  }
}
@keyframes ej-rise { from { opacity: 0; transform: translateY(1.5rem); } to { opacity: 1; transform: none; } }
@keyframes ej-progress { from { transform: scaleX(0); } to { transform: scaleX(1); } }

/* A plain timeline is an index: the marker in the display face, the entry beside it, two columns when there is room. */
.st-timeline:not([data-style]) .st-tl-rows { display: grid; grid-template-columns: repeat(auto-fit, minmax(19rem, 1fr)); gap: 0 2.5rem; max-width: 56rem; margin-top: 1.25rem; }
.st-timeline:not([data-style]) .st-tl-row { display: grid; grid-template-columns: 2.75rem 1fr; align-items: start; padding: 0.95rem 0; border-top: 1px solid var(--gd-border); }
.st-timeline:not([data-style]) .st-tl-year { margin: 0; font-family: var(--gd-brand-font); font-size: 1.5rem; line-height: 1.25; color: #c6472a; }
.st-timeline:not([data-style]) .st-tl-body :where(h3, h4) { margin: 0 0 0.15rem; font-size: 1.1rem; line-height: 1.35; }
.st-timeline:not([data-style]) .st-tl-body p { margin: 0; color: var(--gd-muted); font-size: 0.97rem; }

/* The columned footer: the tagline in the display face on the left, three short lists on the right. */
.rf-footer:has(.rf-foot) { text-align: left; }
.rf-foot {
  max-width: 64rem; margin-inline: auto; padding-inline: clamp(1rem, 4vw, 3rem);
  display: grid; grid-template-columns: minmax(0, 1fr) minmax(0, 2fr); gap: 2.5rem 3rem; align-items: start;
}
.rf-foot-tagline { margin: 0 0 0.75rem; max-width: 18ch; text-wrap: balance; color: #fdf6ee; font-family: var(--gd-brand-font); font-size: 1.5rem; line-height: 1.2; }
.rf-foot-copy { margin: 0; color: #8fb3bb; font-size: 0.85rem; }
.rf-foot-cols { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 2rem 1.5rem; }
.rf-foot-col { display: flex; flex-direction: column; align-items: flex-start; gap: 0.55rem; }
.rf-foot-col h4 { margin: 0 0 0.35rem; color: #ff9d7d; font: 800 0.72rem / 1.2 var(--gd-font); letter-spacing: 0.14em; text-transform: uppercase; }
.rf-foot-col a { text-decoration: none; }
.rf-foot-col a:hover { text-decoration: underline; }
@media (max-width: 48rem) {
  .rf-foot { grid-template-columns: 1fr; }
  .rf-foot-tagline { max-width: none; }
  .rf-foot-cols { grid-template-columns: repeat(2, minmax(0, 1fr)); }
}

/* The announcement is a thin strip of the hero's ink above the header. */
.rf-announce { background: #0f1e2b; color: #dcebee; text-align: center; font-size: 0.875rem; padding: 0.45rem 1rem; }
.rf-announce a { color: #ffb9a0; font-weight: 700; text-underline-offset: 0.2em; }

/* The light/dark switch: a small sky. A sun over pale water by day; it slides across and becomes a moon among stars by night. */
.rf-theme-toggle {
  position: relative; overflow: hidden; flex: none; width: 3.5rem; height: 1.75rem; padding: 0;
  border: 0; border-radius: 999px; cursor: pointer;
  background: linear-gradient(100deg, #f6d9a4, #a9e0e4 70%);
  box-shadow: inset 0 1px 3px rgba(15, 30, 43, 0.28);
  transition: background-color 0.5s ease, box-shadow 0.5s ease;
}
.rf-theme-toggle::before, .rf-theme-toggle::after { content: ""; position: absolute; transition: opacity 0.5s ease, transform 0.5s ease; }
/* Day: two soft clouds on the right. */
.rf-theme-toggle::before {
  right: 0.45rem; top: 0.72rem; width: 0.8rem; height: 0.36rem; border-radius: 999px; background: #ffffff;
  box-shadow: 0.28rem -0.2rem 0 -0.02rem #ffffff, -0.3rem 0.24rem 0 -0.06rem rgba(255, 255, 255, 0.8);
}
/* Night: three stars on the left. */
.rf-theme-toggle::after {
  left: 0.6rem; top: 0.45rem; width: 2px; height: 2px; border-radius: 50%; background: #fdf6ee; opacity: 0; transform: translateY(0.5rem);
  box-shadow: 0.55rem 0.5rem 0 0 #fdf6ee, 1rem -0.05rem 0 -0.3px #fdf6ee;
}
.rf-theme-toggle-icon {
  position: absolute; top: 0.2rem; left: 0.2rem; width: 1.35rem; height: 1.35rem; border-radius: 50%;
  background: #f4a93a; box-shadow: 0 0 0 0.18rem rgba(244, 169, 58, 0.3);
  transition: transform 0.5s cubic-bezier(0.5, 1.5, 0.5, 1), background 0.5s ease, box-shadow 0.5s ease;
}
.rf-theme-toggle:hover .rf-theme-toggle-icon { box-shadow: 0 0 0 0.28rem rgba(244, 169, 58, 0.3); }
.rf-theme-toggle:focus-visible { outline: 2px solid var(--gd-accent); outline-offset: 3px; }
html[data-theme="dark"] .rf-theme-toggle { background: linear-gradient(100deg, #1c3550, #0a1520 70%); box-shadow: inset 0 0 0 1px #2c4a60; }
html[data-theme="dark"] .rf-theme-toggle::before { opacity: 0; transform: translateY(0.5rem); }
html[data-theme="dark"] .rf-theme-toggle::after { opacity: 1; transform: none; }
html[data-theme="dark"] .rf-theme-toggle-icon {
  transform: translateX(1.75rem);
  background: radial-gradient(circle at 34% 36%, #cfd8d8 0 14%, transparent 15%), radial-gradient(circle at 66% 62%, #cfd8d8 0 10%, transparent 11%), #fdf6ee;
  box-shadow: 0 0 0 0.18rem rgba(253, 246, 238, 0.14);
}
html[data-theme="dark"] .rf-theme-toggle:hover .rf-theme-toggle-icon { box-shadow: 0 0 0 0.28rem rgba(253, 246, 238, 0.14); }
@media (prefers-reduced-motion: reduce) { .rf-theme-toggle, .rf-theme-toggle::before, .rf-theme-toggle::after, .rf-theme-toggle-icon { transition: none; } }

/* The dark side: the same night dive, all the way down the page. */
html[data-theme="dark"] :is(.st-cell, .st-gal-cell, .st-car-cell) { background: var(--gd-surface); box-shadow: 0 0 0 1px var(--gd-border); }
html[data-theme="dark"] .st-grid[data-cols="1"] .st-cell { background: none; box-shadow: none; }
html[data-theme="dark"] :is(.st-prose, .st-cell, .st-gal-cell, .st-car-cell, .st-person, .st-tl-body) a { color: #7fd6df; }
html[data-theme="dark"] :not(pre) > span.st-code { background: rgba(60, 195, 208, 0.16); }
html[data-theme="dark"] pre.st-code { border-color: #223746; box-shadow: none; }
html[data-theme="dark"] .st-quote[class*="st-callout-"] { background: #0f2c35; }
html[data-theme="dark"] .st-quote[class*="st-callout-"] > p:first-child { color: #7fd6df; }
html[data-theme="dark"] .st-quote.st-callout-tip { background: #11301f; }
html[data-theme="dark"] .st-quote.st-callout-tip > p:first-child { color: #7fd3a4; }
html[data-theme="dark"] .st-quote.st-callout-warning { background: #33201b; }
html[data-theme="dark"] .st-quote.st-callout-warning > p:first-child { color: #ff9d7d; }
html[data-theme="dark"] .st-table th { background: #0f2c35; }
html[data-theme="dark"] .st-turn[data-side="right"] .st-bubble { background: #fdf6ee; color: #0f1e2b; border-color: #fdf6ee; }
html[data-theme="dark"] .st-turn[data-side="right"] .st-bubble::before, html[data-theme="dark"] .st-turn[data-side="right"] .st-bubble::after { border-left-color: #fdf6ee; }
html[data-theme="dark"] :is(.st-ord-num, .st-timeline:not([data-style]) .st-tl-year, .st-grid[data-cols="1"] .st-cell::before) { color: #ff8a66; }
html[data-theme="dark"] .rf-footer { border-top: 1px solid #223746; }
html[data-theme="dark"] .rf-announce { border-bottom: 1px solid #223746; }

/* Links in running text: a thin underline of colour that fills up like a highlighter when pointed at. */
.st-prose :is(p, li, td) a:not([class]) {
  text-decoration: none; padding-inline: 0.08em; margin-inline: -0.08em; border-radius: 3px;
  background: linear-gradient(rgba(20, 163, 179, 0.28), rgba(20, 163, 179, 0.28)) no-repeat 0 100% / 100% 0.12em;
  transition: background-size 0.25s ease;
}
.st-prose :is(p, li, td) a:not([class]):is(:hover, :focus-visible) { background-size: 100% 100%; }
html[data-theme="dark"] .st-prose :is(p, li, td) a:not([class]) { background-image: linear-gradient(rgba(60, 195, 208, 0.3), rgba(60, 195, 208, 0.3)); }

/* Point at one card and its neighbours step back. Only where there is a pointer to point with. */
@media (hover: hover) {
  .st-grid:not([data-cols="1"]) .st-cell { transition: opacity 0.25s ease, transform 0.25s ease; }
  .st-grid:not([data-cols="1"]) .st-cells:has(.st-cell:hover) .st-cell:not(:hover) { opacity: 0.5; }
  .st-grid:not([data-cols="1"]) .st-cell:hover { transform: translateY(-3px); }
}

/* The main hero button wears a slowly turning ring of the site's two colours. */
@property --ej-turn { syntax: "<angle>"; inherits: false; initial-value: 0deg; }
.st-hero a.st-hero-btn.st-hero-btn-primary {
  border: 2px solid transparent;
  background: linear-gradient(#fdf6ee, #fdf6ee) padding-box, conic-gradient(from var(--ej-turn), #3cc3d0, #fdf6ee 25%, #ff8a66 50%, #fdf6ee 75%, #3cc3d0) border-box;
}
@keyframes ej-turn { to { --ej-turn: 360deg; } }

@media (prefers-reduced-motion: no-preference) {
  .st-hero a.st-hero-btn.st-hero-btn-primary { animation: ej-turn 5s linear infinite; }
  /* Switching light and dark is a fade, not a flash. */
  body, .rf-header, .rf-main section { transition: background-color 0.45s ease, color 0.45s ease; }
  /* The rule above each step of an index draws itself in as the step scrolls into view. */
  @supports (animation-timeline: view()) {
    .st-timeline:not([data-style]) .st-tl-row { border-top-color: transparent; position: relative; }
    .st-timeline:not([data-style]) .st-tl-row::before {
      content: ""; position: absolute; top: -1px; left: 0; width: 100%; height: 2px; background: #c6472a; transform-origin: 0 50%;
      animation: ej-progress linear both; animation-timeline: view(); animation-range: entry 20% cover 40%;
    }
  }
}

/* The roster is body copy, not fine print. */
.st-person-body { font-size: 0.95rem; }
.st-person-role { font-size: 0.8rem; }
```
