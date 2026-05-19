# Skills

Skills are reusable instruction bundles that Lele can load from builtin locations, the global Lele directory, or the active workspace.

## Where Skills Live

- Workspace skills: `~/.lele/workspace/skills/`
- Global skills: `~/.lele/skills/`
- Builtin bundled skills

## Managing Skills

```bash
lele skills list
lele skills search
lele skills show <name>
lele skills install <repo>
lele skills remove <name>
lele skills install-builtin
lele skills list-builtin
```

## Authoring a Skill

Keep each skill focused on one reusable capability.

Typical structure:

```
skills/<skill-name>/
└── SKILL.md
```

### Good Skill Content

A good skill page includes:
- Purpose
- When to use it
- Expected inputs
- Workflow steps
- Examples
- Caveats

### Recommendations

- Keep the scope narrow
- Avoid duplicating global project rules
- Describe the workflow in executable steps
- Prefer stable filenames and skill names

## Related Pages

- [[Subagents]]
- [[Session-and-Workspace]]
