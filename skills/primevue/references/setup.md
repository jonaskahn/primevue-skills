# PrimeVue Setup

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

const app = createApp(App)
app.use(PrimeVue, {
  theme: { preset: Aura }
})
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

## App-Wide Configuration

```ts
app.use(PrimeVue, {
  // Theme
  theme: {
    preset: Aura,           // Aura | Lara | Nora
    options: {
      prefix: 'p',          // CSS variable prefix (default: 'p')
      darkModeSelector: 'system' | '.dark' | '[data-theme="dark"]',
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
  pt: {},                   // global Pass Through
  ptOptions: { mergeProps: true }
})
```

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
