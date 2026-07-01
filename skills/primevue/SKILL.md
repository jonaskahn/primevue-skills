---
name: primevue
description: Use when building UI with PrimeVue components — provides setup, theming, component APIs, forms, DataTable, overlays, and Pass Through patterns for Vue 3 / Nuxt projects
license: MIT
---

# PrimeVue

Comprehensive reference for PrimeVue v4 component library in Vue 3 and Nuxt projects.

**Docs:** https://primevue.dev | **MCP server:** https://primevue.dev/mcp | **LLMs.txt:** https://primevue.dev/llms

## When to Use

- Adding or configuring PrimeVue components (`Button`, `DataTable`, `Select`, `Dialog`, etc.)
- Setting up PrimeVue in a Vite or Nuxt project
- Customizing themes (styled mode / unstyled mode / Pass Through)
- Building forms with `@primevue/forms`
- Using `@primeicons/vue` icons

## Available Guidance

- **[references/setup.md](references/setup.md)** — Installation, Vite config, Nuxt module, auto-import, app-wide config options
- **[references/theming.md](references/theming.md)** — Styled mode, Aura/Lara/Nora presets, design tokens, dark mode, CSS layer override
- **[references/components.md](references/components.md)** — Common component APIs: Button, Select, MultiSelect, DatePicker, InputText, Textarea, Checkbox, RadioButton, ToggleSwitch, Slider, Rating, Knob
- **[references/overlay.md](references/overlay.md)** — Dialog, Drawer, Popover, ConfirmDialog, Toast, DynamicDialog, useConfirm/useToast composables
- **[references/data.md](references/data.md)** — DataTable (sort, filter, pagination, row selection, virtual scroll), TreeTable, DataView, Paginator
- **[references/forms.md](references/forms.md)** — `@primevue/forms` Form/FormField, resolvers (Zod, Yup, Valibot), validation, submission
- **[references/passthrough.md](references/passthrough.md)** — Pass Through API, global PT, component-level PT, usePassThrough utility
- **[references/navigation.md](references/navigation.md)** — Menu, Menubar, MegaMenu, PanelMenu, TieredMenu, Breadcrumb, TabMenu, Steps, Dock

## Loading Files

**Load only what's relevant to your current task:**

- [ ] [references/setup.md](references/setup.md) — if installing PrimeVue or editing config
- [ ] [references/theming.md](references/theming.md) — if customizing theme, colors, dark mode
- [ ] [references/components.md](references/components.md) — if using form inputs or basic UI components
- [ ] [references/overlay.md](references/overlay.md) — if using Dialog, Drawer, Toast, or confirmation
- [ ] [references/data.md](references/data.md) — if using DataTable, TreeTable, or DataView
- [ ] [references/forms.md](references/forms.md) — if using `@primevue/forms` with validation
- [ ] [references/passthrough.md](references/passthrough.md) — if customizing internal component DOM/classes
- [ ] [references/navigation.md](references/navigation.md) — if building menus or navigation

**DO NOT load all files at once.** Load only what's relevant.

## Quick Start

```ts
// main.ts (Vite)
import { createApp } from 'vue'
import PrimeVue from 'primevue/config'
import Aura from '@primevue/themes/aura'
import Button from 'primevue/button'
import 'primeicons/primeicons.css'

const app = createApp(App)
app.use(PrimeVue, {
  theme: {
    preset: Aura,
    options: { darkModeSelector: '.dark' }
  }
})
app.component('Button', Button)
app.mount('#app')
```

```vue
<!-- Basic usage -->
<Button label="Save" icon="pi pi-check" @click="save" />
<Select v-model="selected" :options="items" optionLabel="name" placeholder="Pick one" />
<DataTable :value="rows" paginator :rows="10">
  <Column field="name" header="Name" sortable />
  <Column field="status" header="Status" />
</DataTable>
```

## Key Conventions

- Import components from `primevue/<component-name>` (lowercase, no spaces)
- Icons via `pi pi-<name>` class string or `@primeicons/vue` standalone components
- All components support `pt` prop for Pass Through customization
- `severity` prop on many components: `primary` | `secondary` | `success` | `info` | `warn` | `danger` | `contrast`
- `size` prop: `small` | `large` (default is medium)
- v-model binding follows standard Vue patterns; use `modelValue` + `update:modelValue` for manual wiring
