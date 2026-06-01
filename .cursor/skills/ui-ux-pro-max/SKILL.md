# ui-ux-pro-max

Searchable UI/UX knowledge base with BM25 retrieval and a design-system generator. Use when the user asks to design, build, review, fix, or improve interfaces.

## Skill layout

```txt
.cursor/skills/ui-ux-pro-max/
├── SKILL.md
├── data/
│   ├── charts.csv
│   ├── colors.csv
│   ├── icons.csv
│   ├── landing.csv
│   ├── products.csv
│   ├── styles.csv
│   ├── typography.csv
│   ├── ui-reasoning.csv      # reasoning rules for --design-system
│   ├── ux-guidelines.csv
│   ├── web-interface.csv
│   └── stacks/               # stack-specific implementation guidelines
│       ├── html-tailwind.csv
│       ├── vue.csv
│       ├── nuxtjs.csv
│       └── nuxt-ui.csv
└── scripts/
    ├── search.py             # CLI entry point
    ├── core.py               # BM25 search over CSV domains/stacks
    └── design_system.py      # multi-domain aggregation + persistence
```

## Data inventory

| Dataset | File | Rows (approx.) | Used for |
|---------|------|----------------|----------|
| Styles | `styles.csv` | 67 | UI styles, effects, AI/CSS keywords |
| Colors | `colors.csv` | 96 | Palettes by product type |
| Typography | `typography.csv` | 56 | Font pairings, Tailwind config |
| UX | `ux-guidelines.csv` | 98 | Do/don't, a11y, interaction |
| Charts | `charts.csv` | 25 | Chart type + library picks |
| Products | `products.csv` | 95 | Product → style/pattern mapping |
| Landing | `landing.csv` | 30 | Section order, CTA placement |
| Icons | `icons.csv` | 100 | Icon libraries and usage |
| Web | `web-interface.csv` | 30 | ARIA, focus, semantics |
| Reasoning | `ui-reasoning.csv` | 100 | Rules for design-system output |

**Stack CSVs (implementation guidelines):** `html-tailwind`, `vue`, `nuxtjs`, `nuxt-ui` (~50 rows each).

> `core.py` also references `react` (`react-performance.csv`) and additional stacks (`react`, `nextjs`, `astro`, `svelte`, etc.) that are **not present** in `data/stacks/` yet. Searching those stacks returns a file-not-found error until CSVs are added.

---

## Prerequisites

Python 3 is required:

```bash
python3 --version || python --version
```

**macOS:** `brew install python3`  
**Ubuntu/Debian:** `sudo apt update && sudo apt install python3`  
**Windows:** `winget install Python.Python.3.12`

---

## How to use this skill

When the user requests UI/UX work, follow this workflow.

### Step 1: Analyze requirements

Extract from the request:

- **Product type** — SaaS, e-commerce, portfolio, dashboard, landing page, etc.
- **Style keywords** — minimal, playful, professional, dark mode, etc.
- **Industry** — healthcare, fintech, beauty, etc.
- **Stack** — match the project (for this Nuxt repo: `nuxtjs` or `nuxt-ui`; otherwise `html-tailwind`)

### Step 2: Generate design system (required)

Always start with `--design-system`:

```bash
python3 .cursor/skills/ui-ux-pro-max/scripts/search.py "<product> <industry> <keywords>" --design-system -p "Project Name"
```

This:

1. Searches `product`, `style`, `color`, `landing`, and `typography` in parallel
2. Applies rules from `ui-reasoning.csv`
3. Returns pattern, style, colors, typography, effects, and anti-patterns

**Example:**

```bash
python3 .cursor/skills/ui-ux-pro-max/scripts/search.py "beauty spa wellness service elegant" --design-system -p "Serenity Spa"
```

### Step 2b: Persist design system (optional)

Add `--persist` to save Master + page overrides under the **project working directory** (or `-o`):

```bash
python3 .cursor/skills/ui-ux-pro-max/scripts/search.py "<query>" --design-system --persist -p "Project Name" -o /path/to/project
```

Creates:

- `design-system/<project-slug>/MASTER.md` — global source of truth
- `design-system/<project-slug>/pages/` — page-specific overrides

**Page override:**

```bash
python3 .cursor/skills/ui-ux-pro-max/scripts/search.py "<query>" --design-system --persist -p "Project Name" --page "dashboard" -o /path/to/project
```

Also creates `design-system/<project-slug>/pages/dashboard.md`.

**Hierarchical retrieval:**

1. For a page (e.g. checkout), read `design-system/<slug>/pages/checkout.md` first
2. Page rules **override** MASTER
3. If no page file exists, use `MASTER.md` only

`<project-slug>` is derived from `-p` (lowercase, spaces → hyphens). Without `-p`, the slug comes from the query string used in generation.

### Step 3: Supplement with domain searches

```bash
python3 .cursor/skills/ui-ux-pro-max/scripts/search.py "<keyword>" --domain <domain> [-n <max_results>]
```

| Need | Domain | Example |
|------|--------|---------|
| Style / AI prompt keywords | `style` | `--domain style "glassmorphism dark"` |
| Icons | `icons` | `--domain icons "navigation social"` |
| Charts | `chart` | `--domain chart "real-time dashboard"` |
| UX | `ux` | `--domain ux "animation accessibility"` |
| Typography | `typography` | `--domain typography "elegant luxury"` |
| Landing structure | `landing` | `--domain landing "hero social-proof"` |
| Web a11y | `web` | `--domain web "focus keyboard"` |
| Colors | `color` | `--domain color "fintech"` |
| Product mapping | `product` | `--domain product "saas dashboard"` |

Omit `--domain` to auto-detect from query keywords (`core.detect_domain`).

Add `--json` for machine-readable output on domain/stack searches.

### Step 4: Stack guidelines

```bash
python3 .cursor/skills/ui-ux-pro-max/scripts/search.py "<keyword>" --stack nuxtjs
```

**Stacks with data files:**

| Stack | File | Notes |
|-------|------|--------|
| `html-tailwind` | `stacks/html-tailwind.csv` | Generic Tailwind + a11y |
| `vue` | `stacks/vue.csv` | Composition API, Pinia |
| `nuxtjs` | `stacks/nuxtjs.csv` | Nuxt 3/4, SSR, Nitro |
| `nuxt-ui` | `stacks/nuxt-ui.csv` | Nuxt UI components |

**Registered in code but missing CSVs:** `react`, `nextjs`, `astro`, `svelte`, `swiftui`, `react-native`, `flutter`, `shadcn`, `jetpack-compose`.

---

## CLI reference

```bash
python3 .cursor/skills/ui-ux-pro-max/scripts/search.py "<query>" [options]
```

| Flag | Short | Description |
|------|-------|-------------|
| `--domain` | `-d` | Search domain (see table above) |
| `--stack` | `-s` | Stack-specific guidelines |
| `--max-results` | `-n` | Max results (default: 3) |
| `--design-system` | `-ds` | Generate full design system |
| `--project-name` | `-p` | Project name for design-system output |
| `--format` | `-f` | `ascii` (default) or `markdown` |
| `--persist` | | Write `design-system/<slug>/` |
| `--page` | | Page override file under `pages/` |
| `--output-dir` | `-o` | Base dir for persisted files (default: cwd) |
| `--json` | | JSON output (domain/stack search only) |

---

## Example workflow (Nuxt portfolio)

**Request:** “Build a minimal developer portfolio landing page.”

```bash
# 1. Design system
python3 .cursor/skills/ui-ux-pro-max/scripts/search.py "developer portfolio minimal professional" --design-system -p "Dev Portfolio"

# 2. UX + typography supplements
python3 .cursor/skills/ui-ux-pro-max/scripts/search.py "accessibility animation" --domain ux
python3 .cursor/skills/ui-ux-pro-max/scripts/search.py "modern clean sans" --domain typography

# 3. Nuxt implementation guidelines
python3 .cursor/skills/ui-ux-pro-max/scripts/search.py "layout seo image" --stack nuxtjs
```

Then implement using the design system + search results.

---

## Output formats

```bash
# Terminal-friendly (default)
python3 .cursor/skills/ui-ux-pro-max/scripts/search.py "fintech crypto" --design-system

# Markdown
python3 .cursor/skills/ui-ux-pro-max/scripts/search.py "fintech crypto" --design-system -f markdown
```

---

## Tips for better results

1. **Be specific** — “healthcare SaaS dashboard” beats “app”
2. **Search multiple times** — different keywords surface different rows
3. **Combine domains** — style + typography + color for nuance
4. **Always check UX** — animation, z-index, accessibility
5. **Use the right stack** — `nuxtjs` / `nuxt-ui` for this repo
6. **Iterate** — refine keywords if the first pass is weak

---

## Common rules for professional UI

### Icons and visual elements

| Rule | Do | Don't |
|------|----|----- |
| **No emoji icons** | SVG sets (Heroicons, Lucide, Simple Icons) | Emojis as UI icons |
| **Stable hover states** | Color/opacity transitions | Scale transforms that shift layout |
| **Brand logos** | Official SVG from Simple Icons | Guessed or wrong paths |
| **Icon sizing** | Fixed viewBox (24×24), e.g. `w-6 h-6` | Mixed sizes |

### Interaction and cursor

| Rule | Do | Don't |
|------|----|----- |
| **Cursor pointer** | `cursor-pointer` on clickable cards/links | Default cursor on interactive UI |
| **Hover feedback** | Color, shadow, or border change | No affordance |
| **Transitions** | `transition-colors duration-200` | Instant or >500ms |

### Light/dark contrast

| Rule | Do | Don't |
|------|----|----- |
| **Glass in light mode** | `bg-white/80` or higher | `bg-white/10` |
| **Body text light** | `#0F172A` (slate-900) | `#94A3B8` for body |
| **Muted text light** | `#475569` (slate-600) min | gray-400 body |
| **Borders light** | `border-gray-200` | `border-white/10` |

### Layout and spacing

| Rule | Do | Don't |
|------|----|----- |
| **Floating navbar** | `top-4 left-4 right-4` inset | Flush `top-0` edge-to-edge |
| **Fixed nav padding** | Pad content below nav | Content under fixed bar |
| **Max width** | Consistent `max-w-6xl` / `max-w-7xl` | Mixed containers |

---

## Pre-delivery checklist

### Visual quality

- [ ] No emojis as icons
- [ ] Consistent icon set (Heroicons/Lucide)
- [ ] Correct brand logos (Simple Icons)
- [ ] Hover states do not shift layout
- [ ] Theme tokens used directly (`bg-primary`), not unnecessary `var()` wrappers

### Interaction

- [ ] `cursor-pointer` on clickable elements
- [ ] Clear hover feedback
- [ ] Transitions 150–300ms
- [ ] Visible keyboard focus

### Light/dark mode

- [ ] Text contrast ≥ 4.5:1 in light mode
- [ ] Glass/translucent surfaces readable in light mode
- [ ] Borders visible in both modes
- [ ] Both modes tested

### Layout

- [ ] Spacing from viewport edges on floating UI
- [ ] No content hidden under fixed nav
- [ ] Responsive at 375, 768, 1024, 1440px
- [ ] No horizontal scroll on mobile

### Accessibility

- [ ] Images have `alt`
- [ ] Inputs have labels
- [ ] Color is not the only signal
- [ ] `prefers-reduced-motion` respected
