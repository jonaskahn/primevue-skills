# PrimeVue Inputs

Use with `forms.md` when fields are managed by `@primevue/forms`. Most inputs use `v-model`, `invalid`, `disabled`, `fluid`, `size`, `variant`, and Pass Through via `pt`.

## Text Inputs And Labels

```vue
<InputText v-model="name" placeholder="Name" :invalid="!!errors.name" />
<Textarea v-model="bio" rows="5" autoResize />

<IconField>
  <InputIcon class="pi pi-search" />
  <InputText v-model="query" placeholder="Search" />
</IconField>

<FloatLabel>
  <InputText id="email" v-model="email" />
  <label for="email">Email</label>
</FloatLabel>

<IftaLabel>
  <InputText id="company" v-model="company" />
  <label for="company">Company</label>
</IftaLabel>
```

Use `Label` or native `<label for="id">` for accessible labels. `Fluid` makes descendant form controls full width.

## Selects

```vue
<Select v-model="city" :options="cities" optionLabel="name" optionValue="code" filter showClear />

<MultiSelect v-model="selectedCities" :options="cities" optionLabel="name" display="chip" filter :maxSelectedLabels="3" />

<Listbox v-model="city" :options="cities" optionLabel="name" />

<CascadeSelect v-model="selected" :options="countries" optionLabel="cname" optionGroupLabel="name"
  :optionGroupChildren="['states', 'cities']" />
```

Common props: `options`, `optionLabel`, `optionValue`, `optionDisabled`, `optionGroupLabel`, `optionGroupChildren`, `placeholder`, `filter`, `filterPlaceholder`, `showClear`, `loading`, `virtualScrollerOptions`.

## AutoComplete

```vue
<script setup>
const value = ref(null)
const suggestions = ref([])

async function search({ query }) {
  suggestions.value = await fetchUsers(query)
}
</script>

<template>
  <AutoComplete v-model="value" :suggestions="suggestions" optionLabel="name" @complete="search" forceSelection />
</template>
```

Use `multiple` for chip-like multi selection. Use `dropdown` when users should be able to open suggestions without typing.

## Dates And Time

```vue
<DatePicker v-model="date" dateFormat="dd/mm/yy" showIcon />
<DatePicker v-model="dateTime" showTime hourFormat="24" />
<DatePicker v-model="range" selectionMode="range" :manualInput="false" />
<DatePicker v-model="months" view="month" dateFormat="mm/yy" />
```

Common props: `minDate`, `maxDate`, `disabledDates`, `disabledDays`, `numberOfMonths`, `inline`, `showButtonBar`, `showWeek`, `timeOnly`.

## Numbers, Masks, Password, Tags, OTP

```vue
<InputNumber v-model="price" mode="currency" currency="USD" locale="en-US" />
<InputMask v-model="phone" mask="(999) 999-9999" placeholder="(999) 999-9999" />
<Password v-model="password" toggleMask :feedback="true" />
<InputTags v-model="tags" />
<InputOtp v-model="code" :length="6" integerOnly />
```

Prefer `InputNumber` over `KeyFilter` for numeric values because it validates the whole value and handles locale formatting.

## Boolean And Choice Controls

```vue
<Checkbox v-model="accepted" binary inputId="accepted" />
<label for="accepted">Accept terms</label>

<Checkbox v-model="selected" value="A" inputId="a" />
<RadioButton v-model="choice" value="A" inputId="choice-a" />
<ToggleSwitch v-model="enabled" />
<SelectButton v-model="view" :options="['List', 'Grid']" />
```

Checkbox without `binary` pushes/removes `value` in an array. Radio buttons sharing the same `v-model` form one group.

## Range, Rating, Color, Tree

```vue
<Slider v-model="amount" :min="0" :max="100" :step="5" />
<Slider v-model="range" range />
<Rating v-model="stars" :cancel="false" />
<Knob v-model="score" valueTemplate="{value}%" />
<ColorPicker v-model="color" format="hex" />
<TreeSelect v-model="selectedNode" :options="nodes" selectionMode="checkbox" placeholder="Select" />
```

Tree components expect node objects with `key`, `label` or `data`, and optional `children`.

Docs: https://primevue.dev/inputtext | https://primevue.dev/select | https://primevue.dev/datepicker | https://primevue.dev/forms
