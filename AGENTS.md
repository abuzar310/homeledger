<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

# Agent workflow

Added on 2026-12-21. Everything above stays in force; this part only adds to it.

The rules come from these places, and this part never loosens them:

- **The Next.js block at the top of this file**: this Next.js version differs from what models were trained on, so read the matching guide in `node_modules/next/dist/docs/` before writing code.
- `CLAUDE.md`: contains only `@AGENTS.md`, so Claude Code reads this file.
- `README.md`: stack, local setup, scripts and product notes.

Words such as orchestrator, checkpoint and definition of done are explained in [docs/agent-playbook.md](docs/agent-playbook.md). The playbook also says which practices need a tool or setting that this repo doesn't have yet.

## Build and test

Found in `package.json` and `README.md`. None of these was run when this file was written (2026-12-21), so each is **not verified** until someone runs it and notes the result.

| What | Command |
|---|---|
| Install | `npm ci` |
| Dev server | `npm run dev` |
| Unit tests (Vitest) | `npm test` |
| Typecheck | `npm run typecheck` |
| Lint | `npm run lint` |
| Production build | `npm run build` |
| Performance check | `npm run check:perf` |
| Apply the schema to a Supabase project | `npm run schema` |
| Demo data | `npm run seed` |

- `npm run schema` applies the schema to the project named by `SUPABASE_PROJECT_REF`, using `SUPABASE_ACCESS_TOKEN`. `npm run seed` writes with the service role key. Run both only against a test project.
- There is no CI workflow.

## Safeguards

- **Secrets.** Keys go in `.env.local` (names in `.env.example`). `GOOGLE_API_KEY` is server-only: never give it a `NEXT_PUBLIC_` prefix. This repo is public, so check every commit for keys.
- **Household data.** People's finances are private. Test with demo data in a test Supabase project.
- **Production** deploys on Vercel.
- **Ask the owner first** before you:
  - run `npm run schema` or `npm run seed` against the live Supabase project
  - push to `main` or merge into it
  - deploy, or change hosting settings, environment variables or domains
  - change CI, hooks or tool settings
  - force-push or delete a branch.

## Delegating

- **Delegate** independent work that touches different files and can be checked on its own, such as:
  - a new Vitest test for existing logic
  - two screens that don't share files
  - research while you build.
- **Brief each helper:** its branch, the files it may touch, the commands to run, and what to report.
- **Review:** have a second agent review the diff of anything that touches money calculations, auth or the schema.
- **Do it yourself** when the job is:
  - a small fix or a lookup
  - money calculations and the schema
  - the final check of a claim you are about to make.

## Checkpoints (before compaction, a handoff, or a long step)

1. Commit the working state on your own branch (never `main`). The message says what works and what doesn't. Push when the session allows it.
2. Write down:
   - what changed
   - the commands you ran and their results
   - decisions and the reasons for them
   - what's left and any open questions.

   Put the note in the commit message, or in `docs/agent-notes/<task>.md` if it needs more than a few lines.
3. Keep scratch output (screenshots, logs, build output) out of git. Say where it is if the next session needs it.

## Before saying "done"

- Run the checks that cover what you changed. Report each one as passed, failed (with the output) or not run (with the reason). A check you couldn't run is "not verified", never "passed".
- **Any code:** `npm test`, `npm run typecheck`, `npm run lint`, `npm run build`.
- **UI:** screenshots before and after at desktop and phone widths, on demo data.
- Read your own diff as a reviewer would. Make sure no secret, `.env` file, private data or scratch output is staged.
- Update any docs the change makes wrong: AGENTS.md, `README.md` and the playbook.
