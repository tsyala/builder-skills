# Self-QA — check it yourself before saying "ready"

The user may not code, so they can't check the details. Run every check you can yourself, in the browser.
Never hand them a check you could run. Never report "done" with nothing to click.

## 0. Before the browser
- [ ] Lint, typecheck and build pass
- [ ] Tests pass, plus a new test for any bug that was fixed
- [ ] No secrets, leftover debug logs or TODOs in the diff

## 1. Widths (resize the viewport, don't just trust the CSS)
Check every changed screen at **360, 390, 768, 1024, 1280, 1440 and 1920**. Then drag-resize once from 360
to 1920 to catch breaks between breakpoints.
- [ ] No horizontal scroll, nothing clipped or overlapping
- [ ] Text is readable (body ≥ 16px on phone) and lines aren't too long on wide screens (~75 characters max)
- [ ] Tap targets ≥ 44px on phone, with enough space between them
- [ ] Navigation works at every width (the menu opens and closes, nothing is hidden for good)
- [ ] Tables and charts have a phone layout, not a squeezed desktop one
- [ ] Images are sharp and not stretched, and nothing jumps while loading
- [ ] Landscape phone (844×390) is still usable

## 2. Behaviour
- [ ] Click through every main flow, start to finish, the way a user would
- [ ] Forms: empty submit, wrong input, very long input, double click on submit
- [ ] Loading, empty and error states all appear and make sense
- [ ] Real content: long names, long text in every language the app uses, 0 items, 100 items, emoji, huge
      numbers
- [ ] Back or refresh in the middle of a flow doesn't lose data or break anything
- [ ] Console: no errors or warnings. Network: no failed requests

## 3. Consistency
- [ ] Every button, link, input and card looks the same as its siblings on every page (open pages side by
      side)
- [ ] Hover, focus, pressed and disabled states behave the same everywhere, at the same transition speed
- [ ] No hard-coded colours, inline styles or one-off values outside the design tokens
- [ ] Spacing follows one scale at every width: side gutters, section padding, card padding, gaps. Nothing
      touches the screen edge on a phone

## 4. People and quality
- [ ] Keyboard only: Tab reaches everything, focus is visible, Esc closes dialogs
- [ ] Text contrast passes WCAG AA
- [ ] Light and dark both checked, if the app has both
- [ ] On a slow network (throttle to 3G) it's still usable and shows loading states

Fix what you find, then run the checks again.

## 5. Deploy — depends on who uses it
| Project | After QA passes |
|---|---|
| **Personal**: only the user uses it | Deploy straight to production, re-check the live URL at 390 and 1440, then send the **live link** |
| **Public**: other people see it | Deploy a **preview** (its own URL, not live) and send the **preview link** for review. Go to production only after the user says yes, then re-check and send the live link |
| Not sure | Ask once which group it's in and write the answer in the project's notes. Until then, treat it as public |

Always ask first, even on personal projects, before anything that deletes or overwrites real data (a
destructive migration, a bulk edit) or costs money.

## 6. Report
- **The link** at the top (live or preview). If no link can be made (e.g. a change that only shows inside a
  chat bot), say why and give the closest thing the user can try.
- What changed, in plain words (2-4 bullets)
- Pass/fail per section, plus what was fixed during QA
- Screenshots of each changed screen at 390 and 1440
- What couldn't be checked (e.g. a real iPhone, a third-party login). Say it plainly
- Still a draft until the user reviews it and says it's final
