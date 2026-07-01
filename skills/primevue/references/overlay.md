# PrimeVue Overlays

## Dialog

```vue
<script setup>
const visible = ref(false)
</script>

<template>
  <Button label="Open" @click="visible = true" />
  <Dialog v-model:visible="visible" header="Edit Profile" :style="{ width: '450px' }" modal>
    <p>Dialog content here</p>
    <template #footer>
      <Button label="Cancel" severity="secondary" @click="visible = false" />
      <Button label="Save" @click="save" />
    </template>
  </Dialog>
</template>
```

Props: `header`, `modal` (default true), `dismissableMask`, `closable`, `maximizable`, `position` (`center`|`top`|`bottom`|`left`|`right`|`topleft`|`topright`|`bottomleft`|`bottomright`), `breakpoints`, `draggable`, `resizable`, `appendTo`

## Drawer (Sidebar)

```vue
<Drawer v-model:visible="visible" header="Navigation" position="left">
  <nav><!-- menu items --></nav>
</Drawer>
```

Props: `position` (`left`|`right`|`top`|`bottom`), `modal`, `dismissable`, `blockScroll`, `baseZIndex`, `appendTo`

## Popover

```vue
<script setup>
const op = ref()
</script>

<template>
  <Button label="Toggle" @click="op.toggle($event)" />
  <Popover ref="op">
    <p>Popover content</p>
  </Popover>
</template>
```

Methods: `toggle(event)`, `show(event, target?)`, `hide()`

## Toast

```vue
<script setup>
import { useToast } from 'primevue/usetoast'
const toast = useToast()

function show() {
  toast.add({ severity: 'success', summary: 'Done', detail: 'Saved successfully', life: 3000 })
}
</script>

<template>
  <!-- Add once at app root -->
  <Toast />
  <Button label="Save" @click="show" />
</template>
```

`toast.add()` options: `severity` (`success`|`info`|`warn`|`error`|`secondary`|`contrast`), `summary`, `detail`, `life` (ms), `closable`, `group`, `contentComponent`

`toast.removeAllGroups()`, `toast.removeGroup(group)`

## ConfirmDialog / ConfirmPopup

```vue
<script setup>
import { useConfirm } from 'primevue/useconfirm'
const confirm = useConfirm()

function deleteItem() {
  confirm.require({
    message: 'Are you sure?',
    header: 'Danger Zone',
    icon: 'pi pi-exclamation-triangle',
    rejectProps: { label: 'Cancel', severity: 'secondary', outlined: true },
    acceptProps: { label: 'Delete', severity: 'danger' },
    accept: () => doDelete(),
    reject: () => {}
  })
}
</script>

<template>
  <ConfirmDialog />
  <Button label="Delete" severity="danger" @click="deleteItem" />
</template>
```

For inline popup (relative to element): use `<ConfirmPopup />` + `confirm.require({ target: $event.currentTarget, ... })`

## Dynamic Dialog

```vue
<script setup>
import { useDialog } from 'primevue/usedialog'
import MyFormComponent from './MyFormComponent.vue'

const dialog = useDialog()

function openForm() {
  dialog.open(MyFormComponent, {
    props: { header: 'New Record', modal: true, style: { width: '50vw' } },
    data: { prefilledName: 'John' },
    onClose: (options) => {
      if (options?.data) console.log('Form result:', options.data)
    }
  })
}
</script>

<template>
  <!-- Add once at app root -->
  <DynamicDialog />
</template>
```

Inside the dynamic component, inject `dialogRef` to access data and close:

```vue
<script setup>
import { inject } from 'vue'
const dialogRef = inject('dialogRef')
const data = dialogRef.value.data  // passed data

function submit() {
  dialogRef.value.close({ saved: true })
}
</script>
```

## Service Registration (required for Toast, ConfirmDialog, DynamicDialog)

```ts
// main.ts
import ToastService from 'primevue/toastservice'
import ConfirmationService from 'primevue/confirmationservice'
import DialogService from 'primevue/dialogservice'

app.use(ToastService)
app.use(ConfirmationService)
app.use(DialogService)
```

With Nuxt module, services are auto-registered.
