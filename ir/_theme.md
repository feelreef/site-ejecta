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
gd-bg@dark: #14161b
gd-surface@dark: #1d2027
gd-text@dark: #d9dce2
gd-muted@dark: #949aa6
gd-accent@dark: #ff6b35
gd-accent-ink@dark: #1a0d06
gd-border@dark: #2c3037
gd-accent-deep@dark: #ff8a5c
gd-head@dark: #f2f4f7
gd-hair@dark: #23262d
gd-fg@dark: #f2f4f7
gd-nav-panel@dark: #1d2027
gd-nav-panel-ink@dark: #d9dce2
gd-soft@dark: #1a1d23
header: translucent
header-width: full-bleed
header-sticky: true
button: rect
band: contained
card: flat
cell-cta: off
corner: round
fonts: https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800&family=Young+Serif&display=swap
surface-shore: #fdeee7
surface-tide: #e4f5f3
---

## Custom CSS (leaves born-valid — the structured vocabulary could not express this)

```css
/* Headlines break into lines of similar length, so no single word is left alone on the last line. */
.st-hero h1 { text-wrap: balance; max-width: 20ch; letter-spacing: -0.01em; }

/* Hero: a wash of the two brand colours (teal, and the coral of the logo) instead of a blank band. */
.st-hero {
  background:
    radial-gradient(ellipse 55% 90% at 0% 0%, rgba(20, 163, 179, 0.24), transparent 70%),
    radial-gradient(ellipse 45% 80% at 100% 0%, rgba(198, 71, 42, 0.16), transparent 70%),
    linear-gradient(#ffffff, #f5fcfb);
  border-bottom: 1px solid var(--gd-border);
}
.st-hero > p { max-width: 58ch; margin-inline: auto; font-size: 1.125rem; text-wrap: pretty; }

/* One page frame: every section shares a left edge, and running text keeps a readable measure inside it. */
.rf-main section[class^="st-"]:not(.st-full-bleed) { max-width: 64rem; }
.st-prose > :where(p, ul, ol, h2, h3, blockquote) { max-width: 72ch; }
.st-prose > pre { max-width: 52rem; }
.st-form { max-width: 40rem; }

/* Header: the call to action is a button in the logo's coral, and the wordmark makes room for it on a phone. */
.rf-header-cta {
  background: #c6472a; color: #ffffff; text-decoration: none; font-weight: 700;
  padding: 0.45rem 1.05rem; border-radius: 999px;
}
.rf-header-cta:hover { background: #a83a20; }
@media (max-width: 40rem) {
  .rf-logo-img { height: 28px; width: auto; }
  .rf-header { gap: 0.75rem; }
  .rf-header-cta { margin-left: auto; padding: 0.35rem 0.8rem; font-size: 0.85rem; }
}

/* Code: dark blocks give the page rhythm; inline code gets a quiet tint. */
pre.st-code {
  background: #12212f; color: #dcebee; border-color: #12212f; border-radius: 14px;
  font-family: ui-monospace, SFMono-Regular, Menlo, "Roboto Mono", monospace;
  font-size: 0.875rem; line-height: 1.65;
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

/* Cards sit on white with a soft shadow, so they read as objects on the tinted page. */
.st-cell, .st-gal-cell, .st-car-cell {
  background: #ffffff;
  box-shadow: 0 1px 2px rgba(26, 42, 58, 0.04), 0 10px 28px -16px rgba(26, 42, 58, 0.18);
}

/* The closing call to action is a dark band. */
.st-cta { background: #12212f; color: #ffffff; }
.st-cta h2 { color: #ffffff; }
.st-cta p { color: #c2d6da; margin-top: 1.25rem; }
.st-cta { padding-block: 3.5rem; }
@media (max-width: 40rem) { .st-hero > p { font-size: 1rem; } }
.st-cta p a { color: #7fd6df; }

/* The grouped collection keeps the same frame as every other section. */
.st-collection-head-inner, .st-collection-belt-inner { max-width: calc(64rem - 2 * clamp(1rem, 4vw, 3rem)); }

/* On a phone a carousel shows one card and a peek of the next, instead of three slivers. */
@media (max-width: 40rem) { .st-carousel .st-car-cell { flex-basis: 82%; } }

/* The roster is body copy, not fine print. */
.st-person-body { font-size: 0.95rem; }
.st-person-role { font-size: 0.8rem; }
```
