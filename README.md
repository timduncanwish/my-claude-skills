# My Claude Skills

Personal collection of Claude Code skills for development workflow automation.

## Skills Overview

| Skill | Purpose | When to Use |
|-------|---------|-------------|
| **code-cleanup** | Clean and optimize code | Code is messy, has duplication, or needs refactoring |
| **commit-message** | Generate conventional commits | Before Git commits, team collaboration |
| **debug-helper** | Systematic debugging | Encountering bugs, errors, or performance issues |
| **docs-generator** | Generate documentation | Writing code comments, API docs, component docs |
| **git-workflow** | Git operations assistance | Branch management, merge conflicts, Git operations |
| **refactor-helper** | Refactor code | Code works but needs better structure |

## Installation

### Quick Install (One Command)

```bash
git clone https://github.com/timduncanwish/my-claude-skills.git ~/.claude/skills
```

### Manual Install

1. Clone this repository:
   ```bash
   git clone https://github.com/timduncanwish/my-claude-skills.git
   ```

2. Copy skills to Claude directory:
   ```bash
   cp -r my-claude-skills/*.md ~/.claude/skills/
   ```

3. Restart Claude Code

## Usage

Once installed, use skills in Claude Code:

```
/code-cleanup
/debug-helper
/refactor-helper
/docs-generator
/git-workflow
/commit-message
```

Or simply describe what you need, and Claude will automatically use the relevant skill.

## Updating

To get the latest skills:

```bash
cd ~/.claude/skills
git pull
```

## Customization

Feel free to modify these skills to fit your workflow:

1. Edit skill files in `~/.claude/skills/`
2. Test changes in Claude Code
3. Commit changes back to this repo

## Skill Structure

Each skill follows the standard format:

```yaml
---
name: skill-name
description: Clear description of what this skill does
---

# Skill Instructions

[Instructions that Claude follows when this skill is active]

## Examples
- Example 1
- Example 2

## Guidelines
- Guideline 1
- Guideline 2
```

## Project-Specific Skills

For project-specific skills (like the Briefa project), store them in:

```
your-project/.claude/skills/
├── verify.md
├── test.md
├── review.md
└── plan.md
```

These will be automatically available when working in that project.

## Contributing

Suggestions and improvements welcome! Feel free to:

- Report issues
- Suggest new skills
- Submit pull requests
- Share your custom skills

## License

MIT License - Feel free to use and modify for your needs.

## Resources

- [Claude Skills Documentation](https://www.claude.com/blog/skills)
- [Agent Skills Specification](http://agentskills.io)
- [Official Skills Repository](https://github.com/anthropics/skills)

---

**Last Updated:** 2025-01-12
