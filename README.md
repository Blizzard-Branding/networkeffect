# The Network Effect landing page

A single-file static landing page for **The Network Effect**, an invite-only
business networking group in Sacramento. Invite requests run through a Google
Form.

> Connect ~ Contribute ~ Grow

Everything lives in [`index.html`](index.html) plus the files in `assets/`. No
build step, no dependencies beyond the Google Fonts stylesheet for Inter.

## House style

No em dashes anywhere in the copy. Use a comma, a colon, or a full stop
instead. En dashes stay in numeric ranges (`11:45am – 1:30pm`).

## Run it locally

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

A local server matters more than it used to: the page loads images from
`assets/`, which `file://` handles inconsistently.

## Deploy

The live site is **https://networkeffectsac.com**, served from Vercel and
deployed from the `main` branch. The canonical link and the Open Graph tags are
absolute URLs pointing there, so if the site moves, update `og:url`,
`og:image`, and `<link rel="canonical">` in `<head>`.

Publish the repository root. `index.html` is the entry point and `assets/` must
go with it.

## Design system

The page is built on the Network Effect design system:
<https://claude.ai/artifact/GXQaVNqhNHC1GZGwDkRri6>

CSS custom properties in `index.html` use the same token names as the system's
`tokens.json`, so values can be compared side by side. The `.ne-button`,
`.ne-card`, `.ne-display` and `.ne-tagline` rules are the system's
`components/bundle.css`, inlined to keep the page a single file. If you ever
load `bundle.css` directly, delete the inlined copies rather than running both.

### Where the page departs from the system, and why

| Decision | Reason |
| --- | --- |
| Display face is Josefin Sans, not DK Kaikoura | DK Kaikoura's licence was never cleared for public web use, so the page uses Josefin Sans, which the system already lists as the next fallback. The logo files still carry real DK Kaikoura lettering, so the lockup and the headings are close but not identical. |
| Long headings set in Inter, not the display face | The display face is set in caps and reads as one short line at a time. Headings like "Referrals are a by-product of trust, not a quota." run two lines, so they use Inter 600 at display sizes. Short headings use the display face. |
| Header is not sticky | The Offset lockup has a 240px minimum width, which makes a pinned bar about 100px tall. That costs more viewport than it is worth on a one-page site. |
| `--accent-on-tint` token added | `accent-text` is 4.76:1 on `surface-100` but only 4.33:1 on `surface-200`, under AA. Tinted sections use the new token: 9.48:1 light, 4.58:1 dark. |
| `.panel-cta` uses fixed hex, not tokens | That card is always white on a brand-filled panel. Theme tokens inverted in dark mode and left near-white text on a white card. |
| Icon colors swap by theme | `grow-pink` is 2.35:1 on the light tint and `network-indigo` is 1.24:1 on the dark one, both under the 3:1 wanted for a graphic. The grow icon uses `overlap-plum` in light and `grow-pink` in dark; the network icon uses `network-indigo` in light and `ink` in dark. |
| Offset shadow on display type is dark-theme only | The system says to add it at 40px and up. Against the light theme's indigo display type the dark shadow reads as a muddy edge rather than the crisp offset it is on the logo, so light drops it. Dark keeps it, where white type on a black shadow matches the lettering. Cards and buttons keep `shadow-offset` in both themes. |
| Animated blobs built in CSS | The system says the blob shapes live only in the logo files and must not be redrawn in code. The hero background breaks that rule with three drifting CSS fields in the brand colors. Done with the owner's explicit permission. They are soft color fields, not traced copies of the logo silhouettes. Remove `.hero-blobs` and its keyframes to revert. |
| Hero body text uses `ink`, not `ink-muted` | `ink-muted` has only 6.5:1 on white, which drops below AA over a blob overlap. `ink` has the headroom. |
| `--panel-deep` swaps color by theme | `network-indigo` disappears on the dark ground, as its own usage note says, so the dark theme uses `overlap-electric`. |

## Logo

| File | What it is |
| --- | --- |
| `assets/Offset.png` | Horizontal lockup, full resolution (5848×2364), exactly as the design system issues it |
| `assets/Overlaid.png` | Stacked lockup, full resolution (2932×2392), exactly as issued |
| `assets/Blobs.png` | The mark on its own, no wordmark (1200×970) |
| `assets/Offset-720.png` | Web rendition used in the header and footer |
| `assets/icon-180.png`, `assets/icon-512.png` | Favicon and app icon, the blob mark centered on a transparent square |

The two full-resolution lockups together are 1.1MB, far too heavy for a landing
page, so the page loads the smaller renditions instead. Those are straight
downscales: no crop, no recolor, no stretch. The originals stay in the repo as
the masters.

The Offset lockup renders at 240px wide, the system's minimum for it, at every
screen size including 320px. The Overlaid lockup is not currently used on the
page: the hero sets the name as text in DK Kaikoura rather than repeating the
lockup that is already in the header. `Overlaid.png` stays as a master for
social avatars, badges and slides.

**Do not** redraw the blobs, recolor them, crop them out of a lockup, stretch a
logo, retype the wordmark in another font, or remove the offset shadow from the
lettering. When you want the blob effect, place one of these files.

## Typography

- **Josefin Sans** for display type, from Google Fonts. Geometric and thin,
  close in character to the logo lettering.
- **Inter** for body copy, also from Google Fonts.

Josefin Sans is under the SIL Open Font License, so it is free to embed on a
public site. Nothing is self-hosted and there is no licence to clear.

### Caps are explicit now

The logo's own face, DK Kaikoura, has only capitals, so display type came out
in caps whatever case it was typed in. Josefin Sans has lowercase, so every
display run that holds words carries `text-transform: uppercase`: `.ne-display`,
`.eyebrow`, `.ne-tagline`, `.ne-card__eyebrow`, `.hero-badge` and
`.panel-cta .label`. Display tracking also went from `.01em` to `.02em`, since
caps need a little more air. If you change the display face again, check those
rules before assuming the case will look after itself.

### If you go back to DK Kaikoura

It is still in the design system at `project/fonts/DK_Kaikoura.otf`. Clear a
commercial web licence first: the design system's own note says many faces from
that foundry are free for personal use only, and a public repo serving the file
is redistribution, not just embedding. That is why the file is not kept here.

## Before you go live

| What | Where | Notes |
| --- | --- | --- |
| Share image | `og:image` in `<head>` | The square app icon stands in, so previews crop or letterbox it. Add a 1200×630 image, update the width and height, and switch `twitter:card` to `summary_large_image`. |
| Professions list | "Who it's for" | Placeholder tags. Swap for the trades actually represented in the room. |
| Cost | FAQ | Answered as "we will walk you through the terms." Replace with real dues. |

## Members section

A tinted section between the FAQ and the closing CTA, for people who have
already joined: a link to the Kudos app at
<https://kudos.networkeffectsac.com> and three steps for getting onto Discord.

No public Discord invite link appears anywhere on the site. Step three is to
ask an admin, which is what keeps a members-only server members-only. If you
ever want a public link, that is a decision about the server, not a gap in the
page.

The description of what Kudos is for was supplied by the group, not inferred.

## Theme toggle

A button in the header switches between light and dark. With no choice stored
the page follows the operating system, and the button always reports whichever
theme is actually showing.

- The choice is kept in `localStorage` under `ne-theme`, wrapped in try/catch
  so private windows and blocked storage degrade to system-follows.
- A small inline script in `<head>`, before the stylesheet, applies a stored
  theme before first paint. Without it the page flashes the wrong theme on
  every load.
- Dark values appear twice in the CSS: once behind
  `@media (prefers-color-scheme: dark)` scoped to
  `:root:not([data-theme="light"])`, and once behind `:root[data-theme="dark"]`.
  CSS cannot merge a media-query rule and a plain one into a single selector
  list, so the pair is kept in step by hand. Change one, change the other.
- Each icon shows the theme the button switches to: a moon in light, a sun in
  dark. The `aria-label` updates with it.
- `light-dark()` would have removed the duplication, but it would also have
  taken the whole palette down on any browser that does not support it. The
  duplication is deliberate.

## The hero background

Three large fields in `connect-blue`, `contribute-violet` and `grow-pink`
drift across the hero on 34, 42 and 38 second loops, overlapping as they go so
the intersections produce the overlap colors. They are plain `div`s with a
blurred organic `border-radius`, at 0.4 opacity. Only `transform` animates, so
the browser composites them without repainting.

The whole thing is disabled under `prefers-reduced-motion: reduce`, where the
fields stay where they are.

Contrast was measured rather than estimated. The hero text was hidden, the
background rendered at five points across the animation, and every pixel
behind each line of text sampled, in both themes at 1280px and 390px. The
worst case found was 3.73:1 behind the wordmark, which as large text needs
3:1, and 4.86:1 behind the body copy, which needs 4.5:1. If you raise the
opacity, re-measure: the arithmetic worst case of three fields stacking is
tighter than anything that happens on screen.

## Accessibility

- Every text and background pair was measured against WCAG AA in both themes.
  One pair failed on the first pass and was fixed with `--accent-on-tint`; see
  the departures table.
- Light and dark themes both ship, driven by `prefers-color-scheme`.
- Skip link, visible focus rings using `focus-ring` at 2px with a 2px offset,
  and labelled landmarks.
- Scroll reveals are disabled under `prefers-reduced-motion: reduce`.
- Layout is fluid from 320px up with no horizontal scrolling.
- The four pillar icons are decorative (`aria-hidden`), since each card's
  heading already carries the meaning, but they still clear 3:1 on their card
  background in both themes.
- The page's `h1` is the name set as text, so it is readable by search engines
  and assistive tech without relying on alt text. The header and footer logos
  are decorative, so their `alt` is empty and the surrounding link carries the
  label.

## DEIB marks

The belonging section ends with three marks: the intersex-inclusive Progress
Pride flag, an equality symbol, and a Black Lives Matter block, all drawn inline
as SVG and styled text. Each carries `role="img"` and an `aria-label`.

The equality mark and the Black Lives Matter block closely resemble marks used
by the Human Rights Campaign and the Black Lives Matter movement. Using an
organization's mark can read as a claim of affiliation. If the group has no
formal tie to either, consider recoloring the equality symbol to the brand
palette and replacing the Black Lives Matter block with a sentence of support.
