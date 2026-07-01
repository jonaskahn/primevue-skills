# PrimeVue Accessibility, RTL, And Locale

PrimeVue components include accessibility behavior, but implementation details still matter: labels, keyboard flow, focus targets, meaningful text, and localized aria strings must match the app.

## Labels And Descriptions

```vue
<label for="email">Email</label>
<InputText id="email" v-model="email" :invalid="!!error" aria-describedby="email-error" />
<Message v-if="error" id="email-error" severity="error">{{ error }}</Message>

<Button icon="pi pi-search" aria-label="Search" />
```

Icon-only buttons need `aria-label`. Inputs need visible labels or an equivalent accessible name. Error/help text should be connected with `aria-describedby` when possible.

## Forms

Use the `invalid` prop on inputs and render nearby `Message` components for errors. With `@primevue/forms`, expose field state from `FormField` and keep the `name` prop aligned with the schema path.

```vue
<FormField name="email" v-slot="{ invalid, errorMessage }">
  <label for="email">Email</label>
  <InputText id="email" name="email" :invalid="invalid" aria-describedby="email-error" />
  <Message v-if="invalid" id="email-error" severity="error">{{ errorMessage }}</Message>
</FormField>
```

## Overlays And Focus

Use `Dialog modal` for blocking flows. Confirm the close button has accessible text, initial focus lands on a useful control, and keyboard users can close or complete the overlay.

```vue
<Dialog v-model:visible="visible" modal header="Edit profile" :dismissableMask="false">
  <InputText autofocus />
</Dialog>
```

For custom overlays, add `FocusTrap` and restore focus to the trigger on close.

## Tables And Lists

Use clear column headers, `dataKey` for stable row identity, and visible focus styles. For selectable DataTables, include selection columns and do not rely on color alone.

```vue
<DataTable :value="rows" dataKey="id" v-model:selection="selected">
  <Column selectionMode="multiple" headerStyle="width: 3rem" />
  <Column field="name" header="Name" sortable />
</DataTable>
```

## Keyboard And Pointer

Do not replace native buttons/links with `div` click handlers. If a custom element must be interactive, add `role`, `tabindex`, keyboard handlers, and visible focus styles; prefer `Button` or `router-link` instead.

## Locale Aria Text

PrimeVue locale controls component text such as `aria.close`, pagination labels, filter labels, file upload labels, and date picker names.

```ts
app.use(PrimeVue, {
  locale: {
    aria: {
      close: 'Close',
      next: 'Next',
      previous: 'Previous',
      pageLabel: 'Page {page}',
      firstPageLabel: 'First Page',
      rowsPerPageLabel: 'Rows per page'
    }
  }
})
```

## RTL

Set `dir="rtl"` on the document or relevant container when building right-to-left UI. Verify overlay positions, icons, paddings, menu nesting, carousel controls, and text alignment manually.

```html
<html dir="rtl">
```

## Animations

Avoid making motion required for understanding the interface. Respect app-level reduced-motion policies when adding custom animation classes.

Docs: https://primevue.dev/guides/accessibility | https://primevue.dev/guides/rtl | https://primevue.dev/configuration
