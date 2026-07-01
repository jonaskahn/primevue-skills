# PrimeVue Directives And Misc

## Ripple

Enable globally, then add `v-ripple` where supported or on custom clickable elements.

```ts
app.use(PrimeVue, { ripple: true })
app.directive('ripple', Ripple)
```

```vue
<Button label="Save" />
<div v-ripple class="relative overflow-hidden cursor-pointer">Custom action</div>
```

## Tooltip

```ts
app.directive('tooltip', Tooltip)
```

```vue
<Button v-tooltip.top="'Save changes'" icon="pi pi-save" aria-label="Save" />
<InputText v-tooltip.focus="{ value: 'Enter your email', showDelay: 300 }" />
```

Tooltip is advisory only; do not put required form instructions only in tooltips.

## StyleClass

```vue
<Button v-styleclass="{
  selector: '#panel',
  enterFromClass: 'hidden',
  enterActiveClass: 'animate-slidedown',
  leaveActiveClass: 'animate-slideup',
  leaveToClass: 'hidden'
}" label="Toggle" />
<div id="panel" class="hidden">Content</div>
```

Use for declarative class toggles and enter/leave animations without component state.

## AnimateOnScroll

```vue
<div v-animateonscroll="{ enterClass: 'animate-fadein', leaveClass: 'animate-fadeout' }">
  Revealed on scroll
</div>
```

Pairs well with Tailwind PrimeUI animation utilities from `theming.md`.

## FocusTrap

```vue
<div v-focustrap>
  <InputText autofocus />
  <Button label="Save" />
</div>
```

Use when building custom overlays or drawers. Built-in modal `Dialog` already manages focus.

## KeyFilter And Mask

```vue
<InputText v-keyfilter.int />
<InputText v-keyfilter="/^[a-z0-9_]+$/i" />
<InputText v-mask="'99/99/9999'" />
```

Prefer higher-level components (`InputNumber`, `InputMask`) for form validation and formatting when available.

## BlockUI And DeferredContent

```vue
<BlockUI :blocked="saving">
  <Panel header="Settings">...</Panel>
</BlockUI>

<DeferredContent @load="loadHeavyContent">
  <Chart :data="data" />
</DeferredContent>
```

`BlockUI` prevents interaction during pending operations. `DeferredContent` delays rendering until content enters the viewport.

## Inplace

```vue
<Inplace>
  <template #display>{{ value || 'Click to edit' }}</template>
  <template #content><InputText v-model="value" autofocus /></template>
</Inplace>
```

## Terminal

```vue
<Terminal welcomeMessage="Welcome" prompt="app $" @command="handleCommand" />
```

Use for command-driven demos/admin tools. Treat command input as untrusted.

Docs: https://primevue.dev/ripple | https://primevue.dev/tooltip | https://primevue.dev/styleclass | https://primevue.dev/animateonscroll
