# PrimeVue Theming

## Styled Mode (default)

Three built-in presets: **Aura** (modern), **Lara** (clean), **Nora** (sharp)

```ts
import Aura from '@primevue/themes/aura'
import Lara from '@primevue/themes/lara'
import Nora from '@primevue/themes/nora'
```

## Design Tokens

PrimeVue uses CSS custom properties (design tokens). Override via `theme.extend`:

```ts
app.use(PrimeVue, {
  theme: {
    preset: Aura,
    extend: {
      semantic: {
        primary: {
          50: '#f0fdf4',
          100: '#dcfce7',
          // ... 200-950
          500: '#22c55e',
          // ...
        },
        colorScheme: {
          light: {
            primary: { color: '{primary.500}', hoverColor: '{primary.600}' },
            surface: { 0: '#ffffff', ground: '{surface.50}' }
          },
          dark: {
            primary: { color: '{primary.400}', hoverColor: '{primary.300}' },
            surface: { 0: '#1e1e2e', ground: '{surface.950}' }
          }
        }
      }
    }
  }
})
```

## Dark Mode

```ts
// Selector-based (recommended)
options: { darkModeSelector: '.dark' }   // add .dark to <html>
options: { darkModeSelector: '[data-theme="dark"]' }
options: { darkModeSelector: 'system' }  // follows OS preference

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

## Per-Component Theme Override

```ts
// Override a specific component's design tokens
theme: {
  preset: Aura,
  extend: {
    components: {
      button: {
        colorScheme: {
          light: { root: { background: '#ff0000' } }
        }
      }
    }
  }
}
```

## Unstyled Mode

For full Tailwind or custom CSS control:

```ts
app.use(PrimeVue, { unstyled: true })
// or per-component:
<Button :unstyled="true" :pt="{ root: 'bg-blue-500 text-white px-4 py-2 rounded' }" />
```

Docs: https://primevue.dev/unstyled | https://primevue.dev/styled
