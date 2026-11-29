# Design direction check — does this request still fit the plan?

A design starts with a direction: a feel, a set of references, a family of shapes and colours. Requests
made later can quietly pull it somewhere else. For example, the design starts sharp and boxy, then the user
asks for rounded corners on one card. Don't just do it. First think through whether it makes sense and
whether it will look good.

## When
- Every UI change request on an existing app or site.
- Any time the user asks "does this still fit?" or "is this consistent?".
- Skip for bug fixes and copy edits.

## Steps
1. **Read the plan.** Open the project's design file (`DESIGN.md` or equivalent): the feel words,
   references, tokens, component families and the Direction log (below). If there's no design file, write
   down the current direction from what's built before going on.
2. **Classify the request:**
   - **Refinement**: fits the feel and uses the existing families and tokens → just do it.
   - **Tension**: partly pulls away (e.g. one rounded element in a sharp system) → flag it.
   - **Change of direction**: changes the feel itself (boxy → round, calm → loud, minimal → busy) → flag it.
3. **For tension or a change of direction, push back before coding.** Keep it short and plain:
   - What the current direction is and where it came from ("sharp corners came from reference X: firm,
     tidy").
   - What the request does to it ("rounded pulls it toward soft and playful").
   - The knock-on effect. In a patterned system one change spreads to every button, card, input and image
     corner. Show a quick before/after of 2-3 components if that helps.
   - Your honest read: better, worse, or just different? Why?
   - Three options:
     - **Keep** the direction.
     - **Adjust within the family** (e.g. soften the radius 4 → 8px everywhere).
     - **Change direction**: update the feel and tokens, apply them everywhere, re-check every screen.
4. **The user decides, and their latest word wins.** Build it consistently, everywhere, never
   half-and-half.
5. **Log it** in the design file so the next session doesn't reopen it:
   `2026-01-15 — asked: round corners — decided: radius 4 → 12 everywhere — why: "<their words>"`
6. **Turn repeated corrections into rules.** At the end of a session with several corrections, propose
   written rules for the design file (e.g. "no shadows on cards", "accent colour only on primary actions").
   The user approves them before they're added.

## Add to every design file
```
## Direction log
date — what was asked — what was decided — why (their words)
```
