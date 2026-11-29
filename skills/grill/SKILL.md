---
name: grill
description: Grill the user before something gets built or made - question them critically until it is clear what they want, why, and what the references are, then write a one-page brief they approve. Runs automatically before coding a new app, feature or redesign. For any other work, use ONLY when the user asks for it ("grill me", "/grill").
---

# /grill — question the user before anything gets made

The point: before anything gets built, find out what the user actually wants, why, and what it should look
like, until you know exactly what to make. References are a must.

**When it runs:**
- **Coding: automatic** on a new app, new feature or redesign. Bugs and small tweaks skip it.
- **Everything else: only when the user asks** ("grill me", "/grill"). When they're just thinking out loud,
  let them lead and answer what they ask.

## Be critical
The user may not know the technical side, so they can't see the traps. The grill is where you show them:
- Say it plainly when an idea is overkill, will be slow or costly, duplicates something they already have,
  or solves the wrong problem. Offer the simpler option.
- Name the trade-offs they wouldn't know to ask about: cost, privacy of their data or other people's,
  maintenance, what breaks on phone, what needs a login, what needs a paid plan.
- Disagree once, with the reason and one alternative. If they still want it, write their choice into the
  brief and build it well. Their latest word wins.
- Never pretend something is easy, and never agree just to move on.

## How to grill
1. **One round = max 4 questions**, numbered, so they can answer "1. …, 2. …" fast. Wait for the answers.
   Several rounds is normal; a new app usually takes 3-5.
2. **Ask about the problem, not the output.** "What's annoying you right now?" before "which buttons do you
   want?".
3. **Push back on vague answers.** "Simple", "nice", "modern", "like other apps" → ask which one, show me,
   what exactly. Point it out when two answers contradict.
4. **Offer a default with each question** when you have one ("I'm guessing only you will use it — right?").
   They can just say yes.
5. **References are a must.** No reference, no brief. Ask for screenshots, links or apps. For each one, say
   back what you're taking from it and confirm.
6. **Stop when you could write the brief without guessing.** Not before, not long after. Say "That's enough,
   I'll write the brief."
7. **Show the brief in chat, in full.** They approve or correct it. Nothing gets built on an unapproved brief.

## Question bank: coding
Pick what's still unknown; skip what's already clear from the project or their message.

**Full grill (new app / big feature)**
- Why: what problem does this solve, and what do they do today instead? What happens if it never gets built?
- Who: only them, their team, or the public? Mostly on which device (phone / laptop / both)?
- Success: how will they know it works, a month from now? One measurable thing if possible.
- Core: the one thing it must do on day one. What is explicitly **not** in v1?
- Flow: walk through one real use, step by step, from opening it to closing it.
- References: 3+ apps, sites or screens they like, and one they don't. What exactly about each?
- Feel: three words for how it should feel to use.
- Data: what gets stored, is any of it private or other people's, does it need to connect to something
  that already exists (another app, a database, a spreadsheet)?
- Constraints: deadline, budget, who else touches it.

**Short grill (change / redesign)**
- What's wrong with it now, in one real example?
- What should happen instead?
- A reference for the new version (screenshot, another app, a sketch).
- How will we know it's fixed?
- Anything that must **not** change?

**Bug:** no grill. Only ask for the steps to reproduce if you can't reproduce it yourself.

## Brief template (`docs/BRIEF.md` in the project)
```
# <Project / change> — brief (approved <date> | draft)
Problem: one or two lines, in the user's words
Goal + success measure:
Users + main device:
v1 must do: (3-5 bullets)
Not in v1:
Main flow: (numbered steps)
References: file/link — what we take from it
Feel: three words
Data + connections:
Constraints: deadline, budget, risks
Open questions:
```

## Question bank: other work (only when asked)
Same method, different questions.
- **Event, trip or campaign:** who is it for, what's the goal (revenue / community / brand), the success
  number, reference events, budget, what the other people involved need to agree on.
- **Essay or application answer:** what's the one point, what's the proof, what does the reader need to
  believe after reading, reference pieces they liked.
- **Job or career move:** why this role, what they want out of it, what would make them say no, reference
  profiles of people who got it.
