<p align="center">
  <img src="logo.png" alt="primevue-skills" width="128" />
</p>

<h1 align="center">primevue-skills</h1>

<p align="center">
  An AI agent skill for <a href="https://primevue.dev">PrimeVue v4</a> — setup, theming, components,<br/>
  forms, overlays, data tables, navigation, and Pass Through patterns for Vue 3 / Nuxt projects.
</p>

<p align="center">
  <a href="https://github.com/jonaskahn/primevue-skills/blob/main/LICENSE">
    <img src="https://img.shields.io/badge/license-MIT-10b981?style=flat-square" alt="MIT License" />
  </a>
  <a href="https://primevue.dev">
    <img src="https://img.shields.io/badge/PrimeVue-v4-10b981?style=flat-square&logo=vue.js&logoColor=white" alt="PrimeVue v4" />
  </a>
  <img src="https://img.shields.io/badge/works_with-Claude_Code-10b981?style=flat-square" alt="Claude Code" />
</p>

---

## Installation

Install with [npx skills](https://skills.sh):

```bash
npx skills add jonaskahn/primevue-skills
```

Install globally so it's available in every project:

```bash
npx skills add jonaskahn/primevue-skills -g -y
```

After installing, Claude Code and compatible agents automatically load the skill when you're working with PrimeVue components.

---

## How to Use

The skill activates automatically when context suggests PrimeVue work. You can also invoke it directly:

```
/primevue
```

Or just describe what you need — the agent loads only the reference files relevant to your task:

> "Add a DataTable with server-side pagination, sorting, and row selection"

> "Set up PrimeVue in my Nuxt 4 project with dark mode and Tailwind CSS"

> "Build a form with Zod validation using @primevue/forms"

> "Customize the Dialog component using Pass Through without touching source"

The skill loads lazily — only reference files relevant to your current work are pulled into context. This keeps the agent fast and focused.

---

## What's Included

| Reference | Covers |
|---|---|
| `SKILL.md` | Entry point — quick start, conventions, when to use each file |
| `references/setup.md` | Vite + Nuxt install, auto-import, app config, icons (`@primeicons/vue`) |
| `references/theming.md` | Aura/Lara/Nora presets, design tokens, dark mode, CSS layer for Tailwind |
| `references/components.md` | Button, Select, DatePicker, Checkbox, Tabs, Accordion, Card, Skeleton, etc. |
| `references/overlay.md` | Dialog, Drawer, Toast, ConfirmDialog, DynamicDialog — including service setup |
| `references/data.md` | DataTable (sort, filter, paginate, lazy, edit), TreeTable, DataView, Paginator |
| `references/forms.md` | `@primevue/forms` — Form/FormField, Zod/Yup/Valibot resolvers, validation |
| `references/passthrough.md` | Pass Through API, global PT config, `usePassThrough`, dynamic PT |
| `references/navigation.md` | Menu, Menubar, MegaMenu, PanelMenu, Breadcrumb, Toolbar, SpeedDial |

---

## How to Improve

### Edit an existing reference

Each file in `skills/primevue/references/` covers one topic. To fix, extend, or update:

1. Fork this repo
2. Edit the relevant `.md` file
3. Keep content dense and practical — this is consumed by an AI agent, not a human reader
4. Open a pull request

### Add a new reference file

1. Create `skills/primevue/references/<topic>.md`
2. Add a checkbox entry under `## Loading Files` in `skills/primevue/SKILL.md`
3. Add a one-line description under `## Available Guidance` in `skills/primevue/SKILL.md`

### Content style guide

- Start with the most common pattern, not the simplest case
- Include at least one complete, runnable code example per concept
- Note gotchas inline — don't separate them into a warnings section
- No introductory sentences, no marketing language — just the technical substance

### Reporting issues

If the skill gives wrong, outdated, or missing guidance, open an issue describing:
- What you asked the agent to do
- What the skill produced
- What the correct answer should have been (link to PrimeVue docs if relevant)

---

## License

MIT © [jonaskahn](https://github.com/jonaskahn)
