# Migration

## Adopting from a repo with local copies (e.g. serichai-web-portal)

1. Install the plugin and run `/jy-sdd:init <profile>`; keep existing `.sdd.config.json` and constitution.
2. Remove local copies the plugin now provides: `.claude/agents/{business-analyst,solution-architect,quality-engineer,backend-engineer,frontend-engineer}.md`,
   `.claude/skills/speckit-{elaboration,execution}`, `.claude/hooks/*` and their `settings.json` hook entries.
3. Restore the four modified stock skills (`speckit-implement|plan|specify|tasks`) to stock by re-running
   `specify init --here --force --integration claude` (review the diff first: it also rewrites templates).
4. Move repo-specific hook rules (e.g. protected paths) into `.sdd.config.json`.
5. Run `/jy-sdd:doctor`.

## Between plugin versions

No breaking changes yet (0.x). Major bumps will list required `.sdd.config.json` changes here.

### 0.2.x → 0.3.0 (optional)

Existing configs keep working. To get framework knowledge for an area that predates it, re-run
`/jy-sdd:init backend/fastapi frontend/angular`: it adds
`"profile"` and `"knowledge"` to each area and installs `.specify/knowledge/<area id>.md`. To switch
the frontend to React, change the `frontend` area's gates/lint/`knowledge` or re-run init with
`frontend/react`. If your repo relied on the old `fastapi-angular` profile's design template, its per-area
snippet guidance now lives in each `knowledge.md`.
