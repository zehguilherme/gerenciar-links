# Session Handoff

## Current Objective

- Goal: Implement the Gerenciar Links application defined by `spec.md` and `tech-spec.md`.
- Active feature: None; `ui-000` is complete. Start `data-001` before backend work.

## Completed

- Product and technical specifications are present. Link codes are generated only by the backend, remain immutable for the link lifetime, and are permanently reserved after deletion. Owners may edit destinations at any time.
- Initial API and UI acceptance scope is recorded in `feature_list.json`.
- Link acceptance criteria require backend generated codes, immutable short URLs, destination-only editing, and permanent code reservation after deletion. No criteria remain for user-chosen or changeable codes.
- `spec.md` and `tech-spec.md` now match those criteria, including backend rejection of client-supplied codes, collision handling, transactional creation, and verification of immutable codes and permanent reservations.
- Minimal Next.js 16 App Router frontend is an independent npm project under `frontend/`, with its own lockfile and dependencies.
- Home page contains only the `Gerenciar Links` heading; `ui-000` records passing verification evidence.
- `init.sh` runs the frontend lint, typecheck, and production build checks.
- Removed the nested generated `.next` cache; `init.sh` now runs commands from `frontend/` and does not recreate it.

## Verification Evidence

| Check | Command | Result |
|---|---|---|
| Frontend checks | `./init.sh` via Git Bash | Passed: harness, ESLint, `tsc --noEmit`, Next.js production build |
| Specification consistency | JSON parsing for feature tracker and diagrams; `git diff --check` on specifications | Passed after the generated-code policy updates |
| Home page | Playwright at `http://localhost:3000/` | Passed: level-one heading `Gerenciar Links`; no console errors or warnings |

## Blockers / Risks

- Model the database before scaffolding the backend, per `tech-spec.md`.
- Database-model documentation still needs to define how generated code reservation relates transactionally to link creation and account or link deletion.
- Add tests when frontend interactions are introduced; the current shell has no interactions.
- Add backend module docs and verification entries when backend code is scaffolded.

## Next Session Startup

1. Read `AGENTS.md`, `progress.md`, and `feature_list.json`.
2. Read the relevant sections of `spec.md` and `tech-spec.md`.
3. Run `./init.sh` before editing.
4. If editing a module, read its adjacent module document first.
