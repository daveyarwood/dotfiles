# Lavish artifacts

The default look for Lavish artifacts: CC-29 Light, a dark canvas with light
paper cards, and Lora for headings with Karla for body. Use this instead of the
built-in `luxury` theme.

The palette is [CC-29](https://lospec.com/palette-list/cc-29) by Alpha6,
lightened: the paper is opened to `#faf8ee` and the ink softened to `#2e2b33`.
The fonts are [Lora](https://fonts.google.com/specimen/Lora),
[Karla](https://fonts.google.com/specimen/Karla), and
[JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono), all from
Google Fonts.

## Palette

| Role | Colour |
| --- | --- |
| Canvas | `#2e2b33` |
| Card and reading surface | `#faf8ee` |
| Card text | `#2e2b33` |
| Canvas text | `#faf8ee` |
| Primary | `#3f72b8` |
| Secondary | `#b45252` |
| Accent | `#68c2d3` |
| Success | `#476b69` |
| Warning | `#d3a068` |
| Error | `#b45252` |

Body text clears 13:1 on the paper. Every semantic pairing clears 4.5:1. The
canvas is dark and the cards are light, so the page needs the shell rules below
or the text will be the wrong colour on one of the two surfaces.

## Copy-paste

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500&family=Karla:wght@400;500;600&family=Lora:wght@400;500;600&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/daisyui@5.5.19/daisyui.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/daisyui@5.5.19/themes.css">
<script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4.2.4/dist/index.global.js"></script>
<style>
  [data-theme="cc-light"] {
    color-scheme: light;
    --radius-selector: 0.55rem;
    --radius-field: 0.42rem;
    --radius-box: 0.9rem;
    --border: 1px;
    --depth: 0;
    --noise: 0;
    --color-base-100: #faf8ee;
    --color-base-200: #f2eee1;
    --color-base-300: #e4dcc9;
    --color-base-content: #2e2b33;
    --color-primary: #3f72b8;
    --color-primary-content: #ffffff;
    --color-secondary: #b45252;
    --color-secondary-content: #ffffff;
    --color-accent: #68c2d3;
    --color-accent-content: #062a30;
    --color-neutral: #45444f;
    --color-neutral-content: #ffffff;
    --color-info: #3f72b8;
    --color-info-content: #ffffff;
    --color-success: #476b69;
    --color-success-content: #f2f0e5;
    --color-warning: #d3a068;
    --color-warning-content: #2a1c08;
    --color-error: #b45252;
    --color-error-content: #ffffff;
    --font-display: 'Lora', Georgia, serif;
    --font-body: 'Karla', system-ui, sans-serif;
    --font-mono: 'JetBrains Mono', ui-monospace, monospace;
  }

  html[data-shell="dark"] {
    --page-bg: var(--color-base-content);
    --page-ink: var(--color-base-100);
  }
  body {
    background: var(--page-bg);
    color: var(--page-ink);
    font-family: var(--font-body);
  }
  :where(.bg-base-100, .bg-base-200, .bg-base-300, .card) {
    color: var(--color-base-content);
  }
  h1, h2, h3, h4, .display { font-family: var(--font-display); }
  code, pre, .mono { font-family: var(--font-mono); }

  /* Optional helpers for prose that sits directly on the canvas. */
  .page-sub { color: var(--page-ink); opacity: 0.72; }
  .page-note { color: var(--page-ink); opacity: 0.6; }
  .page-rule { border-color: color-mix(in srgb, var(--page-ink) 22%, transparent); }
</style>
```

Set `<html data-theme="cc-light" data-shell="dark">`. Put prose on the canvas and
cards on `bg-base-100`. A card gets its ink back from the shell rule, so body
text inside it is dark on paper.

## Editing

Lavish reloads on every write to the served file, and each reload runs the
layout check. Build a revision on a scratch copy in the same directory, then
rename it over the live file once:

```sh
cp page.html .scratch-page.html
# make every edit on .scratch-page.html
mv .scratch-page.html page.html
```

The rename stays on one filesystem, so the browser sees one reload. Editing the
live file directly means one layout-check popover per write.

## Where this lives

This file is `~/.dotfiles/.agents/lavish.md`. `~/.dotfiles/.agents/AGENTS.md`
points at it, and both Claude Code and OpenCode load that file every session.
It sits outside `~/.dotfiles/.agents/skills/lavish/`, so updating the lavish
skill with `npx skills add` does not touch it.
