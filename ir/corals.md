---
sitetile-page: corals
image: /share.png
title: Every coral, rendered
description: All fourteen feelreef section types, each used once on real content, with the markdown that produced it printed directly underneath.
---
## Every coral, rendered
%% sitetile: hero %%
A page on this site is a stack of sections, and each section names the shape it wants — a coral. Here is every one of the layout kind, used once on real content, with the markdown that produced it printed directly underneath.

## hero, written out
%% sitetile: prose %%
You write this — you get the banner above.

```markdown
## Every coral, rendered
%% sitetile: hero %%
A page on this site is a stack of sections, and each section names the shape it wants — a coral. Here is every one of the layout kind, used once on real content, with the markdown that produced it printed directly underneath.
```

`hero` is the banner at the top of a page. Every section is the same three parts: a `##` heading, one `%%` line naming the coral, then ordinary markdown underneath.

## Prose is the plain one
%% sitetile: prose %%
`prose` is a block of body text, and it is what you get when you name nothing else. Headings, links, lists, tables and fenced code behave the way they do in any markdown file. Every explanation on this page — including this one — is a `prose`.

## prose, written out
%% sitetile: prose %%
You write this:

```markdown
## Prose is the plain one
%% sitetile: prose %%
`prose` is a block of body text, and it is what you get when you name nothing else. Headings, links, lists, tables and fenced code behave the way they do in any markdown file. Every explanation on this page — including this one — is a `prose`.
```

Every section starts with a `##` heading, and the `%%` line must be the very next line after it. A `%%` line that hugs nothing is not a type line at all — it is ordinary text, and it prints on the page exactly as you typed it, sentinel and all. Leave the `%%` line out and the section is still a `prose`, because prose is what a section is when it names nothing.

## Three things that leave with you
%% sitetile: grid cols=3 %%
### Your pages
Markdown files under `ir/`. The file name is the URL: `home.md` is `/`, `demo.md` is `/demo`.
### Your look
Tokens in `ir/_theme.md`, compiled into a `theme.css` that sits in the same repo.
### Your files
Anything you upload lives in `assets/` and is served from the site's root.

## grid, written out
%% sitetile: prose %%
You write this:

```markdown
## Three things that leave with you
%% sitetile: grid cols=3 %%
### Your pages
Markdown files under `ir/`. The file name is the URL: `home.md` is `/`, `demo.md` is `/demo`.
### Your look
Tokens in `ir/_theme.md`, compiled into a `theme.css` that sits in the same repo.
### Your files
Anything you upload lives in `assets/` and is served from the site's root.
```

`grid` turns every `###` into a card, and `cols=` says how many sit on a row before it wraps.

## What the folder actually holds
%% sitetile: gallery cols=3 %%
### ir/
Every page as a markdown file, plus the two config files, `_site.md` and `_theme.md`.
### theme.css
One block of CSS custom properties, compiled from the tokens in `_theme.md`.
### assets/
Uploads, served from the site root — including the wordmark in this site's header and the square mark in its browser tab.

## gallery, written out
%% sitetile: prose %%
You write this:

```markdown
## What the folder actually holds
%% sitetile: gallery cols=3 %%
### ir/
Every page as a markdown file, plus the two config files, `_site.md` and `_theme.md`.
### theme.css
One block of CSS custom properties, compiled from the tokens in `_theme.md`.
### assets/
Uploads, served from the site root — including the wordmark in this site's header and the square mark in its browser tab.
```

`gallery` is `grid`'s image-first cousin: give a card a leading image and it floats up into a figure above the text. These three carry no image, which is what a `gallery` card looks like without one.

## The tools, as cards you can filter
%% sitetile: grid cols=3 filter="All" more="The manual uses them in order=/leaving-reef" %%
### list_pages [Reading]
Every page, post and config file in the site.
### get_pages [Reading]
Up to a hundred files in one call.
### list_history [Reading]
The commit log, newest first.
### save_page [Writing]
Writes one page's whole markdown and commits it.
### upload_asset [Writing]
Puts a file into `assets/`.
### build_preview [Shipping]
Builds the site to a preview address.

## grid with a filter, written out
%% sitetile: prose %%
You write this:

```markdown
## The tools, as cards you can filter
%% sitetile: grid cols=3 filter="All" more="The manual uses them in order=/leaving-reef" %%
### list_pages [Reading]
Every page, post and config file in the site.
### save_page [Writing]
Writes one page's whole markdown and commits it.
```

A word in square brackets after a card's title is its badge. `filter=` turns the badges into a row of pills that show one kind at a time, and its value is the label of the pill that shows them all. `more=` adds one link underneath.

## Six files, at their real proportions
%% sitetile: grid cards=image pack=masonry %%
### ir/home.md
![The first lines of home.md: frontmatter, then two sections, each a heading and a layout line](/tiles/home-md.svg)
A page. Frontmatter, then sections.
### ir/_site.md
![Part of _site.md: brand, logo, navigation and copyright, one per line](/tiles/site-md.svg)
The header, the footer and the brand.
### ir/_theme.md
![Part of _theme.md: colour tokens, then their dark values](/tiles/theme-md.svg)
The look, as tokens.
### theme.css
![theme.css: the tokens compiled into CSS custom properties](/tiles/theme-css.svg)
The same tokens, compiled.
### assets/
![The assets folder: the wordmark, the icon, two illustrations, a folder and a redirects file](/tiles/assets.svg)
Everything served from the site root.
### assets/_redirects
![The redirects file: an old address, a new address and a status on each line](/tiles/redirects.svg)
Old addresses, one per line.

## grid as an image wall, written out
%% sitetile: prose %%
You write this:

```markdown
## Six files, at their real proportions
%% sitetile: grid cards=image pack=masonry %%
### ir/home.md
![The first lines of home.md](/tiles/home-md.svg)
A page. Frontmatter, then sections.
```

`cards=image` puts each card's picture first, and `pack=masonry` lets cards of different heights close up instead of leaving gaps. The six pictures are drawings of this site's own files, not screenshots.

## The manual, in order
%% sitetile: carousel cols=3 %%
### ① See what is there
`list_pages` returns every page and post, plus the two config files most people forget.
### ② Take the pages
`get_pages` reads up to a hundred files at once and hands back the markdown itself.
### ③ Take your look
`ir/_theme.md` is the source of your theme; `theme.css` is the compiled version.
### ④ Take the pictures
Everything in `assets/` is already public at your own site's root.
### ⑤ Take the history
Every edit is a commit, and each carries the sentence that asked for it.
### ⑥ Build it elsewhere
`npm run build` against the public renderer, on your machine, with no account.

## carousel, written out
%% sitetile: prose %%
You write this:

```markdown
## The manual, in order
%% sitetile: carousel cols=3 %%
### ① See what is there
`list_pages` returns every page and post, plus the two config files most people forget.
### ② Take the pages
`get_pages` reads up to a hundred files at once and hands back the markdown itself.
```

`carousel` lays the same kind of cards out as a row you scroll sideways, with arrows at the ends. `cols=` is how many are visible at once. Six cards are quoted short here; the manual has all eight steps in full.

## The tools, grouped
%% sitetile: collection link=Read the manual→/leaving-reef %%
### Reading
#### list_pages
Every page, post and config file in the site.
#### get_pages
Up to a hundred files in one call: path, markdown, version.
#### list_history
The commit log, newest first, each entry with the sentence that asked for the edit.
### Writing
#### save_page
Writes one page's whole markdown and commits it.
#### save_pages
Writes many pages as a single commit, all or nothing.
#### upload_asset
Puts a file into `assets/`, in the site's own repo.
### Shipping
#### build_preview
Builds the site and deploys it to a preview URL.
#### verify_site
Checks that every file still parses and carries the frontmatter its schema needs.

## collection, written out
%% sitetile: prose %%
You write this:

```markdown
## The tools, grouped
%% sitetile: collection link=Read the manual→/leaving-reef %%
### Reading
#### list_pages
Every page, post and config file in the site.
#### get_pages
Up to a hundred files in one call: path, markdown, version.
```

`collection` reads `###` as a group and `####` as an item inside it, and puts a jump-pill at the top for each group. `link=` adds one destination at the end.

## The life of one edit
%% sitetile: timeline style=zigzag %%
### 01 · Asked
Someone says what they want changed, in their own words. That sentence is kept.
### 02 · Written
The page's markdown is rewritten in full and validated before anything is stored.
### 03 · Committed
The write lands as a git commit in the site's own repo, carrying the sentence from step 01.
### 04 · Built
The renderer turns `ir/*.md` and `theme.css` into static HTML and CSS.
### 05 · Deployed
The built folder goes to a preview URL. Going live is a separate, human step.

## timeline, written out
%% sitetile: prose %%
You write this:

```markdown
## The life of one edit
%% sitetile: timeline style=zigzag %%
### 01 · Asked
Someone says what they want changed, in their own words. That sentence is kept.
### 02 · Written
The page's markdown is rewritten in full and validated before anything is stored.
```

`timeline` sets each `###` as one row on a spine. `style=zigzag` alternates the rows left and right.

## Where the code lives
%% sitetile: social %%
Both halves of this page are on GitHub: the site it was written from, and the renderer that built it.

[This site's repo](https://github.com/feelreef/site-ejecta) · [The renderer](https://github.com/CVERInc/tile)

## social, written out
%% sitetile: prose %%
You write this:

```markdown
## Where the code lives
%% sitetile: social %%
Both halves of this page are on GitHub: the site it was written from, and the renderer that built it.

[This site's repo](https://github.com/feelreef/site-ejecta) · [The renderer](https://github.com/CVERInc/tile)
```

`social` is the "find us elsewhere" band: a caption and a row of link buttons.

## Everything on this site
%% sitetile: tagcloud %%
- [Home](/)
- [How to leave](/leaving-reef)
- [Demo](/demo)
- [Corals](/corals)
- [Questions](/faq)

## tagcloud, written out
%% sitetile: prose %%
You write this:

```markdown
## Everything on this site
%% sitetile: tagcloud %%
- [Home](/)
- [How to leave](/leaving-reef)
- [Demo](/demo)
- [Corals](/corals)
- [Questions](/faq)
```

`tagcloud` takes a plain markdown list of links and sets it as a weighted cloud.

## Who has to exist for this page to exist
%% sitetile: people cols=2 shape=logo %%
### Stays behind when you leave
#### feelreef [the editor · the host]
The service these pages were written and built through. It runs the preview and the publish; neither is part of what you take away.
links: feelreef.com=https://feelreef.com
### Open to anyone
#### CVERInc/tile [the renderer]
`packages/sitetile`, the MIT-licensed renderer that turns this folder of markdown into static HTML.
links: CVERInc/tile=https://github.com/CVERInc/tile
#### feelreef/site-ejecta [this site]
The folder these pages are built from, public and complete.
links: feelreef/site-ejecta=https://github.com/feelreef/site-ejecta

## people, written out
%% sitetile: prose %%
You write this:

```markdown
## Who has to exist for this page to exist
%% sitetile: people cols=2 shape=logo %%
### Stays behind when you leave
#### feelreef [the editor · the host]
The service these pages were written and built through.
links: feelreef.com=https://feelreef.com
### Open to anyone
#### CVERInc/tile [the renderer]
```

`people` is a roster — of people, or of the organisations they stand for. Roles go in brackets after the name, `shape=logo` squares off the portrait, and a `links:` line adds a row of named destinations. Use `####` for the names and each `###` above them becomes a group heading.

## A form, with nowhere to send it
%% sitetile: form submit="Send" %%
This is the markup only. A working form needs an `action` — a URL belonging to a service that receives the submission — and this site has none, because nothing here collects anything. So the button is drawn switched off.

### Your name
### Your email {email}
### What you are trying to take with you {textarea}

## form, written out
%% sitetile: prose %%
You write this:

```markdown
## A form, with nowhere to send it
%% sitetile: form submit="Send" %%
This is the markup only. A working form needs an `action` — a URL belonging to a service that receives the submission — and this site has none, because nothing here collects anything. So the button is drawn switched off.

### Your name
### Your email {email}
### What you are trying to take with you {textarea}
```

`form` turns each `###` line into a field — `{email}` and `{textarea}` pick the kind — and `submit=` names the button. With no `action=`, the button is drawn disabled rather than left to fail. It is also the clearest example of what step ⑥ of [the manual](/leaving-reef) means by "anything a server was doing stays behind": the shape travels, the destination does not.

## Questions, folded
%% sitetile: faq %%
### Is this how the Questions page is set?
No. [Questions](/faq) prints its nine answers open, as a numbered list, because every one of them is meant to be read. This is the folded kind, for answers most visitors will skip.
### Does it need JavaScript?
No. Each question is a native `details` element, so the browser opens and closes it, and a search inside the page still finds the hidden text.
### Can the answers start open?
Yes. Add `open` to the `%%` line.

## faq, written out
%% sitetile: prose %%
You write this:

```markdown
## Questions, folded
%% sitetile: faq %%
### Does it need JavaScript?
No. Each question is a native `details` element, so the browser opens and closes it.
```

`faq` turns each `###` into a question that opens when pressed.

## Further reading
%% sitetile: links %%
- [The renderer's README](https://github.com/CVERInc/tile/blob/main/packages/sitetile/README.md) — The file syntax, published and marked LOCKED
- [This site's repo](https://github.com/feelreef/site-ejecta) — The folder these pages are built from
- [feelreef](https://feelreef.com) — The service that hosts it

## links, written out
%% sitetile: prose %%
You write this:

```markdown
## Further reading
%% sitetile: links %%
- [This site's repo](https://github.com/feelreef/site-ejecta) — The folder these pages are built from
```

`links` is a reading list: each item shows its name, the host it points at and your one-line reason for recommending it. Nothing is fetched from the other site.

## Read the manual
%% sitetile: cta button="How to leave"→/leaving-reef caption=before %%
Every step, with the real file and tool names. [The demo](/demo) rebuilds this site from its own markdown.

## cta, written out
%% sitetile: prose %%
You write this:

```markdown
## Read the manual
%% sitetile: cta button="How to leave"→/leaving-reef caption=before %%
Every step, with the real file and tool names. [The demo](/demo) rebuilds this site from its own markdown.
```

`cta` is a band with one clear action: a heading, the buttons, then whatever body text is left over as a caption underneath. `caption=before` puts that text above the buttons instead, as it is here.

## The one that is missing
%% sitetile: prose %%
One coral is left off this wall on purpose: `embed`, which emits raw HTML verbatim. It is the escape hatch for layouts no coral can express, and using it costs you the portability that the rest of this page is about.

There is a second kind this page does not show. feelreef also publishes corals that keep themselves up to date — a countdown, a calendar's next events, a corner button — and each goes on a page as a few lines of HTML that load a script from feelreef.com, so they come in through that same escape hatch. They are listed in [feelreef's own CORAL catalogue](https://feelreef.com/corals), which is generated from the engine and stays current; this page does not copy it.

What ordinary markdown draws inside a section, with no coral named at all, has [a page of its own](/markdown).
