# tintwork

Design tokens, base styles and web fonts shared across asuforce sites. Plain CSS, no build step.

```text
tintwork/
├── tokens.css   # :root custom properties: color (dark and light), font stacks, layout, motion
├── base.css     # reset, body, selection, focus ring, skip link, .container
├── fonts.css    # @font-face for the bundled fonts
└── fonts/       # woff2 files with each family's OFL.txt
```

## Use

Vite or Astro, from a git tag:

```sh
npm install github:Asuforce/tintwork#v0.2.0
```

```js
import '@asuforce/tintwork/fonts.css'
import '@asuforce/tintwork/tokens.css'
import '@asuforce/tintwork/base.css'
```

Without npm, copy the three CSS files and `fonts/` from a tag into your project and keep the relative paths between `fonts.css` and `fonts/`.

Components read the tokens with `var(--…)`, so a site keeps its own layout and page styles on top of these files.

## Tokens

Dark is the default. `:root[data-theme="light"]` overrides the colors that change.

| Group | Tokens |
|---|---|
| Surface | `--bg`, `--surface`, `--rule` |
| Text | `--text`, `--text-soft`, `--muted` |
| Accent | `--accent`, `--on-accent`, `--accent-text`, `--focus`, `--thumb` |
| Status colors (opt-in) | Warning `--tw-warn-text`, `--tw-warn-bg` · Danger/error `--tw-err-text`, `--tw-err-bg` · Success `--tw-ok-text`, `--tw-ok-bg` |
| Font | `--font`, `--display`, `--mono` |
| Type roles (opt-in) | Headings: `--tw-type-heading-lg` (1.5rem / 24px), `--tw-type-heading-md` (1.25rem / 20px), `--tw-type-heading-sm` (1.125rem / 18px) · Body & UI: `--tw-type-body` (1rem / 16px), `--tw-type-support` (0.875rem / 14px), `--tw-type-label` (0.8125rem / 13px), `--tw-type-caption` (0.75rem / 12px) |
| Spacing (opt-in) | Base: `--tw-space-4` (4px), `--tw-space-8` (8px), `--tw-space-12` (12px), `--tw-space-16` (16px), `--tw-space-24` (24px), `--tw-space-32` (32px), `--tw-space-48` (48px) · Dense half-steps: `--tw-space-6` (6px), `--tw-space-10` (10px), `--tw-space-14` (14px) |
| Layout | `--nav-h`, `--gutter` |
| Motion | `--ease` |

`--accent` is a neon fill and reads poorly on the light background, so use `--accent-text` when the accent colors text.

The theme attribute is set by the site. tintwork ships no script.

Spacing tokens are opt-in and theme-independent: 4/8/12/16/24/32/48px form the base scale, and 6/10/14px are half-steps for dense UI. Importing the tokens alone leaves existing styles unchanged.

The font stacks end with Japanese fallbacks because none of the bundled fonts cover Japanese glyphs.

## Type and labels

Use the type roles in app-level CSS; importing the tokens does not change
existing text sizes. All seven roles are opt-in and theme-independent:
`--tw-type-heading-lg` (1.5rem / 24px), `--tw-type-heading-md` (1.25rem / 20px),
`--tw-type-heading-sm` (1.125rem / 18px), `--tw-type-body` (1rem / 16px),
`--tw-type-support` (0.875rem / 14px), `--tw-type-label` (0.8125rem / 13px),
and `--tw-type-caption` (0.75rem / 12px).

11px and 15px are not added as separate tokens: map 11px to
`--tw-type-caption` (12px), and map 15px to `--tw-type-body` (16px) or
`--tw-type-support` (14px) depending on role. `line-height` is not tokenized;
see `docs/DESIGN.md` for recommended guidelines.

Keep ordinary names and metadata as text, not pills.
Use a visible word for meaningful status (not color alone); the app decides
what counts as a status and how or whether to announce it.

To color a status, pair its `-text` and `-bg` tokens in app-level CSS and keep
a visible label such as “Needs review”. Each pair meets WCAG AA contrast for
normal text in both themes. Importing the tokens alone leaves existing styles
unchanged.

```html
<p class="entry-meta">Updated by <strong>Aki</strong></p>
<p class="entry-status">Needs review</p>
<p class="entry-value">¥12,345</p>
```

```css
.entry-meta { color: var(--text-soft); font-size: var(--tw-type-support); }
.entry-status {
  color: var(--tw-warn-text);
  background-color: var(--tw-warn-bg);
  border-inline-start: 2px solid currentColor;
  padding-inline-start: 0.5rem;
  font-size: var(--tw-type-label);
}
.entry-value { font-variant-numeric: tabular-nums; }
```

Use tabular figures where changing or aligned values need stable digit widths;
keep the existing font unless the app has a reason to use `--mono`.

## Fonts

The files in `fonts/` are the unmodified woff2 files from each upstream, with the upstream license text next to them.

| Family | Weights | License | Source |
|---|---|---|---|
| D-DIN | 700 | OFL 1.1 | https://github.com/amcchord/datto-d-din |
| Archivo | 300, 400 | OFL 1.1 | https://github.com/Omnibus-Type/Archivo |
| JetBrains Mono | 400 | OFL 1.1 | https://github.com/JetBrains/JetBrainsMono |

D-DIN has the reserved font name "D-DIN". Do not convert, subset or rename the file.

## License

The CSS is MIT (see `LICENSE`). The fonts keep their own licenses, found in `fonts/<family>/OFL.txt`.

See `docs/DESIGN.md` for the design notes (Japanese).

## Optional navigation

Import `@asuforce/tintwork/components/navigation.css` after tokens and base.
The styles apply only to the navigation classes. In v0.2.0 their
outer surface and links are square by default.

```text
tintwork: surface → items → link states
site:     position → breakpoint → current section → animation
```

```html
<nav class="tw-nav tw-nav--clear" aria-label="Main">
  <ul class="tw-nav__items">
    <li><a class="tw-nav__link" href="/" aria-current="page">Home</a></li>
    <li><a class="tw-nav__link" href="/settings">Settings</a></li>
  </ul>
</nav>
```

Use `tw-nav--column` for vertical navigation or `tw-nav--bottom` for a
horizontal bottom bar. These modifiers do not set fixed positioning or
breakpoints. The site owns responsive layout, safe-area insets, content
clearance, theme selection and `aria-current` updates (`page` for routes,
`location` for sections; omit it on other links).

The optional stylesheet defines `--nav-*` surface and state tokens for dark
and light themes. Current links use the existing accent text token; hover
uses blue and keyboard focus uses `--focus`. Clear surfaces fall back to an
opaque background without backdrop filtering. Override tokens on the nav
when a site needs another surface. Keep long labels readable by selecting
an appropriate layout rather than shrinking them.

## Upgrading from v0.1.1 to v0.2.0

Navigation changed from a 12px outer radius / 8px link radius to square
corners. Remove local zero-radius overrides if they only reproduce the new
default. To keep a rounded appearance, set the two radii in site CSS loaded
after Tintwork. For example:

```css
.my-nav.tw-nav { border-radius: 12px; }
.my-nav .tw-nav__link { border-radius: 8px; }
```

The import paths, theme colors and link states are unchanged. Sites that
only import fonts, tokens and base have no visual change without opting in
to a new type role. Stay on v0.1.1 if you are not ready to migrate.
