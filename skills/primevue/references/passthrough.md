# PrimeVue Pass Through (PT)

Pass Through lets you access and override internal DOM elements/classes of PrimeVue components without forking them.

## Per-Component PT

```vue
<!-- Override internal class on a specific instance -->
<Button label="Custom" :pt="{
  root: { class: 'bg-indigo-500 hover:bg-indigo-600 border-0' },
  label: { class: 'font-bold text-lg' },
  icon: { class: 'mr-2' }
}" />

<!-- With dynamic class -->
<DataTable :pt="{
  header: { class: 'bg-gray-50 border-b' },
  thead: { class: 'sticky top-0' },
  tbody: { class: 'divide-y' }
}" />
```

## Finding PT Keys

Each component's doc page lists available PT section names. Common patterns:
- `root` — the outermost element
- `label`, `icon`, `badge` — named sub-elements
- `header`, `content`, `footer` — structural sections
- `item`, `itemContent`, `itemLabel` — list/menu items

## Global PT

Apply to all instances of a component type:

```ts
app.use(PrimeVue, {
  pt: {
    button: {
      root: { class: 'font-semibold' }
    },
    datatable: {
      header: { class: 'bg-surface-50' }
    }
  },
  ptOptions: {
    mergeProps: true  // merge with component-level pt instead of replacing
  }
})
```

## `usePassThrough` Utility

Merge or extend a preset's PT without replacing it entirely:

```ts
import { usePassThrough } from 'primevue/passthrough'
import Aura from '@primevue/themes/aura'

const CustomAura = usePassThrough(
  Aura,
  {
    button: {
      root: { class: 'font-bold uppercase tracking-wider' }
    }
  },
  { mergeProps: true, mergeSections: true }
)

app.use(PrimeVue, { theme: { preset: CustomAura } })
```

## PT with Functions (dynamic)

```vue
<DataTable :pt="{
  bodyrow: ({ context }) => ({
    class: context.selected ? 'bg-primary-50' : ''
  })
}" />
```

Context variables available vary per component — check the component docs.

## PT + Tailwind CSS (Unstyled)

For full Tailwind control with unstyled mode:

```vue
<Button unstyled :pt="{
  root: { class: 'inline-flex items-center gap-2 px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition-colors cursor-pointer border-0' },
  label: { class: 'font-medium text-sm' }
}" />
```

Or define reusable PT objects:

```ts
// pt/button.ts
export const buttonPT = {
  root: { class: 'inline-flex items-center gap-2 px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700' },
  label: { class: 'font-medium text-sm' }
}
```

```vue
<Button :pt="buttonPT" label="Click" />
```

Docs: https://primevue.dev/passthrough
