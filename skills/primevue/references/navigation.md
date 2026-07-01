# PrimeVue Navigation

## MenuItem Interface

All menu components use `MenuItem` items:

```ts
interface MenuItem {
  label?: string
  icon?: string          // 'pi pi-home'
  command?: (event: MenuItemCommandEvent) => void
  url?: string
  items?: MenuItem[]     // submenu
  separator?: boolean    // renders <hr>
  disabled?: boolean
  visible?: boolean | (() => boolean)
  to?: string | RouteLocationRaw   // vue-router
  badge?: string
  badgeClass?: string
  class?: string
  style?: object
  target?: string        // '_blank' etc.
  shortcut?: string      // display hint only
}
```

## Menu (popup or static)

```vue
<script setup>
const menu = ref()
const items = [
  { label: 'Profile', icon: 'pi pi-user', command: () => navigate('/profile') },
  { separator: true },
  { label: 'Logout', icon: 'pi pi-sign-out', command: logout }
]
</script>

<template>
  <!-- Popup mode -->
  <Button label="Options" icon="pi pi-ellipsis-v" @click="menu.toggle($event)" />
  <Menu ref="menu" :model="items" popup />

  <!-- Static mode -->
  <Menu :model="items" />
</template>
```

## Menubar (horizontal)

```vue
<Menubar :model="items">
  <template #start><img src="/logo.svg" class="h-8" /></template>
  <template #end><Button label="Login" text /></template>
</Menubar>
```

`items` can have nested `items` for dropdowns (2 levels).

## PanelMenu (vertical accordion nav)

```vue
<PanelMenu :model="items" />
```

Supports infinite nesting. Used for sidebar navigation.

## TieredMenu (nested hover menus)

```vue
<TieredMenu ref="menu" :model="items" popup />
<Button label="Menu" @click="menu.toggle($event)" />
```

## MegaMenu

```vue
<MegaMenu :model="items" orientation="horizontal" />

<!-- Items format for MegaMenu columns -->
const items = [{
  label: 'Products',
  items: [
    [{ label: 'Col 1 Header', items: [{ label: 'Item A' }] }],
    [{ label: 'Col 2 Header', items: [{ label: 'Item B' }] }]
  ]
}]
```

## ContextMenu

```vue
<script setup>
const cm = ref()
function onRightClick(event) { cm.value.show(event) }
</script>
<template>
  <div @contextmenu="onRightClick">Right-click me</div>
  <ContextMenu ref="cm" :model="items" />
</template>
```

## Breadcrumb

```vue
<Breadcrumb :home="{ icon: 'pi pi-home', to: '/' }" :model="[
  { label: 'Products', to: '/products' },
  { label: 'Laptops', to: '/products/laptops' },
  { label: 'MacBook Pro' }
]" />
```

## Steps (wizard progress)

```vue
<Steps :model="[
  { label: 'Personal' },
  { label: 'Seat' },
  { label: 'Payment' }
]" :activeStep="currentStep" />
```

## Dock

```vue
<Dock :model="dockItems" position="bottom">
  <template #icon="{ item }"><img :src="item.icon" class="w-full" /></template>
</Dock>
```

## SpeedDial

```vue
<SpeedDial :model="items" direction="up" :style="{ bottom: '2rem', right: '2rem' }" />
```

## SplitButton

```vue
<SplitButton label="Save" icon="pi pi-plus" :model="splitItems" @click="primaryAction" />
const splitItems = [
  { label: 'Save as Draft', icon: 'pi pi-file', command: saveDraft },
  { label: 'Delete', icon: 'pi pi-times', command: deleteItem }
]
```

## Toolbar

```vue
<Toolbar>
  <template #start>
    <Button icon="pi pi-plus" class="mr-2" />
    <Button icon="pi pi-minus" severity="secondary" />
  </template>
  <template #center><span class="font-bold">Title</span></template>
  <template #end><Button icon="pi pi-search" /></template>
</Toolbar>
```
