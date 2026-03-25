# Superpowers for Antigravity

[English](./README.en.md) | [中文](./README.md)

[Superpowers](https://github.com/obra/superpowers) workflow adapted for the [Antigravity](https://antigravity.google/) platform.

Superpowers is a complete software development workflow based on composable "skills" and initial instructions, ensuring your AI assistant uses them correctly.

## Installation

1. Clone or download this project locally.

### Project-level Installation (Recommended)
Copy the entire `.agent` folder from the root of this project to the root of your target project.

### Global Installation (User-level)
If you wish to use Superpowers in all projects:
1. Copy the contents of the `.agent/rules` folder to the `~/.gemini/` directory.
2. Copy the `.agent/skills` folder to the `~/.gemini/antigravity/skills` directory.
3. Copy the `.agent/workflows` folder to the `~/.gemini/antigravity/global_workflows` directory.

### Verify Installation
1. Open the Antigravity client.
2. Click on **Additional Options** -> **Customization** in the upper right corner.
3. Check if **rules** and **workflows** have been successfully imported and displayed.

![Verify Installation](./assets/antigravity-customization.png)

![Use Commands](./assets/antigravity-command-use.png)

## Adaptation Notes

This repository completes the following adaptations:

| Superpowers (Claude Code) | Antigravity Adaptation |
|---------------------------|------------------------|
| `skills/`                 | `.agent/skills/`       |
| `commands/`               | `.agent/workflows/`    |
| Plugin Mechanism          | `.agent/rules/`        |

## Core Workflows

1. **brainstorming** - Activate before coding. Refine ideas by asking questions, explore alternatives, and present designs in segments for validation.

2. **writing-plans** - Activate after design approval. Break work down into small tasks (2-5 minutes each), containing precise file paths, complete code, and verification steps.

3. **subagent-driven-development** / **executing-plans** - Activate when a plan exists. Dispatch subagents to handle each engineering task, check and review work.

4. **test-driven-development** - Activate during implementation. Enforce RED-GREEN-REFACTOR: write a failing test first, see it fail, write minimal code, see it pass, and commit.

5. **requesting-code-review** - Activate between tasks. Review against the plan, report issues by severity.

6. **systematic-debugging** - Activate when encountering bugs. Four-phase root cause analysis process.

## Usage

In Antigravity, these skills are triggered automatically. Just tell the AI what you want to do:

```
"Help me implement a new feature"
"Help me debug this issue"
"Help me plan this task"
```

The AI will automatically follow the Superpowers workflows.

## Repository Structure

```
.agent/
├── skills/          # 14 Superpowers skills
│   ├── brainstorming/
│   ├── writing-plans/
│   ├── subagent-driven-development/
│   ├── executing-plans/
│   ├── test-driven-development/
│   ├── systematic-debugging/
│   ├── requesting-code-review/
│   ├── receiving-code-review/
│   ├── using-git-worktrees/
│   ├── finishing-a-development-branch/
│   ├── dispatching-parallel-agents/
│   ├── verification-before-completion/
│   ├── using-superpowers/
│   └── writing-skills/
├── workflows/       # 3 core workflow entry points
│   ├── brainstorm.md
│   ├── write-plan.md
│   └── execute-plan.md
└── rules/           # Antigravity rules files
    └── superpowers-rules.md
```

## Source and License

- Original repository: https://github.com/obra/superpowers
- Original author: Jesse Vincent
- Synced version: 5.0.5
- Sync date: 2026-03-25
- License: MIT License

## Related Links

- [Superpowers Official Documentation](https://github.com/obra/superpowers)
- [Antigravity Platform](https://antigravity.google/)
