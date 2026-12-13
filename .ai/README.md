# AI Setup

This directory is the source of truth for repository-specific AI guidance.

Edit the files under `.ai/`, then run:

```bash
python3 .ai/render.py            # write generated outputs
python3 .ai/render.py --check    # exit 1 if generated outputs are stale
python3 .ai/render.py --dry-run  # list changes without writing
```

The renderer publishes guidance, rules, skills, and agents to the
tool-specific locations listed in `.ai/generated-outputs.txt`.

## Directory Layout

```text
.ai/
├── project-guidance.md     # always-on repository guidance (AGENTS.md body)
├── bundle.json             # selected packs, targets, and routing overrides
├── bundle-lock.json        # pinned bundle content
├── routing.json            # model tiers and per-skill/agent routing
├── generated-outputs.txt   # every path the renderer owns
├── render.py               # renderer
├── overlays/<skill>.md     # repository facts for a catalog skill (paths, contracts, provenance)
├── agents/                 # reusable subagents (reviewers, scout, check-runner)
├── patterns/               # reusable prompt patterns
├── rules/                  # focused rules, e.g. teaching-mode
└── skills/<name>/SKILL.md  # reusable skill instructions
```

## Editing Workflow

1. Update `.ai/project-guidance.md` for always-on repository guidance.
2. Add a repository-only skill, agent, or rule as a new file or folder under
   `.ai/skills/`, `.ai/agents/`, or `.ai/rules/`. Catalog-managed entries are
   listed in `bundle-lock.json`; `install` updates them from the catalog.
3. Put repository-specific facts for a catalog skill in `.ai/overlays/<skill>.md`;
   do not edit catalog-managed files under `skills/`, `agents/`, or `rules/`.
4. Change `.ai/bundle.json` to add or remove packs, targets, or routing
   overrides.
5. Run `python3 .ai/render.py`, then `python3 .ai/render.py --check`.

## Generated Outputs

The renderer targets AGENTS.md, Claude, Codex, Cursor, and Gemini. Only
`AGENTS.md` and `GEMINI.md` are committed; the `.agents/`, `.claude/`,
`.codex/`, `.cursor/`, and `.gemini/` folders are git-ignored and regenerated
locally.

The goal is simple: maintain one canonical source in `.ai/` and render it into
the formats those tools expect.

## Planning and review

Use `principal-engineer-planner` before public-contract, concurrency,
observability, dependency, or artifact changes. Ask the review agents for
findings first, with file and line evidence.

```text
Review this change to the recommendation service. Stay read-only. Lead with
findings. Check that /health, /ready, /movies, and /recommendations keep their
contracts and that ranking stays deterministic.
```
