---
sitetile-page: markdown
title: What plain markdown draws
description: Callouts, speech bubbles, tables, checklists and anchors: everything a feelreef page draws from ordinary markdown, before you name a section type at all.
image: /share.png
---

## What plain markdown draws
%% sitetile: hero %%
[Every CORAL](/corals) shows the fourteen section types. This page is the other half: what the renderer does with ordinary markdown inside a section, before you name any layout at all. Each specimen is followed by the text that produced it.

## On this page
%% sitetile: tagcloud %%
- [Callouts](#callouts)
- [Speech bubbles](#dialogue)
- [Tables](#tables)
- [Checklists](#checklist)
- [Numbered sections](#ordered)
- [Anchors](#anchors)

## Callouts {#callouts}
%% sitetile: prose %%
A quote whose first line is a tag in square brackets becomes a callout. The word after the `!` is yours to choose; it becomes a class name the theme can colour.

> [!note] Worth knowing
> Nothing on this page uses a section type other than `prose`, apart from the list of links above and the button at the bottom.

> [!tip] A habit that pays
> Read your own site out with `get_pages` once, today, and keep the files. It takes one call.

> [!warning] Not built yet
> There is still no single archive holding your content, theme and every original image. [The manual](/leaving-reef) says how to assemble it yourself.

```markdown
> [!warning] Not built yet
> There is still no single archive holding your content, theme and every original image.
```

## Speech bubbles {#dialogue}
%% sitetile: prose %%
A quote that opens with a bold name on a line of its own, and speech on the lines beneath, becomes one turn of a conversation. Consecutive turns form an exchange; the first speaker sits on the left. The exchange below is an illustration of how an edit to a site like this one is asked for, not a transcript.

> **Owner**
> The questions page is nine small cards. Can it read more like a list?

> **Assistant** · on the preview
> It is one numbered column now, every answer open. Nothing is live yet.
>
> Have a look at the preview, and say when it should go out.

> **Owner**
> Looks right. Publish it.

```markdown
> **Owner**
> Looks right. Publish it.

> **Assistant** · on the preview
> It is one numbered column now, every answer open.
```

The text after `·` on the name line is a small label beside the name: a time, a role. Put the speech itself on the name line and the whole thing stays an ordinary quote.

## Tables {#tables}
%% sitetile: prose %%
A table with a header row, written the usual way:

| You write | It becomes | Where it lives |
|---|---|---|
| `home.md` | `/` | `ir/` |
| `_theme.md` | `theme.css` | `ir/`, then the repo root |
| `logo.svg` | `/logo.svg` | `assets/` |

Leave the `|---|` line out and there is no header at all, which is the right shape for a list of labels and values:

| Renderer | `packages/sitetile`, MIT-licensed |
| Source of this site | `github.com/feelreef/site-ejecta` |
| Build output | Static HTML and CSS |
| Needed to rebuild | Node 22.12 or newer |

```markdown
| Renderer | `packages/sitetile`, MIT-licensed |
| Source of this site | `github.com/feelreef/site-ejecta` |
```

## Checklists {#checklist}
%% sitetile: prose %%
A list item that starts with square brackets is a task. The boxes are drawn, not clickable: the state lives in the markdown, so ticking one is an edit.

- [x] Pages read out with `get_pages`
- [x] `_site.md` and `_theme.md` included
- [ ] Images collected from `assets/`
- [ ] History copied with `list_history`

```markdown
- [x] Pages read out with `get_pages`
- [ ] Images collected from `assets/`
```

Two tildes on each side ~~strike a phrase through~~, and three dashes on a line of their own draw a rule:

---

## Numbered sections {#ordered}
%% sitetile: prose ordered align=left %%
With `ordered` on the `%%` line, each `###` inside the section becomes a numbered item.

### Write
Say what should change. The page's markdown is rewritten and committed.

### Preview
The site is built to a preview address that visitors never see.

### Publish
A person says go. Only then does the live site change.

## Anchors {#anchors}
%% sitetile: prose %%
End a heading with an id in braces and that id is the address of the section: `## Anchors {#anchors}` is what makes the link at the top of this page land here. Without one, a section's id is its position on the page, and it moves the day you add a section above it.

```markdown
## Anchors {#anchors}
```

## The section types
%% sitetile: cta button="Every CORAL"→/corals %%
Fourteen layouts, each used once, each with its markdown printed underneath.
