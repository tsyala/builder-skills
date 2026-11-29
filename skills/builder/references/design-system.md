# Design system — before any screen is built

Never design UI from words alone. Use the references collected in the grill, keep the scale restrained,
and use a brand font as an accent rather than everywhere.

## 1. Use the references
- At least 3 (screenshots, links, apps the user likes), plus one "don't want this" if possible.
- For each, write one line: what to take (layout, density, colour, type, mood) and what to leave.
- Existing brand → its design file and brand assets come first. References only fill the gaps.

## 2. Write `DESIGN.md` at the project root
```
# <Project> design system
Feel: 3 words + one sentence (from the references)
References: link/file — what we take
Colour tokens: bg, surface, text, text-muted, border, primary, primary-text, success, warning, danger
               (+ dark mode values if the app has dark mode). Every text/bg pair passes WCAG AA.
Type: font families (body, display/accent), scale (e.g. 12/14/16/20/24/32/48), weights, line heights
Spacing: 4px base scale (4, 8, 12, 16, 24, 32, 48, 64)
Radius · shadows · borders
Breakpoints: 360 base, 640, 768, 1024, 1280, 1536, and what changes at each
Components: button, input, select, card, list row, modal/sheet, nav, toast, empty state, skeleton,
            each with default / hover / focus / active / disabled / loading / error states
Copy voice: 2-3 lines
Direction log: date — asked — decided — why (their words)   (see design-direction.md)
```

## 3. Put it in code once
- Tokens as CSS variables (and the theme reads them). Components only use tokens.
- A dev-only `/design` preview page showing the colours, type scale and every component state.
- Screenshot that page at phone and desktop width and show the user before building real screens.

## 4. One pattern everywhere
No element may look or behave differently from its siblings.
- **A small, patterned family per component.** Variety is fine, randomness isn't. For example, buttons =
  primary, secondary, ghost and danger × sm/md/lg, all sharing shape, radius, font, padding logic and
  hover, so they read as one family. Every variant is listed in `DESIGN.md` and built as a variant of one
  shared component, never styled inline on a page. The same goes for cards, inputs, links and badges. If a
  new look doesn't fit the family, ask whether it's needed, then add it to the family.
- **Interaction tokens, set once:** hover (e.g. darken 8% / lift 2px), pressed, focus ring (colour, width,
  offset), disabled (opacity), transition (one duration + easing, e.g. 150ms ease-out), cursor. Every
  clickable thing uses them.
- **No magic numbers.** Colours, spacing, radius, font sizes, shadows and durations come from tokens only. A
  raw hex, `px` or `ms` value in a component is a bug.
- **The same layout rules everywhere:** page padding, max content width, section spacing, heading sizes.
- **Before adding anything new, look for the existing one** and reuse it. If two components do the same
  job, merge them.
- **Grep check before QA:** search the diff for raw hex colours, inline `style=`, one-off hover classes and
  arbitrary values (`[13px]`). Fix each one or justify it in `DESIGN.md`.

## 5. Spacing standard
These are defaults from common practice. `DESIGN.md` can change the numbers, but every project writes its
own table down and sticks to it.
- **Scale:** multiples of 4/8 only: 4, 8, 12, 16, 24, 32, 48, 64, 80, 96, 128.

| | Phone (<640) | Tablet (640-1023) | Desktop (≥1024) |
|---|---|---|---|
| Page side padding | 16-20px | 24-32px | 32-48px, content centred |
| Max content width | full | full | ~1200-1280px (text blocks ~65-75 characters) |
| Section padding (top/bottom) | 48-64px | 64-80px | 80-120px |
| Card / panel inner padding | 16px | 20-24px | 24-32px |
| Gap between cards | 12-16px | 16-24px | 24-32px |
| Heading → its text | 8-12px | 12px | 12-16px |
| Between unrelated groups | 32px | 40px | 48-64px |

- **Proximity:** things that belong together sit closer than things that don't (inside a card < between
  cards < between sections).
- **Phones:** respect safe areas (`env(safe-area-inset-*)`), keep fixed bottom bars from covering content,
  and use tap targets ≥ 44px with ≥ 8px between them.
- **Apps (dense tools rather than websites):** same scale but denser, e.g. 16px screen padding and 12-16px
  vertical padding on list rows.

## 6. Avoid generic AI-looking UI
Before showing any screen, check it against the usual tells: purple-blue gradients by default, everything
centred, identical card grids, emoji as icons, vague copy ("Unlock your potential"), too many font sizes,
shadows on everything. If `DESIGN.md` asks for one of these on purpose, keep it. Otherwise fix it.
