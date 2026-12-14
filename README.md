# ux-prototyper

An [Agent Skill](https://agentskills.io) for designing and prototyping interfaces as minimal, self-contained HTML+CSS files.

It enforces a two-phase workflow: agree on structure in a cheap grayscale wireframe first, pass an explicit approval gate, then upgrade to a full-fidelity mockup. A layout mistake caught in a wireframe costs one edit; caught in a finished mockup, it costs the entire polish pass.

## Workflow

```mermaid
flowchart LR
    A[Request] --> B[Phase 1: Wireframe]
    B --> C{Approval gate}
    C -->|Structural feedback| B
    C -->|Explicit approval| D[Phase 2: Mockup]
    A -.->|Explicit skip| D
```

1. **Phase 1 — Wireframe (`<slug>-wireframe.html`)**
   - Grayscale-only layout with real labels and realistic numbers (never `Lorem ipsum`).
   - Dashed placeholder slots (`[image 16:9]`, `[chart]`, `[avatar]`, `[map]`, `[video]`) instead of imagery or icons.
   - Numbered annotation badges with a legend for interactions a static frame cannot show.
   - Real semantic DOM, focus styles, 44px tap targets, and 360px mobile reflow from the start.
   - Builds 2–3 structural variants only when the layout is genuinely contested.
2. **Approval gate**
   - Presents each screen's purpose and layout commitments, open decisions as closed questions with recommendations, and what was intentionally deferred (color, typography, imagery, micro-interactions).
   - Stops and waits for explicit approval before starting Phase 2.
   - Structural feedback revises the wireframe; styling feedback is parked for Phase 2.
3. **Phase 2 — Mockup (`<slug>.html`)**
   - Keeps `<slug>-wireframe.html` intact as the record of what was agreed.
   - Upgrades the structure with CSS custom-property design tokens, color and contrast, typography, spacing, inline SVG icons, placeholder imagery/avatars, optional dark mode, and interaction/screen states (loading, empty, error, form validation, toasts).
   - Verified in a browser at desktop and 360px widths, reporting what changed from the wireframe and why.

## Installation

### Using the skills CLI

```bash
npx skills add rand0me/ux-prototyper-agent-skill
```

### Manual installation

Clone the repository into your agent's skills directory as `ux-prototyper`:

```bash
# Shared user skills directory
git clone https://github.com/rand0me/ux-prototyper-agent-skill.git ~/.agents/skills/ux-prototyper

# Or agent-specific paths, e.g.:
# ~/.claude/skills/ux-prototyper
# ~/.codex/skills/ux-prototyper
# ./.agents/skills/ux-prototyper  (project-local)
```

## Usage

Ask your coding agent to design or visualize a UI. Prompts that activate the skill:

- *"Show me a wireframe for a team billing settings page."*
- *"Design a dashboard for monitoring background jobs — desktop and mobile."*
- *"Compare two layout options for an onboarding checklist."*
- *"Mock up a landing page for an API latency monitor."*

By default, even requests like *"make it look good"* start in Phase 1 if no structure has been agreed yet. To bypass Phase 1 when the layout is already settled, explicitly tell the agent to skip the wireframe — it will state its structural assumptions before building the mockup.

## What the skill enforces

See [`SKILL.md`](./SKILL.md) for the complete specification, token sets, HTML skeletons, and checklists. Highlights:

- **Single-file, zero-build deliverables:** One `.html` file per prototype with a single `<style>` block and no external CSS, JS, or icon-font dependencies.
- **Pure-CSS interactions first:** Uses native `<details>`/`<summary>`, `<dialog>`/`popover`, `:checked` toggles, and `:focus-within`; adds minimal vanilla JS (under ~50 lines) only when CSS cannot cover the behavior.
- **Token-driven styling:** Dedicated grayscale tokens in Phase 1 (`--wf-*`) and a 4px spacing scale, type scale, neutral/accent/semantic colors, and `@media (prefers-color-scheme: dark)` support in Phase 2.
- **Proven layout patterns:** Defaults to established structures for app dashboards, settings/forms, landing pages, feeds/timelines, detail pages, mobile screens, and confirmation modals.
- **Accessibility and responsiveness in both phases:** Semantic landmarks, single `<h1>` with ordered headings, native interactive controls with `<label for>`, visible `:focus-visible`, contrast ≥ 4.5:1 body / 3:1 large text and UI borders, ≥ 44×44px tap targets, and no horizontal scrolling at 360px.

### Out of scope

This skill optimizes for iteration speed and realistic visual inspection — not production frontend code, component libraries, build steps, or test suites.

## Repository structure

- [`SKILL.md`](./SKILL.md) — Skill frontmatter and full agent instructions (workflow, tokens, skeletons, UX rules, layout patterns, and checklists).
- `README.md` — Repository overview and installation guide.
