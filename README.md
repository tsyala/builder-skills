# Builder skills for Claude Code

Two skills that help someone who doesn't code build apps and websites with Claude Code, end to end.

| Skill | What it does |
|---|---|
| `grill` | Before anything gets built, it questions you critically about what you want, why, and what your references are. Then it writes a one-page brief for you to approve. |
| `builder` | A senior full-stack engineer working in five gates: grill → design system → clean code → responsive → self-QA in the browser. It always ends with a link you can open. |

`builder` runs `grill` on its own for new apps, features and redesigns. For anything else, use `grill` only
when you ask for it ("grill me", `/grill`).

## Install
```bash
git clone https://github.com/tsyala/builder-skills.git
cp -R builder-skills/skills/* ~/.claude/skills/
```
Then, in any project, ask for what you want to build or type `/builder`.

## What's inside
```
skills/
  grill/SKILL.md                     question bank + brief template
  builder/SKILL.md                   tracks, the five gates, stop rules, report format
  builder/references/
    design-system.md                 DESIGN.md template, consistency rules, spacing table
    design-direction.md              does a UI change still fit the original direction?
    engineering.md                   PROJECT.md memory, structure, git, data safety, testing
    qa.md                            widths 360-1920, behaviour, consistency, deploy rule, report
```

## License
MIT
