# PrimeVue Setup And Configuration

## Vite Installation

```bash
npm install primevue @primevue/themes primeicons
# or
pnpm add primevue @primevue/themes primeicons
```

```ts
// main.ts
import { createApp } from 'vue'
import PrimeVue from 'primevue/config'
import Aura from '@primevue/themes/aura'
import 'primeicons/primeicons.css'

const app = createApp(App)
app.use(PrimeVue, {
  theme: { preset: Aura }
})
```

Register only the components you use when not using auto-import:

```ts
import Button from 'primevue/button'
import Toast from 'primevue/toast'

app.component('Button', Button)
app.component('Toast', Toast)
```

## Nuxt Module

```bash
pnpm add -D @primevue/nuxt-module
```

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  modules: ['@primevue/nuxt-module'],
  primevue: {
    autoImport: true,
    options: {
      theme: {
        preset: Aura,
        options: { darkModeSelector: '.dark' }
      }
    }
  }
})
```

With Nuxt module, all PrimeVue components auto-import — no need to register manually.

Nuxt module options:

```ts
primevue: {
  autoImport: true,
  components: { include: ['Button', 'DataTable'], exclude: ['Editor', 'Chart'] },
  directives: { include: ['Ripple', 'Tooltip'] },
  composables: { include: ['useToast', 'useConfirm'] },
  importTheme: { from: '~/primevue-theme.ts' },
  importPT: { from: '~/primevue-pt.ts' },
  options: { ripple: true }
}
```

Provide a PrimeUI license key through public runtime config or `NUXT_PUBLIC_PRIMEUI_LICENSE` when your PrimeVue version requires it.

## Auto Import (Vite)

```ts
// vite.config.ts
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import Components from 'unplugin-vue-components/vite'
import { PrimeVueResolver } from '@primevue/auto-import-resolver'

export default defineConfig({
  plugins: [
    vue(),
    Components({ resolvers: [PrimeVueResolver()] })
  ]
})
```

## Laravel

Install PrimeVue with npm/pnpm, configure it in your Vue app bootstrap file, then register components or use auto-import just like Vite. Laravel + Inertia projects usually place the setup in `resources/js/app.ts` or `resources/js/app.js`.

```ts
createInertiaApp({
  setup({ el, App, props, plugin }) {
    createApp({ render: () => h(App, props) })
      .use(plugin)
      .use(PrimeVue, { theme: { preset: Aura } })
      .mount(el)
  }
})
```

## CDN

Use CDN only for no-build pages or demos. Include Vue, PrimeVue, a theme preset, and PrimeIcons from the same major version line.

```html
<script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>
<script src="https://unpkg.com/primevue/umd/primevue.min.js"></script>
<script src="https://unpkg.com/@primevue/themes/umd/aura.min.js"></script>
<link rel="stylesheet" href="https://unpkg.com/primeicons/primeicons.css">
```

## App-Wide Configuration

```ts
app.use(PrimeVue, {
  // Theme
  theme: {
    preset: Aura,           // Aura | Lara | Nora
    options: {
      prefix: 'p',          // CSS variable prefix (default: 'p')
      darkModeSelector: '.dark', // or 'system', false, '[data-theme="dark"]'
      cssLayer: false       // wrap in @layer primevue { } for Tailwind compat
    }
  },

  // Locale (dates, aria labels)
  locale: {
    firstDayOfWeek: 1,
    dateFormat: 'dd/mm/yy',
    accept: 'Yes',
    reject: 'No',
    // ... full locale object at https://primevue.dev/configuration
  },

  // Global component options
  ripple: true,             // enable ripple effect globally
  inputVariant: 'outlined', // 'outlined' | 'filled'
  unstyled: false,          // true = unstyled mode
  zIndex: {
    modal: 1100,
    overlay: 1000,
    menu: 1000,
    tooltip: 1100
  },
  pt: {},                   // global Pass Through
  ptOptions: { mergeProps: true }
})
```

## Services

Toast, confirmations, and dynamic dialogs require app services in Vite/manual setup:

```ts
import ToastService from 'primevue/toastservice'
import ConfirmationService from 'primevue/confirmationservice'
import DialogService from 'primevue/dialogservice'

app.use(ToastService)
app.use(ConfirmationService)
app.use(DialogService)
```

Nuxt module setups generally auto-register these composables/services when included.

## Icons

```bash
pnpm add @primeicons/vue   # standalone Vue icon components
pnpm add primeicons        # CSS icon classes only
```

```vue
<!-- CSS class approach (always works) -->
<i class="pi pi-check" />
<Button icon="pi pi-save" label="Save" />

<!-- Standalone component approach (@primeicons/vue) -->
<script setup>
import { Check } from '@primeicons/vue'
</script>
<template>
  <Check />
  <Button :icon="Check" label="Save" />
</template>
```

Browse icons: https://primevue.dev/icons

## Locale

Locale is reactive through PrimeVue configuration. Use it for date labels, filter labels, upload text, and aria strings.

```ts
app.use(PrimeVue, {
  locale: {
    firstDayOfWeek: 1,
    dateFormat: 'dd/mm/yy',
    accept: 'Yes',
    reject: 'No',
    aria: {
      close: 'Close',
      next: 'Next',
      previous: 'Previous'
    }
  }
})
```

Docs: https://primevue.dev/configuration | https://primevue.dev/vite | https://primevue.dev/nuxt | https://primevue.dev/autoimport
