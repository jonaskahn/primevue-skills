# PrimeVue Theming

## Styled Mode (default)

Built-in presets: **Aura** (PrimeTek default), **Material**, **Lara** (Bootstrap-inspired), **Nora** (enterprise-inspired). Some newer PrimeVue releases publish presets under `@primeuix/themes`; older v4 installs commonly use `@primevue/themes`. Match the import path to the installed package.

```ts
import Aura from '@primevue/themes/aura'
import Material from '@primevue/themes/material'
import Lara from '@primevue/themes/lara'
import Nora from '@primevue/themes/nora'
```

For PrimeVue versions using PrimeUIX packages:

```ts
import Aura from '@primeuix/themes/aura'
```

## Design Tokens

PrimeVue themes are made of base styles plus design token presets. Prefer `definePreset` or preset tokens over CSS overrides. Use primitive tokens for raw palettes, semantic tokens for app-level meaning, and component tokens only for targeted component adjustments.

```ts
import { definePreset } from '@primevue/themes'
import Aura from '@primevue/themes/aura'

const MyPreset = definePreset(Aura, {
  semantic: {
    primary: {
      50: '#f0fdf4',
      100: '#dcfce7',
      500: '#22c55e',
      950: '#052e16'
    },
    colorScheme: {
      light: {
        primary: { color: '{primary.500}', hoverColor: '{primary.600}' }
      },
      dark: {
        primary: { color: '{primary.400}', hoverColor: '{primary.300}' }
      }
    }
  }
})

app.use(PrimeVue, {
  theme: { preset: MyPreset }
})
```

## Dark Mode

```ts
// Selector-based (recommended)
options: { darkModeSelector: '.dark' }   // add .dark to <html>
options: { darkModeSelector: '[data-theme="dark"]' }
options: { darkModeSelector: 'system' }  // follows OS preference
options: { darkModeSelector: false }     // disable dark mode generation

// Toggle in component
const isDark = useDark()  // VueUse
// or
document.documentElement.classList.toggle('dark')
```

## CSS Layer (Tailwind Integration)

Wrap PrimeVue styles in a cascade layer so Tailwind utilities can override:

```ts
options: { cssLayer: { name: 'primevue', order: 'tailwind-base, primevue, tailwind-utilities' } }
```

```css
/* tailwind.css */
@layer tailwind-base { @tailwind base; }
@layer tailwind-utilities { @tailwind utilities; }
```

With Tailwind v4, install `tailwindcss-primeui` and import it next to Tailwind:

```css
@import "tailwindcss";
@import "tailwindcss-primeui";
```

With Tailwind v3, add `tailwindcss-primeui` to `plugins` in `tailwind.config.js`.

PrimeUI utilities include `bg-primary`, `text-primary`, `bg-highlight`, `text-muted-color`, `border-surface`, `rounded-border`, `surface-0` through `surface-950`, and `primary-50` through `primary-950`.

## Per-Component Theme Override

```ts
const MyPreset = definePreset(Aura, {
  components: {
    button: {
      colorScheme: {
        light: {
          root: { primary: { background: '#ff0000' } }
        }
      }
    }
  }
})
```

For one component instance, prefer scoped tokens with the `dt` prop when available instead of global theme changes:

```vue
<Button label="Danger" :dt="{ root: { primary: { background: '#dc2626' } } }" />
```

## Unstyled Mode

For full Tailwind or custom CSS control:

```ts
app.use(PrimeVue, { unstyled: true })
// or per-component:
<Button :unstyled="true" :pt="{ root: 'bg-blue-500 text-white px-4 py-2 rounded' }" />
```

## Runtime Theme Utilities

Use runtime utilities for user-selected theme changes instead of recreating the Vue app.

```ts
import { updatePreset, updatePrimaryPalette, updateSurfacePalette, usePreset } from '@primevue/themes'

updatePrimaryPalette('indigo')
updateSurfacePalette('zinc')
updatePreset({ semantic: { focusRing: { width: '2px', color: '{primary.color}' } } })
usePreset(MyOtherPreset)
```

Useful helpers: `$dt('primary.color')` returns token metadata, `palette('#10b981')` generates 50-950 shades.

## Base Font Size

PrimeVue sizes components in `rem`. Newer presets assume a 16px root font size. If migrating an older 14px application, use the compat preset first where available, then migrate the app to a 16px root.

Docs: https://primevue.dev/styled | https://primevue.dev/unstyled | https://primevue.dev/tailwind
