---
name: ux-prototyper
description: UI/UX best practices plus conventions for building minimal, self-contained HTML+CSS wireframes, mockups and prototypes. Enforces a two-phase workflow — low-fidelity wireframe, explicit approval, then full-fidelity mockup. Use when the user asks for a wireframe, mockup, UI prototype, screen/flow design, landing page draft, or wants to visualize an interface idea quickly.
---

# UX Prototyper

Build interfaces as single HTML files in two phases: a cheap grayscale wireframe to agree on structure, then a polished mockup worth looking at. Optimize for iteration speed and realistic look — not production code.

The approval gate is the point of this skill. A wrong layout caught in a wireframe costs one edit; caught in a finished mockup it costs the whole polish pass.

## When to use

- "Show me a mockup/wireframe/prototype of …"
- "Design a screen for …"
- "What would this dashboard/landing page/form look like?"
- Comparing layout or flow alternatives.

If the request is "make it look good" but no structure has been agreed, the answer is still phase 1.

Do **not** use for real product implementation (component libraries, build steps, tests are out of scope).

## Workflow

Two phases with one approval gate between them. Never jump straight to a polished mockup.

**Phase 1 — Wireframe (cheap, fast, structural)**
1. Clarify goal, target device (mobile/desktop), and the screens or states needed. If the user gave enough detail, proceed without questions.
2. Choose a proven layout pattern (see §Layout patterns) instead of inventing one.
3. Produce a grayscale wireframe (§Phase 1 conventions) as **one self-contained `.html` file per prototype**. Real labels, real content — no color, no imagery, no polish.
4. Build 2–3 variants only when the structure is genuinely contested; one when it isn't.
5. Present it and ask for approval on structure (§Approval gate). Then **stop and wait**.

**Phase 2 — Mockup (only after explicit approval)**
6. Fold structural feedback into the wireframe and re-present if it changed materially.
7. Upgrade the approved wireframe into a full-fidelity mockup: tokens, color, type, spacing, imagery, states, responsiveness, polish.
8. Verify in a browser and report (§Delivery).

## Phase 1 conventions (wireframes)

A wireframe answers "is this the right thing, laid out the right way?" — deliberately not "does it look good?". Resistance to polish is the feature; it keeps the conversation on structure.

Grayscale tokens, used instead of §Design tokens:

```css
:root {
  --wf-bg: #ffffff;      /* canvas */
  --wf-surface: #f3f4f6; /* filled blocks, cards, inputs */
  --wf-ink: #111827;     /* headings, primary text */
  --wf-muted: #6b7280;   /* secondary text, annotations */
  --wf-line: #8b93a0;    /* borders, dividers, placeholder outlines (3:1 on white) */
  --wf-radius: 4px;
  --wf-font: ui-monospace, "SF Mono", Menlo, monospace; /* annotations only */
}
```

- **Grayscale only.** No accent color, gradients, shadows, stock photos, or rounded-everything. One button may be filled `--wf-surface` to mark the primary action.
- **Media slots, not media.** Dashed `1px` border + centered label: `[image 16:9]`, `[avatar]`, `[chart]`, `[map]`, `[video]`.
- **Real labels, real numbers.** Use gray bars only for body copy whose wording doesn't matter. Never `Lorem ipsum`.
- **Hierarchy from size, weight, and placement.** If it isn't legible in gray, color won't save it.
- **Keep the real DOM.** Same landmarks, `button`/`a`/`label`, focus styles, 44px targets, 360px reflow. A wireframe you can't interrogate is a drawing.
- **Annotate what a static frame can't show.** Numbered badges on the screen + an ordered legend below: `1. "Filters" opens a 320px right drawer. 2. Search is debounced, 300ms.`
- **Include loading/empty/error frames** when they change the layout, not as an afterthought.
- **Variants differ in structure, not styling.** Same content in each so the comparison is about layout.

### Wireframe skeleton

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Wireframe — &lt;feature name&gt;</title>
<style>
  :root { --wf-bg:#fff; --wf-surface:#f3f4f6; --wf-ink:#111827;
          --wf-muted:#6b7280; --wf-line:#8b93a0; --wf-radius:4px;
          --wf-font: ui-monospace, "SF Mono", Menlo, monospace; }
  * { box-sizing: border-box; margin: 0; }
  body { font: 16px/1.5 system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
         color: var(--wf-ink); background: var(--wf-bg); }
  .wf-page { max-width: 1100px; margin: 0 auto; padding: 24px; }
  .wf-box { border: 1px solid var(--wf-line); border-radius: var(--wf-radius); }
  .wf-btn { min-height: 44px; padding: 0 24px; background: var(--wf-surface);
            border: 1px solid var(--wf-line); border-radius: var(--wf-radius);
            font: inherit; cursor: pointer; }
  .wf-ph { display: grid; place-items: center; min-height: 120px;
           border: 1px dashed var(--wf-line); color: var(--wf-muted);
           font-size: 13px; }
  .wf-bar { height: 10px; background: var(--wf-surface); border-radius: 999px; }
  .wf-note { margin-top: 24px; padding-top: 16px; border-top: 1px solid var(--wf-line);
             font: 13px/1.6 var(--wf-font); color: var(--wf-muted); }
  .wf-badge { display: inline-grid; place-items: center; width: 20px; height: 20px;
              border-radius: 50%; border: 1px solid var(--wf-ink); font-size: 11px; }
</style>
</head>
<body>
  <main class="wf-page">
    <h1>…</h1>
    <div class="wf-ph">[image 16:9]</div>
    <button class="wf-btn">…</button>
    <ol class="wf-note"><li>What happens on click.</li></ol>
  </main>
</body>
</html>
```

## Approval gate

Approval is about structure — layout, flow, hierarchy, content — not colors.

1. Deliver the file path plus one line per screen: what the user does there and what the layout commits to.
2. Put open decisions as closed questions with a recommendation:
   - "Checkout: single page (recommended) or three steps?"
   - "Settings: left sidebar on desktop, list page on mobile — agree?"
3. Say what you deliberately ignored at this fidelity (color, type, imagery, micro-interactions).
4. Ask for a yes: *"Approve the structure and I'll build the hi-fi mockup — or tell me what to change."*
5. **Stop. Do not begin the mockup on the same turn.**

Rules:
- Only explicit approval — or an explicit "skip the wireframe" — unlocks phase 2. Silence, "interesting", or feedback alone does not.
- Structural feedback → revise the wireframe file and re-present. Don't smuggle structural changes into the polish pass.
- Styling feedback → park it in a list and apply it in phase 2.
- If the user waives the gate, state the structural assumptions you're building on before you build.

## Design tokens (phase 2: mockups)

Phase 1 uses the grayscale set in §Phase 1 conventions. From phase 2 on, define every token once as CSS custom properties on `:root` and use them everywhere. Never hard-code ad-hoc values.

```css
:root {
  /* Spacing: 4px base scale */
  --space-1: 4px;  --space-2: 8px;  --space-3: 12px; --space-4: 16px;
  --space-5: 24px; --space-6: 32px; --space-8: 48px;  --space-10: 64px;

  /* Type scale (major third-ish) */
  --text-xs: 12px; --text-sm: 14px; --text-md: 16px;
  --text-lg: 20px; --text-xl: 24px; --text-2xl: 32px; --text-3xl: 40px;

  /* Color: neutral + one accent + semantic */
  --bg: #ffffff; --bg-subtle: #f5f6f8; --border: #e2e4e9;
  --text: #1a1d23; --text-muted: #5c6470;
  --accent: #2563eb; --accent-hover: #1d4ed8;
  --danger: #dc2626; --warning: #d97706; --success: #16a34a;

  --radius: 8px; --radius-lg: 12px;
  --shadow: 0 1px 3px rgb(0 0 0 / 0.08), 0 4px 12px rgb(0 0 0 / 0.06);

  --font: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
}
```

Dark mode: if requested (or the product implies it), redefine the same tokens under `@media (prefers-color-scheme: dark)` rather than adding new classes.

## UX best practices

Structure, hierarchy, forms, states, and accessibility apply in both phases. In phase 1, read token names as the grayscale equivalents; color-specific rules (§Color & contrast, dark mode) kick in with phase 2.

### Hierarchy & layout
- One primary action per screen. Make it visually dominant (filled accent button); everything else is secondary (outline) or tertiary (ghost/text button).
- Group related items with proximity and shared background; separate groups with `--space-6`+ and hairline borders, not boxes-in-boxes.
- Alignment beats centering: left-align text and form content; center only isolated hero/empty states.
- Max content width ~1100–1280px for desktop pages; keep line length 45–75 characters.
- Show, don't tell hierarchy: size, weight, and color carry meaning. Page title largest, section headings `--text-lg`, body `--text-md`, metadata `--text-sm` + `--text-muted`.

### Spacing & touch targets
- Use the 4px scale exclusively. Padding inside cards/buttons: `--space-3`–`--space-5`.
- Interactive elements ≥ 44×44px hit area (visually smaller controls get padding or pseudo-element expansion).
- Distinguish click from hover: cursor + hover state + `cursor: pointer` on all clickables.

### Color & contrast
- Text contrast ≥ 4.5:1 (3:1 for text ≥ 24px); UI borders/icons of interactive elements ≥ 3:1.
- Never use color alone to convey status — pair red/green with icon or text.
- Accent color only for interactive or primary elements. If everything is blue, nothing is.

### Interaction states
Every interactive element needs: default, `:hover`, `:focus-visible`, `:active`, `[disabled]`. Forms additionally: error, and the screen states below. Focus styles: visible `outline: 2px solid var(--accent); outline-offset: 2px` — never `outline: none` without a replacement.

Prototype-level states (mock data or fake progress, no backend):
- **Loading**: skeleton blocks (gray shimmer) or spinner where data will appear.
- **Empty**: centered icon + one-line explanation + primary action.
- **Error**: inline message near the cause + recovery action.
- Include these states as visible sections or toggles when they matter to the design.

### Forms
- Label above the field, sentence case. Placeholder is an example, never the label.
- Validate on blur/submit; show errors below the field in `--danger` with the input border in `--danger`.
- One column; related fields (city/zip) may pair. Mark only truly required fields; default to not showing `*` spam.
- Primary button names the outcome ("Create project"), not "Submit".

### Feedback & affordance
- Buttons press (`:active` scale/translate), links underline on hover, cards with `box-shadow` invite click, static cards don't.
- Destructive actions get confirmation and a distinct `--danger` style.
- After a mock "action" (save, delete), show a toast: bottom center/right, `role="status"`, auto-dismiss.

### Navigation & structure
- Semantic landmarks: `<header> <nav> <main> <aside> <footer>`; one `<h1>` per page.
- Mobile: bottom tab bar (3–5 items) or hamburger + slide-over; desktop: top bar or left sidebar.
- Current location must be visibly indicated in nav.

### Responsive
- Mobile-first: base styles are the phone layout; add `@media (min-width: …)` upgrades.
- Breakpoints: ~640px (large phone/landscape), ~768px (tablet), ~1024px (desktop). Use only what the design needs.
- Verify no horizontal scrolling at 360px width.

## HTML/CSS conventions

These apply to both phases. Phase 1 additionally drops color, imagery, and polish, and adds annotations.

- Semantic elements over `div` soup: `button` for actions (not clickable `div`), `a` for navigation, `table`/list semantics for data, `<label for>`.
- All CSS in a single `<style>` block in `<head>`. All JS (if any) in one `<script>` before `</body>`.
- Prefer zero JavaScript. Pure-CSS interactions first:
  - Tabs/toggles: `:checked` + sibling selectors with hidden radio/checkbox inputs.
  - Show/hide: `<details>`/`<summary>`.
  - Hover/menus: `:hover`/`:focus-within`.
  - Modal: `dialog` element (works without JS via `popover` attribute or a `:target` fallback).
- Add minimal vanilla JS only when CSS can't fake it (e.g., switching mock data). Keep it under ~50 lines, no dependencies.
- Multiple screens in one file: stack them vertically separated by a labeled divider, or use CSS-only tabs. Each screen must be independently understandable.
- Comment the file sparingly but usefully: `<!-- Screen 2: empty state -->`, section markers in CSS.

### Mockup skeleton (phase 2)

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Prototype — &lt;feature name&gt;</title>
<style>
  :root { /* tokens from §Design tokens (phase 2) */ }
  * { box-sizing: border-box; margin: 0; }
  body { font: var(--text-md)/1.5 var(--font); color: var(--text); background: var(--bg); }
  .page { max-width: 1100px; margin: 0 auto; padding: var(--space-5); }
  .btn { display: inline-flex; align-items: center; gap: var(--space-2);
         min-height: 44px; padding: 0 var(--space-5); border-radius: var(--radius);
         border: 1px solid transparent; font: inherit; cursor: pointer; }
  .btn-primary { background: var(--accent); color: #fff; }
  .btn-primary:hover { background: var(--accent-hover); }
  .btn:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }
  @media (min-width: 768px) { /* desktop upgrades */ }
</style>
</head>
<body>
  <header>…</header>
  <main class="page">
    <h1>…</h1>
    …
  </main>
</body>
</html>
```

## Layout patterns (prefer these)

| Need | Pattern |
|---|---|
| App dashboard | Sidebar nav + content grid of stat cards + table/list |
| Settings/form | Single column, max ~560px, sections with headings |
| Landing page | Hero (headline, subtext, CTA) → features grid (2–3 col) → social proof → footer CTA |
| Feed/timeline | Left rail nav + centered list of cards |
| Detail page | Breadcrumb + header block + two-column main/meta aside |
| Mobile app screen | Status-bar spacer → content scroll → bottom tab bar |
| Modal/confirm | Centered `dialog`, backdrop, one primary + one cancel action |

## Icons & imagery

Phase 1: no icons or images — use labeled placeholder slots (§Phase 1 conventions).

- Inline SVG (stroke style, `width/height=20`, `stroke="currentColor"`) for icons; no icon font/CDN dependency.
- Photos: gray gradient or `https://picsum.photos/seed/<word>/<w>/<h>` placeholder.
- Avatars: colored initials circle (deterministic color by name).

## Accessibility checklist (must pass in both phases)

- [ ] Landmarks + one `h1`; headings in order
- [ ] All interactive elements are `button`/`a`/`input` with accessible names
- [ ] Visible `:focus-visible` styles
- [ ] Contrast ≥ 4.5:1 body / 3:1 large text
- [ ] Form fields have `<label for>`
- [ ] Works at 360px width without horizontal scroll
- [ ] Tap targets ≥ 44px

## Delivery

### Phase 1 — wireframe

1. Save as `<slug>-wireframe.html` (e.g., `checkout-flow-wireframe.html`).
2. Open it and check both breakpoints; a wireframe must still not scroll horizontally at 360px.
3. Present per §Approval gate, then wait for the reply.

### Phase 2 — mockup (after approval)

1. Save as `<slug>.html`. Never overwrite the approved wireframe — it is the record of what was agreed.
2. Open in browser (`open <file>.html`) and verify: desktop + 360px, every interactive state, loading/empty/error sections if included.
3. State what changed from the wireframe and why, in one or two lines (e.g., "hero image added, CTA moved above the fold, secondary action demoted to ghost").
4. Tell the user: file path, screens/states included, and what to click. Offer concrete variants (e.g., "want a dark-mode or mobile-first version?") instead of generic follow-ups.
