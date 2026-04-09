# Figma Workflow Skill

This skill codifies working patterns for the Figma MCP at Chipply, built from real usage and testing. Follow these rules before every Figma MCP tool call to avoid the most common failure modes.

---

## MCP Tools Available

| Tool | Use for |
|---|---|
| `get_design_context` | Primary tool — gets component structure, props, variants, layout, and screenshot from a design file node. Visual output comes from this tool, not a separate screenshot tool. |
| `get_metadata` | Lightweight node metadata (name, type, children) — use when `get_design_context` is overkill |
| `get_variable_defs` | Gets design tokens / variable definitions for a node. Requires explicit `fileKey`. |
| `search_design_system` | Searches for components, variables, styles by name. Requires explicit `fileKey` — always ask user for file URL if not provided. |
| `get_context_for_code_connect` | Gets structured component metadata including properties, variants, and descendants for code connect workflows |
| `generate_diagram` | Creates flowcharts, sequence diagrams, Gantt charts, state diagrams in FigJam using Mermaid |
| `get_figjam` | Gets content from a FigJam file node |

### Tools that do NOT exist
- `get_screenshot` — this is NOT a standalone tool. Visual output comes from `get_design_context` with `excludeScreenshot: false` (which is the default). Never call `get_screenshot` directly.

---

## Critical: Node ID Format

Figma node IDs must use **colon format** for MCP API calls.

- URLs use hyphens: `2703-12814`
- API calls use colons: `2703:12814`

Always convert when extracting a node ID from a URL before passing to any tool.

---

## Critical: URL Type Matters

**Use design file URLs, not prototype links.**

- `https://www.figma.com/design/FILE_KEY/File-Name?node-id=2703-12814` ✅
- `https://www.figma.com/proto/FILE_KEY/...` ❌ — prototype links are unreliable for frame retrieval and often return nothing or the wrong node

If the user gives you a prototype link, ask for the design file URL with an explicit node ID instead, or navigate to the file key directly.

---

## Getting Visual Output (Screenshots)

Do NOT use a separate screenshot tool. Use `get_design_context` — it returns visual output by default.

- `excludeScreenshot: false` = default behavior, includes visual
- `excludeScreenshot: true` = structure only, no visual

If the user asks to "see" a frame or "show" a component, call `get_design_context` without setting `excludeScreenshot`.

---

## search_design_system Requirements

`search_design_system` requires an explicit `fileKey` parameter. It will not work without one.

- If the user says "check if a dropdown exists" without providing a file — ask for the Figma file URL first
- Extract the file key from the URL: `https://www.figma.com/design/FILE_KEY/...`
- Chipply UI Library file key: `BLts2UzbDEmlnksAFxYBKm`

---

## UI Library / Component Audit Workflow

When the user asks to check existing components before creating a new one:

1. Use `search_design_system` with `fileKey: BLts2UzbDEmlnksAFxYBKm` and the component type as query
2. If results are found, use `get_design_context` on the matching node to confirm it's current and suitable
3. Only recommend a net-new component if nothing suitable exists
4. Report: what was found, which file it lives in, whether it's current enough to use

**Chipply UI Library** contains: tables, checkboxes, headers with sort states, footer components with bulk actions, filter pills, and form elements.

---

## Design Context for Dev Specs

When pulling design context to write Jira AC or dev specs:

1. Get the design file URL with node ID from the user
2. Convert node ID from hyphen to colon format
3. Call `get_design_context` — returns component structure, variants, props, layout, and visual
4. Translate findings into spec language — do not dump raw API output

---

## FigJam Diagrams

Use `generate_diagram` for flowcharts, sequence diagrams, state diagrams, and Gantt charts.

Supported Mermaid types: `graph`, `flowchart`, `sequenceDiagram`, `stateDiagram`, `stateDiagram-v2`, `gantt`

Rules:
- Use `LR` direction by default for graph/flowchart
- Put all shape and edge text in quotes: `["Text"]`, `-->|"Edge Text"|`
- No emojis in Mermaid code
- No `\n` for newlines
- Do not use the word "end" in classNames

---

## Common Failure Modes

| Problem | Fix |
|---|---|
| Tool returns empty or wrong node | Check that URL is a design file link, not a prototype link |
| Node ID rejected | Convert from hyphen to colon format |
| `search_design_system` fails | Ensure `fileKey` is passed explicitly |
| Can't find component | Use `search_design_system` with `fileKey: BLts2UzbDEmlnksAFxYBKm` before browsing manually |
| No visual output | Use `get_design_context` — not a separate screenshot tool |
| Screenshot is wrong frame | Confirm node ID is scoped to the specific frame, not a parent container |

---

## Output Conventions

- Specs and AC: short, copy-paste-ready, no em dashes
- Address Slack messages to named individuals (Dylan, Liz, Kathleen, Lynn) — not "team"
- Jira AC format: numbered list, plain language, each item independently testable
- Do not dump raw design context JSON — translate into human-readable spec language
