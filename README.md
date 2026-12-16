# ojee-ui

## Version 5 — ojee UI, cyan zone (2026-12, `ojee-ui5.css`)

The current look, shared with pitvisor.ojee.net. A layer over v3: same class
names and token names, re-valued, so a page built on v3 takes it by adding one
`<link>` after everything else:

```html
<link rel="stylesheet" href="ojee-ui3.css">
<link rel="stylesheet" href="app.css">          <!-- the app's own sheet -->
<link rel="stylesheet" href="ojee-ui5.css" id="ojee-ui5">
<link rel="preload" href="fonts/Manrope-Variable.woff2" as="font" type="font/woff2" crossorigin>
```

| File | What it is |
|---|---|
| `ojee-ui5.css` | tokens (`--oj-*`, plus the v3 tokens re-valued), type, every v3 component re-voiced, the top-nav track and phone dock, grouped lists, loading and error cards, scrollbars, and sections that re-voice each console module |
| `ojee-ui3.css`, `ojee-ui3.js` | the base the layer sits on (v3 classes, the sliding indicator for `.seg`, `.vtabs`, `.tabbar`, `.side`, `.ojnav`) |
| `fonts/Manrope-Variable.woff2` | Manrope, self-hosted (OFL, `fonts/OFL-Manrope.txt`) |

### Tokens

| Token | Dark | Use |
|---|---|---|
| `--oj-page` | `#000000` | the page |
| `--oj-card` | `#161616` | every panel; 24px corners, no border |
| `--oj-tile` | `#1e1e1e` | tiles and groups inside a card |
| `--oj-raised` | `#262626` | hover, pressed, chips |
| `--oj-well` | `#0c0c0c` | inputs |
| `--oj-pri` / `--oj-on-pri` | white / black | primary and selected: the white pill |
| `--oj-zone` / `--oj-zone-ink` | `#22d3ee` / `#67e8f9` | state only: live, current, next, focus, progress |
| `--oj-lime` | `#d4ff3f` | the data line in charts |
| `--oj-rose` | `#ff5ca8` | errors |

Light values are paired under `:root` and `[data-theme="light"]`.

### Rules

- One face, Manrope; sentence case; tabular numbers; heavy figures with grey
  units. Geist Mono only in terminals, logs, code and file paths.
- Everything pressable is a pill or a circle and scales to .97 on press. A
  strip of options is one dark track with the white pill sliding inside it.
- No borders, glows, coloured shadows or colour washes. Depth comes from the
  surface steps; popovers get one dark shadow.
- Text wraps. Figures, labels, notes and captions never get cut or ellipsised
  by the layout; a wide table scrolls inside its card.
- Nothing animates on a re-render: no entrance motion or pings on content that
  polls. Re-render chrome in place (morph) so a press under way still lands.
- Scrollbars are a thin capsule with no arrows, clear of rounded corners. Do
  not set `scrollbar-color`/`scrollbar-width` where `::-webkit-scrollbar` is
  supported: Chrome then ignores the custom bar and draws one with arrows.
- Focus is a 2px cyan outline; only controls get pill-shaped focus.
- Load `ojee-ui5.css` last and never move its `<link>`: a host that adds sheets
  later inserts them before it. A moved `<link>` is fetched again and the old
  look flashes for that moment.
- Designed states: loading (pulsing zone dot, elapsed pill), error (rose dot,
  white "Try again" pill), offline (grey dot), skeleton shimmer.

Copies: the console (`ojee-console/public/`) and each module's `public/`
vendor these files; this repo is the source of truth.

---

## Version 3 — the 2026-11 console redesign (`ojee-ui3.css`)

The console's current look: Geist + Geist Mono, neutral greys, one electric-cyan
accent, colour otherwise only for status; dark is the hero, light is first-class.
Approved reference: `ojee-console/concepts/redesign-2026-11/index.html`.

| File | What it is |
|---|---|
| `ojee-ui3.css` | tokens (light + dark), type, every component: buttons, segmented control with sliding indicator, tags, status dot, panels, rows, metric value/label, sparkline, bars, tables, settings rows, switch, inputs, inbox, toast, sidebar / top bar / bottom tab bar, command palette, modal, empty states, skeletons |
| `ojee-ui3.js` | string helpers (`ic`, `mv`, `metric`, `tag`, `st`, `bar`, `spark`, `ago`) and `placeSegs` / `bindSeg` for the segmented control |
| `icons3.svg` | the icon sprite (Lucide-style line icons, 24 grid, 1.75 stroke). Old Material ids (`i-warn`, `i-cog`, `i-close` …) are kept as aliases |
| `fonts/` | Geist and Geist Mono variable woff2, self-hosted (OFL) |

Rules for modules: vendor the files, use the classes, put module-only CSS in the
module's own file scoped under its root, and never patch ojee-ui3 to fix a module.
Layout queries are container queries on `app` (`<body>` is the container). Breakpoints 700 / 1000 / 1200.
v1/v2 token names and the common v1/v2 classes are aliased at the end of the file,
so an un-migrated module still renders in the new look.

---


A terminal-instrument-cluster design system. Cyan on near-black, all monospace, zero border
radius, one accent.

**Two versions ship side by side.** v1 (`ojee-ui.css`, cyan) is unchanged. v2
(`ojee-ui2.css`) is the monochrome instrument panel the console now uses — see
[Version 2](#version-2--monochrome).

One CSS file. No build step, no dependencies, no framework. Every value routed through a token,
so rebranding is a second stylesheet rather than a fork.

```html
<link rel="stylesheet" href="ojee-ui.css">
```

That is the whole install. Open `index.html` for the live showcase — it is also the
documentation and the test fixture.

Two optional companions ship alongside it:

| File | What it is |
|---|---|
| `chrome.js` | the *interactive* half of the system — toast, focus-trapped modal, a scoped fetch/SSE pair, and `ModuleHost`. Import it when you need behaviour; skip it if you only want the visual language. |
| `standalone.html` | a complete, module-agnostic app shell. Reads a `module.json`, builds nav from its views, and mounts its UI through `ModuleHost`. Drop it in unchanged and a module has a front end. |

---

## Version 2 — monochrome

`ojee-ui2.css` is a second, complete stylesheet, not a theme on top of v1. Same class names,
same token names, so a page moves to it by swapping one `<link>`:

```html
<link rel="stylesheet" href="ojee-ui2.css">   <!-- or: import 'ojee-ui/v2' -->
```

What changes: a black field; white and grey ink; white as the only accent; no glow, bloom, blur
or gradients; one face (Geist Mono); colour only where it means state — ok, warn, err — and
charts in greys told apart by label, not hue. The v1 themes (`ember`, `paper`, `calibre`) are
overlays for v1 and are not promised to suit v2.

Pick per page: anything not yet migrated keeps v1 and keeps working. The showcase renders on
either — open `index.html?v=2`. `npm run check:contrast` audits both versions.

The console's copy (`ojee-console/public/ojee-ui2.css`) and each module's `public/ojee-ui2.css`
are copies of this file; this repo is the source of truth.

## Themes

A theme redefines **tokens only**, never rules, and loads after the system:

```html
<link rel="stylesheet" href="ojee-ui.css">
<link rel="stylesheet" href="themes/ember.css">
```

| Theme | Ground | Accent | Notes |
|---|---|---|---|
| *(built in)* | `#08080e` cool black | `#00ffff` cyan | The default. No overlay needed. |
| `themes/ember.css` | `#0d0a06` warm black | `#ffb02e` amber | CRT-phosphor counterpart. |
| `themes/paper.css` | `#f6f5f1` light | `#006d77` teal | Light mode. Proves nothing is hardcoded dark. |

To make your own, copy `themes/_template.css`. It documents every token, what it is for, and
which ones carry a contrast obligation. The rule is simple: **if you need a selector other than
`:root`, the system is missing a token.** That happened once during development — a light theme
needed to flip the heatmap label colour — and the fix was adding `--cell-ink` /
`--cell-hot-ink`, not letting the theme override a rule. Rule overrides break on the next
version; tokens do not.

---

## chrome.js

CSS cannot express a focus trap, a reconnecting event stream, or the lifecycle of a mounted
view. Those live here, in ~400 dependency-free lines:

```js
import { toast, modal, makeApi, makeSse, ModuleHost, onRoute } from './chrome.js';

toast('err', 'Command failed', 'device did not respond within 8s');
const go = await modal({ title: 'Confirm', actions: [
  { label: 'Cancel', value: false, variant: 'ghost' },
  { label: 'Apply',  value: true },
]});
```

`makeApi(base)` and `makeSse(base)` scope every request to a prefix, so the same view code runs
at `/home/api/state` when embedded in a host app and at `/api/state` when served from its own
root. That indirection is small, and it is the entire reason a module is portable.

`ModuleHost` owns mount → view-switch → unmount, including the skeleton while a UI imports and
the error panel with a retry when it fails. It exists because the alternative — every host
reimplementing it — is how a "works standalone" claim quietly stops being true.

---

## Accessibility

Not a later pass. The system carries it so consumers inherit it:

- **Text contrast.** Every ink token clears 4.5:1 on every surface it appears on. The default
  measures ink 15.99:1, ink-2 8.11:1, dim 5.38:1.
- **Control boundaries.** `--line-strong` (3.34:1 on `--bg`, 3.22:1 on `--bg-2`, 3.24:1 on
  `--panel`) is used for anything whose *edge* is the affordance — inputs, selects, toggles,
  checkboxes, segmented controls, steppers, icon buttons. The faint `--line` / `--line-2` stay
  for decorative hairlines. Merging the two is the mistake that makes a drafting aesthetic
  either illegible or a spreadsheet.
- **Touch targets.** 44px minimum, via `--hit`. Small controls keep their *drawn* size and grow
  an invisible `::after` hit area, so density survives.
- **Focus.** One `:focus-visible` ring across the whole system. The aesthetic leans on hover,
  which the phones this is used from do not have.
- **Motion.** Every transition routes through `--dur` / `--dur-2`, so one
  `prefers-reduced-motion` block takes the entire page to zero. Verified, not assumed.
- **Safe areas.** The HUD, nav, status bar, tab bar and toast stack all inset with
  `env(safe-area-inset-*)`.
- **Colour is never the only encoding.** Status carries a word or an icon; heatmap cells carry
  their index; charts carry legends.

---

## Tests

```bash
npm test                 # both suites
npm run check:contrast   # tokens, numerically
npm run check:dom        # rendered page, via agent-browser
```

**`tests/check-contrast.mjs`** parses the token blocks out of `ojee-ui.css` plus a theme,
composites translucent values the way a browser would, and asserts the contract — 20 checks per
theme. No dependencies.

**`tests/check-dom.sh`** serves the showcase and drives a real browser with
[`agent-browser`](https://agent-browser.dev): touch-target reachability by `elementFromPoint`
probe, keyboard focus rings, reduced-motion collapse, horizontal overflow at 375/768/1024, the
mobile nav swap, tab-bar clearance, and a full axe-core WCAG 2.1 A/AA audit. 10 checks per theme.

### Why axe reports 345 "incomplete" and that is fine

axe cannot compute contrast when it cannot resolve a background colour, and this system paints
the root with a **gradient** and every surface above it with **translucency**. So it reports
`color-contrast` as *incomplete* — "could not be determined due to a background gradient" — not
as a violation. Violations are 0.

That gap is exactly why `check-contrast.mjs` exists: it composites the tokens numerically
instead of sampling pixels. The DOM suite therefore fails on violations only, and prints the
incomplete count so the number never gets quietly ignored.

---

## What's in it

| Group | Classes |
|---|---|
| Shell | `.app` `.wrap` `.hudbar` `.nav` `.tabbar` `.statusbar` `.skip` `.section-head` `.stack-lg` |
| Surfaces | `.panel` `.corners` `.panel--glowtop` `.sheet` `.titleblock` `.blueprint` `.gate` `.window` `.browser` `.code` `.row` `.listrow` `.logline` |
| Controls | `.btn` `.btn--icon` `.iconbtn` `.stepbtn` `.input` `.select` `.textarea` `.toggle` `.check` `.range` `.segctl` `.togrow` `.dial` |
| Data | `.stat` `.tiles` `.chartcard` `.vtag` `.gauge` `.bar` `.meter` `.chart` `.linechart` `.coregrid` `.table` `.legend` |
| Feedback | `.alert` `.toast` `.modal` `.empty` `.skeleton` `.badge` `.dot` |
| Type | `.display` `.h1` `.h2` `.label` `.meta` `.value` `.kbd` `.num` |

Three pairs that look interchangeable and are not:

- **`.row` and `.listrow`.** `.row` is a standalone bordered row — each entry is its own
  surface. `.listrow` is a hairline row *inside* one `.panel` — a list of entries sharing a
  surface. A service list, an activity log and a set of links are all the second. Giving each
  entry its own border is the tell that a module has reinvented the list rather than used it.

- **`.is-warn` / `.is-err` on a tile, and `.vtag--warn` / `.vtag--err` beside a value.** The
  first says the reading itself crossed a threshold. The second belongs to a *second* reading
  riding alongside the first and carries its own threshold — a CPU at 15% on a 92°C die must
  not render the 15 in warning yellow. Folding them together is the bug that produces exactly
  that.


- **`.panel--glowtop` and `.corners`** both style `::before` on the same element. Applying both
  merges the corner bracket into the glow gradient and hover paints a solid accent block. A
  guard rule neutralises it, but they are alternatives — pick one.
- **`.toggle` inside `.togrow`.** The row is the control; the switch is decoration driven by
  `data-on`. Render it *without* an `<input>` — a real input nested in a button is a nested
  interactive control, which axe flags as serious and screen readers announce twice. Use the
  standalone `.toggle` wherever the switch is the control in its own right.

---

## Fonts

Three faces, all with real fallback stacks so a failed webfont degrades to a monospace rather
than to Times:

| Token | Face | Used for |
|---|---|---|
| `--mono` | Geist Mono | everything |
| `--pixel` | Major Mono Display | the wordmark only |
| `--hud` | Departure Mono | small-caps instrument type |

Only `--mono` really matters. Change that and the system changes character.

---

## Licence

MIT.
