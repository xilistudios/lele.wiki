# Skills

Skills are reusable instruction bundles that Lele can load from multiple locations.

## Where Skills Live

Skills are discovered from multiple configured paths:

- **Workspace skills**: `~/.lele/workspace/skills/`
- **Global skills**: `~/.lele/skills/`
- **Custom repos**: Configured paths and git repositories

## Multi-Repo Scanning

Skills can be organized across multiple paths and repositories:

```json
{
  "workspace": {
    "skills": {
      "paths": [
        "~/.lele/skills",
        "/opt/shared-skills"
      ],
      "repos": [
        "github.com/org/lele-skills"
      ]
    }
  }
}
```

This lets teams share skill collections while keeping workspace-specific skills local.

## Managing Skills

### CLI

```bash
lele skills list
lele skills search
lele skills show <name>
lele skills install <repo>
lele skills remove <name>
lele skills install-builtin
lele skills list-builtin
```

### TUI

The `/skills` command opens a filterable modal to browse, search, and install skills directly from the terminal.

### WebUI

A dedicated Skills page provides install/uninstall workflows with a visual interface.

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
- Use trigger phrases in the description so the LLM knows when to load the skill

## How Skills Are Used

Skills are referenced in the agent's system prompt. The harness module reads skill descriptions and makes them available to the LLM, which can load the full skill content on demand.

## Related Pages

- [[Subagents]]
- [[Session-and-Workspace]]
- [[Goal-System]]
