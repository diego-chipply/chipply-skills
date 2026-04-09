# Chipply Design Conventions Skill

This skill encodes Chipply's design system conventions, component patterns, and workflow standards. Load this before any design work in Figma or before generating specs, AC, or design recommendations for Chipply products.

---

## Platform Context

Chipply is an ecommerce platform builder. The product surfaces include:
- Store/product configuration flows
- Order and production management
- Reporting and data tables
- Admin and dealer-facing interfaces

Design decisions should reflect the context of a B2B ecommerce tool — functional density over decorative style, clear data hierarchy, and workflows that support high-volume operations.

---

## Figma File Keys

| File | Key |
|---|---|
| UI Library (component source of truth) | `BLts2UzbDEmlnksAFxYBKm` |

> TODO: Add additional file keys for product areas (Production Management, Reporting, etc.) as they are confirmed.

---

## Component-First Workflow

Before recommending or designing any new component:

1. Search the UI Library (`BLts2UzbDEmlnksAFxYBKm`) using `search_design_system`
2. Confirm the component exists and is current using `get_design_context`
3. Only propose a net-new component if nothing suitable exists
4. If reusing, note the exact component name and file location in specs

**Known components in the UI Library:**
- Tables (with sort states)
- Checkboxes
- Page headers (with sort/filter controls)
- Bulk action footers
- Filter pills
- Form elements

> TODO: Expand this list with full component inventory from library audit.

---

## Number Display Conventions

| Data type | Format | Example |
|---|---|---|
| Identifiers (order #, SKU, ID) | Always full, never abbreviated | `#1042983` not `#1M` |
| Metrics (revenue, counts, quantities) | k/M shorthand in reports | `$42k`, `1.2M units` |
| Currency | Dollar sign, 2 decimal places in detail views | `$1,042.50` |
| Percentages | One decimal place | `12.4%` |

---

## Layout and Spacing

> TODO: Document grid system, spacing scale, and breakpoints used across Chipply products.

---

## Typography

> TODO: Document type scale, font family, and usage rules.

---

## Color and Status

> TODO: Document color tokens, semantic usage (error, warning, success, info), and status badge conventions.

---

## Data Tables

Tables are a primary pattern across Chipply. Key conventions:

- Sortable columns use header sort states from the UI Library
- Bulk actions surface in the footer component (not inline)
- Row selection uses checkboxes from the UI Library
- Empty states should always include a clear CTA

> TODO: Document column width conventions, pagination behavior, and row action patterns.

---

## Print and Label Specs

| Label type | Size |
|---|---|
| Process Label | 4" x 3" |
| Item Label | 2.25" x 1.25" |

Print flow: native OS print dialog, user selects printer. Compatible with Zebra, Dymo, and standard printers. Barcodes are scan-gun keyboard wedge — no special integration required.

---

## Communication Conventions

When writing Slack messages, Jira tickets, or stakeholder updates:

- Address individuals by name — not "team" or "all"
- Known names: Dylan (dev), Liz / Elizabeth (collaborator), Kathleen (PM), Lynn (stakeholder)
- No em dashes in copy
- Short, direct, copy-paste-ready
- Jira AC: numbered list, plain language, each item independently testable

---

## Open TODOs

The following sections need to be filled in to make this skill fully operational:

- [ ] Full component inventory from UI Library audit
- [ ] Additional Figma file keys by product area
- [ ] Grid and spacing scale
- [ ] Type scale and font rules
- [ ] Color token documentation
- [ ] Table column and pagination conventions
- [ ] Status badge and icon usage rules
