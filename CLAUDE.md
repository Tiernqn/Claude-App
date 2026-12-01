# Claude-App

## Skills and plugins

Before starting a task, match it against the installed skills and plugins and load the best fit: the one whose description names this kind of task. When two fit, take the more specific one. When none fits, carry on without one.

When a reply uses a skill or plugin, open it with one line naming it, e.g. `Using: anti-slop-ui`.

- Any UI work (building, restyling, polishing or auditing a screen or component) → `anti-slop-ui`.

Repo skills live in `.agents/skills/`, symlinked into `.claude/skills/`. Add new ones with `npx skills add <owner>/<repo> --skill <name>` so `skills-lock.json` records the pinned version.
