# chipply-skills

Shared AI skills for Chipply design and development workflows. These skills are loaded by Claude Code before performing tasks in Figma, writing specs, or generating design recommendations.

## Skills

### `skills/figma-workflow`
Covers the Figma MCP — tool selection, node ID format, URL type requirements, component audit workflow, and common failure modes. Load this before any Figma MCP tool call.

### `skills/chipply-design`
Chipply's design system conventions — component patterns, number display rules, table conventions, print specs, and communication standards. Load this before designing, speccing, or making component recommendations.

## Usage in Claude Code

Reference these skills in your project's `CLAUDE.md`:

```markdown
@chipply-skills/skills/figma-workflow.md
@chipply-skills/skills/chipply-design.md
```
