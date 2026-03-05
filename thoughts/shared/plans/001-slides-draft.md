# AI Harness Engineering — Ignite Talk Slides Implementation Plan

## Overview

Create a draft Ignite-format slide deck for the "AI Harness Engineering" talk using Slidev. The talk is 5 minutes, 20 slides, 15 seconds per slide (auto-advancing). Slides must distill complex concepts into punchy, single-idea-per-slide format. A Taskfile.yml is included for local development.

## Skill Reference

This implementation uses the **slidev** OpenCode skill. All Slidev-specific implementation decisions below are drawn directly from the skill's bundled reference files at `/Users/adriel/.opencode/skill/slidev/references/`. Implementors must consult the skill before writing any Slidev syntax.

| Skill Reference | Used For |
|----------------|----------|
| `core-headmatter.md` | Deck-wide config: theme, timer, transition defaults, autoplay |
| `core-frontmatter.md` | Per-slide layout, transition, zoom overrides |
| `core-animations.md` | `v-click`, `v-clicks`, slide transitions (`slide-left`) |
| `core-cli.md` | Exact CLI flags for `slidev`, `slidev build`, `slidev export` |
| `core-layouts.md` | Layout selection for each slide |
| `presenter-timer.md` | `duration: 5min`, `timer: countdown` in headmatter |
| `animation-rough-marker.md` | `v-mark.circle`, `v-mark.underline`, `v-mark.highlight` on key terms |
| `code-line-highlighting.md` | Click-based line highlighting on code slides: `{1|2|3|all}` |
| `diagram-mermaid.md` | Mermaid flowchart for the workflow pipeline slide |
| `style-icons.md` | MDI icons (`@iconify-json/mdi`) for phase slides and CTA |
| `style-scoped.md` | Per-slide `<style>` blocks for layout tweaks |

## Current State Analysis

- Repository has only `AGENTS.md` and a `thoughts/` directory — no Slidev project exists yet
- Source material: `thoughts/adriel-perkins/tickets/draft-ai-harness.md` (research draft) + Substack post
- No existing `package.json`, `slides.md`, or `Taskfile.yml`

## Desired End State

```
/
├── slides.md              # Slidev presentation source (20 slides)
├── package.json           # Slidev + theme + icon dependencies, npm scripts
├── Taskfile.yml           # Task runner: dev, build, export, install
└── thoughts/
    └── shared/
        └── plans/
            └── 001-slides-draft.md  # This plan
```

- `task dev` launches the Slidev dev server with the slides open in browser
- `task build` builds a static version
- `task export` exports to PDF
- Slides compile and load without errors or console warnings
- 20 slides, Ignite timing enforced in headmatter, presenter notes on every slide

## What We're NOT Doing

- Not creating a custom theme (using `seriph` built-in)
- Not using Monaco editor or runnable code blocks (Ignite is too fast for interaction)
- Not deploying/hosting the slides
- Not finalizing speaker notes — they are first-draft talking points
- Not using `v-click` animations that require audience clicks — slides auto-advance; all content must be visible immediately on load (no hidden `v-click` elements that would never be revealed)

## Implementation Approach

1. Initialize the Slidev project: `package.json` with correct dependencies and npm scripts
2. Create `Taskfile.yml` wrapping the npm scripts per CLI reference
3. Write `slides.md` with all 20 slides, applying skill-specified Slidev features throughout
4. Verify slides load and all 20 render correctly

---

## Phase 1: Initialize Slidev Project

### Overview

Create `package.json` and `Taskfile.yml`. No slides written yet — just the scaffolding needed to run `npm install` and `task dev`.

### Changes Required

#### 1. `package.json`

**File**: `package.json`  
**Skill reference**: `core-cli.md` (npm script conventions)

```json
{
  "name": "ai-harness-engineering-talk",
  "private": true,
  "scripts": {
    "dev": "slidev --open",
    "build": "slidev build",
    "export": "slidev export"
  },
  "dependencies": {
    "@slidev/cli": "latest",
    "@slidev/theme-seriph": "latest",
    "@iconify-json/mdi": "latest"
  }
}
```

Notes:
- `@iconify-json/mdi` required per `style-icons.md` — enables `<mdi-*>` icon components
- `@slidev/theme-seriph` must be listed as a dependency so `npm install` fetches it; the `seriph` theme key in headmatter will resolve to this package

#### 2. `Taskfile.yml`

**File**: `Taskfile.yml`  
**Skill reference**: `core-cli.md` (exact CLI flags)

```yaml
version: '3'

tasks:
  install:
    desc: Install npm dependencies
    cmds:
      - npm install

  dev:
    desc: Start Slidev dev server and open in browser
    cmds:
      - npm run dev

  build:
    desc: Build slides as static web app
    cmds:
      - npm run build

  export:
    desc: Export slides to PDF
    cmds:
      - npm run export

  export-pptx:
    desc: Export slides to PowerPoint
    cmds:
      - npx slidev export --format pptx
```

### Success Criteria

#### Automated Verification
- [x] `npm install` completes without errors
- [x] `task --list` shows all 5 tasks

#### Manual Verification
- [ ] `task dev` starts the server and opens browser

---

## Phase 2: Write `slides.md` — All 20 Slides

### Overview

Write the full `slides.md`. Every Slidev feature used must follow the skill reference exactly. The headmatter configures the entire deck; each slide uses per-slide frontmatter for layout and transitions.

### Headmatter (Deck-Wide Config)

**Skill references**: `core-headmatter.md`, `presenter-timer.md`

```yaml
---
theme: seriph
title: AI Harness Engineering
author: Adriel Perkins
highlighter: shiki
transition: slide-left
aspectRatio: 16/9
canvasWidth: 980
duration: 5min
timer: countdown
fonts:
  sans: Inter
  mono: Fira Code
defaults:
  layout: default
---
```

Key decisions from skill references:
- `transition: slide-left` in headmatter sets the default for all slides (`core-headmatter.md` → `defaults:` + `core-animations.md` transition list)
- `duration: 5min` + `timer: countdown` from `presenter-timer.md` — shows a countdown in presenter view for the Ignite format
- `fonts.sans: Inter` + `fonts.mono: Fira Code` from `core-headmatter.md` fonts block — loaded from Google Fonts automatically
- No `autoplay` in headmatter (Slidev does not support `autoplay`/`autoplayDelay` as headmatter fields — Ignite auto-advance is typically handled by the venue's presentation software or via export; the timer gives the speaker the cue)

### Slide Map (20 slides × 15 seconds = 5 minutes)

| # | Title | Layout | Key Skill Features |
|---|-------|--------|-------------------|
| 1 | AI Harness Engineering | `cover` | `v-motion` entrance on subtitle |
| 2 | We're at a plateau | `statement` | `v-mark.circle` on "harness" |
| 3 | "Vibe coding" defined | `default` | Plain bullet list, `v-mark.strike-through` on "vibe coding" |
| 4 | Why scolding fails | `fact` | Large stat/fact text |
| 5 | Mitchell Hashimoto's definition | `quote` | `quote` layout verbatim |
| 6 | 3 core failure patterns | `two-cols-header` | Left col: patterns, right col: solutions |
| 7 | The bootstrapped workflow | `default` | **Mermaid flowchart** (`diagram-mermaid.md`) |
| 8 | Phase 1: Research | `default` | `<mdi-magnify />` icon, code snippet |
| 9 | Phase 2: Plan | `default` | `<mdi-file-document-outline />` icon, AGENTS.md code with line highlighting |
| 10 | Phase 3: Implement | `default` | `<mdi-code-braces />` icon, bash code block |
| 11 | Intentional Compaction | `fact` | `v-mark.box` around "< 50%" |
| 12 | Phase 4: Validate | `default` | `<mdi-check-circle-outline />` icon, bash snippet |
| 13 | Context is a budget | `statement` | `v-mark.underline` on "More ≠ better" |
| 14 | Own your control flow | `default` | Small state machine table |
| 15 | Security shifts left | `default` | `<mdi-shield-lock-outline />` icon, 3-item list |
| 16 | The harness is portable | `fact` | Three tool logos as icons |
| 17 | The new engineer role | `statement` | `v-mark.highlight` on "reviewing plans" |
| 18 | Learning happens in the plan | `quote` | Personal quote from Substack |
| 19 | The right thing = the only thing | `statement` | Bold single-line thesis |
| 20 | Ship it — CTA | `end` | GitHub + Substack links with `<mdi-github />` |

### Detailed Slide Specifications

#### Slides 1 (Cover)
**Skill**: `core-frontmatter.md` (layout: cover), `core-animations.md` (v-motion)

```yaml
---
layout: cover
---
```
```md
# AI Harness Engineering

<p v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { delay: 300 } }">
From vibe coding to production-grade engineering
</p>

**Adriel Perkins**

<!-- Introduce yourself, one sentence. The thesis: we're going to talk about how to make AI actually ship code. -->
```

#### Slide 7 (Workflow — Mermaid)
**Skill**: `diagram-mermaid.md`

```md
# The Bootstrapped Workflow

\```mermaid {theme: 'dark', scale: 0.85}
graph LR
  A[Ticket] --> B[/create_plan]
  B --> C[/implement_plan]
  C --> D[/validate_plan]
  D --> E[/commit]
  E --> F[PR]
\```

<!-- This is the full loop. Each phase produces an artifact on the filesystem — that's what makes it resumable and deterministic. -->
```

#### Slide 9 (Plan — Code with Line Highlighting)
**Skill**: `code-line-highlighting.md`

````md
# Phase 2: Plan `/create_plan`

```md {1|3-4|all}
# AGENTS.md — Working in This Repository

- Planning: `/create_plan thoughts/tickets/feature.md`
- Implementing: `/implement_plan thoughts/plans/feature.md`
```

The spec-first roadmap. The AI stops guessing.

<!-- The plan is the ground truth. If context is interrupted, the next session picks up the plan and continues. -->
````

The `{1|3-4|all}` syntax from `code-line-highlighting.md` progresses highlighting across three click states. Since slides auto-advance in Ignite, set the slide to show `{all}` by default — use static highlighting `{all}` instead of click-based to ensure all content is visible immediately.

**Correction**: Use `{all}` static highlighting for all code slides (no `|` click separators) since Ignite auto-advances and clicks would never fire.

#### Slides 8, 10, 12 (Phase slides with icons)
**Skill**: `style-icons.md` — requires `@iconify-json/mdi` in package.json

```md
<mdi-magnify class="text-4xl text-blue-400" />
```

#### Slide 11 (Compaction — v-mark)
**Skill**: `animation-rough-marker.md`

```md
# Intentional Compaction

Keep context <span v-mark.box="{ color: '#f97316' }">below 50%</span>

Use the **filesystem** as persistent memory — not the context window.
```

Since this is auto-advancing, `v-mark` without a click number renders immediately on slide entry — correct behavior for Ignite format.

### Presenter Notes Format

Every slide ends with an HTML comment block per `core-syntax.md`:

```md
<!-- 15-second talking point: one punchy sentence for each beat of the slide. -->
```

### Changes Required

**File**: `slides.md`  
Full 20-slide file with headmatter, per-slide frontmatter, content, presenter notes, Mermaid diagram, MDI icons, v-mark rough markers, and static line-highlighted code blocks.

### Success Criteria

#### Automated Verification
- [x] `npm run dev` starts without errors and loads all 20 slides
- [ ] Browser console shows no layout-not-found or missing-component warnings
- [ ] `npm run export` produces a PDF with 20 pages

#### Manual Verification
- [ ] All 20 slides render in browser with `seriph` theme applied
- [ ] Slide 7 shows a rendered Mermaid flowchart (not raw text)
- [ ] Slides 8–10, 12, 20 show MDI icons rendered correctly
- [ ] Slide 11 shows the orange box rough marker around "below 50%"
- [ ] Slide 9 code block shows all lines highlighted
- [ ] Presenter view (`/presenter`) shows countdown timer (5min) and notes on every slide
- [ ] `v-motion` subtitle on slide 1 animates in on load

---

## Testing Strategy

1. `task install` → confirm clean install, no missing peer deps
2. `task dev` → manually navigate all 20 slides, check each renders
3. Open `/presenter` → verify countdown timer and notes visible
4. `task export` → open PDF, confirm 20 pages, check Mermaid and icons exported correctly
5. `task build` → confirm static build completes in `dist/`

---

## References

- Original ticket: `thoughts/adriel-perkins/tickets/001-slides-draft.md`
- Talk draft: `thoughts/adriel-perkins/tickets/draft-ai-harness.md`
- Substack: https://adrielperkins.substack.com/p/harnessing-ai-for-production
- Slidev skill: `/Users/adriel/.opencode/skill/slidev/`
- Mitchell Hashimoto on harness engineering: https://youtu.be/WjckELpzLOU?t=5856
