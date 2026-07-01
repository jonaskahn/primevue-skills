# PrimeVue Buttons And Status

## Button

```vue
<Button label="Save" icon="pi pi-check" @click="save" />
<Button label="Delete" severity="danger" outlined />
<Button icon="pi pi-search" rounded aria-label="Search" />
<Button label="Loading" :loading="pending" loadingIcon="pi pi-spinner pi-spin" />
```

Common props: `label`, `icon`, `iconPos`, `severity`, `outlined`, `text`, `raised`, `rounded`, `size`, `loading`, `badge`, `badgeSeverity`, `disabled`, `link`, `as`, `asChild`.

## SplitButton And ToggleButton

```vue
<SplitButton label="Save" icon="pi pi-save" :model="items" @click="save" />
<ToggleButton v-model="checked" onLabel="Enabled" offLabel="Disabled" />
```

`SplitButton` menu items follow the `MenuItem` shape in `navigation.md`.

## Tags, Badges, Chips

```vue
<Tag value="Active" severity="success" rounded />
<Badge value="5" severity="danger" />
<OverlayBadge value="2"><i class="pi pi-bell" /></OverlayBadge>
<Chip label="Jane Doe" icon="pi pi-user" removable @remove="remove" />
```

Use `Tag` for semantic status text, `Badge` for compact counts, and `Chip` for entities or removable selections.

## Message

```vue
<Message severity="info">Profile updated.</Message>
<Message severity="error" icon="pi pi-times-circle" closable>Could not save.</Message>
```

Use inline `Message` near the field or section that needs feedback. Use `Toast` for global transient feedback.

## Toast

```vue
<script setup>
import { useToast } from 'primevue/usetoast'

const toast = useToast()
toast.add({ severity: 'success', summary: 'Saved', detail: 'Changes persisted', life: 3000 })
</script>

<template>
  <Toast />
</template>
```

Requires `ToastService` in manual app setup. `severity` values commonly include `success`, `info`, `warn`, `error`, `secondary`, and `contrast`.

## Progress And Metrics

```vue
<ProgressBar :value="75" />
<ProgressBar mode="indeterminate" />
<ProgressSpinner strokeWidth="4" animationDuration=".5s" />
<MeterGroup :value="[{ label: 'Used', value: 64, color: '#10b981' }]" />
```

`ProgressBar` is for determinate or unknown progress. `ProgressSpinner` is for local loading. `MeterGroup` is for scalar measurements within a known range.

Docs: https://primevue.dev/button | https://primevue.dev/splitbutton | https://primevue.dev/message | https://primevue.dev/toast
