# PrimeVue Migration

Use this file when upgrading PrimeVue or resolving examples from a different major version. Always confirm installed versions in `package.json` before editing code.

## Checklist

- Check `primevue`, `@primevue/themes` or `@primeuix/themes`, `@primevue/nuxt-module`, `@primevue/forms`, `primeicons`, and `@primeicons/vue` versions.
- Check whether the project uses styled mode, unstyled mode, custom Pass Through, Tailwind integration, or a custom preset.
- Search for renamed components, legacy imports, service setup, and old CSS imports before changing files.
- Fetch the exact docs page with `.md` for uncommon migration details: `https://primevue.dev/migration/v4.md` or `https://primevue.dev/migration/v5.md`.

## Common Version-Sensitive Areas

| Area | What to verify |
|---|---|
| Theme package | Some versions use `@primevue/themes`; newer docs may use `@primeuix/themes`. Do not switch package names unless upgrading dependencies. |
| Theme imports | Aura/Lara/Nora/Material paths differ by package and version. |
| Root font size | Newer presets assume 16px; compat presets may exist for older 14px layouts. |
| Component names | `Dropdown` became `Select` in modern APIs; `Calendar` became `DatePicker`; `Sidebar` may be replaced by `Drawer` while aliases can exist. |
| Tabs/Stepper APIs | Modern primitive APIs use `Tabs`, `TabList`, `TabPanels`, `Stepper`, `StepList`, `StepPanels`; older APIs may differ. |
| Icons | CSS `primeicons` and component `@primeicons/vue` are separate options. |
| Forms | `@primevue/forms` is an add-on and may not be present in older apps. |
| Nuxt module | Auto-import include/exclude options and theme import options may vary by module version. |
| Tailwind | Tailwind v4 uses CSS imports; Tailwind v3 uses JS plugin config. |

## Safe Upgrade Workflow

1. Inspect `package.json` and lockfile to identify the installed major versions.
2. Run the existing test/build command before edits if feasible.
3. Update imports and component names in small batches.
4. Update theme package/config only after confirming the target major version.
5. Run typecheck/build and manually inspect overlay-heavy pages when possible.

## Legacy Rename Hints

```ts
// Older APIs often found in v3/v4 codebases
import Dropdown from 'primevue/dropdown'
import Calendar from 'primevue/calendar'
import Sidebar from 'primevue/sidebar'

// Modern docs commonly show
import Select from 'primevue/select'
import DatePicker from 'primevue/datepicker'
import Drawer from 'primevue/drawer'
```

Do not rename automatically if the installed version still expects the older component or if the project intentionally keeps compatibility aliases.

Docs: https://primevue.dev/migration/v4 | https://primevue.dev/migration/v5
