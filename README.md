# agents-skills

The Skills I use Day to Day on my AI Agents for all kinds of tasks and automations.

Each skill lives in its own folder with a `SKILL.md` an agent can load directly. Skills are written to be agent-agnostic where possible, so the same folder works across Codex, Antigravity, and other coding agents that read `SKILL.md` files.

## Skills

| Skill | What it does |
| --- | --- |
| [ui-deslop](ui-deslop/SKILL.md) | Review, critique, and fix AI-generated-looking UI using the unslop rules collected from @gkurttech's video series. |

## Adding a skill

1. Create a folder named after the skill, e.g. `my-skill/`.
2. Put a `SKILL.md` in it with `name` and `description` frontmatter. The description should say when an agent should reach for the skill, not just what it is.
3. Keep supporting material (sources, examples, checklists) in `references/` beside it, and link to it from `SKILL.md`.
4. Add a row to the table above.
