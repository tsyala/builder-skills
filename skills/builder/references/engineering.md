# Engineering standards — senior-engineer defaults

## Project memory (context that survives sessions)
Every project has `PROJECT.md` at its root. Read it first, update it last, and keep it under ~80 lines.
```
# <Project> — what it is in one line
Goal / who uses it / success looks like:        (from docs/BRIEF.md)
Personal or public:                              (decides the deploy rule in qa.md)
Live URL · repo · deploy command:
Stack: framework + version, database, hosting, auth
Where things are: (folders that matter, 5-8 lines)
Decisions: date — decision — why   (newest first; old ones move to docs/DECISIONS.md)
Done / Next: (last session's state, so a reset never means starting over)
Known issues:
```
`docs/BRIEF.md` = what the user approved. `DESIGN.md` = the design system. Nothing else is needed to start.

## Structure
- One job per file and per function. A component over ~200 lines or a function over ~50 → split it.
- Names say what a thing does (`fetchTodayTasks`, not `getData2`). The same word for the same thing
  everywhere.
- Group by feature (`app/tasks/`, `lib/tasks/`), with shared UI in `components/ui/`.
- No dead code, no commented-out blocks, no copy-paste twins. Make one function and reuse it.
- Comments only where the *why* isn't obvious. No comments that just repeat the code.
- Use strict types. Validate anything coming from outside (forms, APIs, the database) at the edge.

## Version control
- A branch per change (`fix/…`, `feat/…`). `main` is always deployable.
- Small commits whose message says what changed and why.
- Before a risky change, note the last good commit in `PROJECT.md` so rolling back is one command.
- Never force-push `main`. Never commit `.env*` files, keys or exported user data.

## Data and safety
- Secrets live in environment variables (local env file, hosting settings in production). Never in code or
  chat.
- Database: access rules on every table (e.g. row-level security), admin keys only on the server.
- Schema changes are migration files, reviewed and reversible. Back up or export before anything
  destructive.
- Never delete or overwrite real data without the user's explicit yes.
- Every page that shows personal data requires a login. HTTPS only.

## Quality
- **Tests where the logic lives:** scoring, dates, money, parsing, anything with rules. A bug fix comes
  with a test that would have caught it.
- Lint, typecheck and build must pass before QA starts.
- Performance: images sized and lazy-loaded, no giant client bundles, Core Web Vitals in the green. Check
  on a throttled connection.
- Accessibility: contrast, visible focus, labels on every input, everything reachable by keyboard.
- Log errors server-side with enough detail to fix them. The user sees a plain message and a way out.

## Dependencies and tools
- Prefer what the project already uses. A new library needs a reason in `PROJECT.md` § Decisions.
- Pin versions. Read the docs for the installed version before using an API.
- Free tiers by default. For a paid tool or plan, give the cost and the reason, and let the user decide.

## Knowledge checklist
Cover all of these, and say in the brief which ones a project touches:
frontend (HTML/CSS/JS, a framework, styling, state, routing, forms) · backend (API routes, auth, file
handling, error handling, env vars) · database (schema design, CRUD, indexes) · git · deploy (hosting, env
setup, CI) · responsive design · security basics · performance · testing.
