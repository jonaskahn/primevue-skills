# PrimeVue Components

Common form input and UI components.

## Button

```vue
<Button label="Submit" icon="pi pi-check" @click="fn" />
<Button label="Delete" severity="danger" outlined />
<Button label="Loading" :loading="isLoading" loadingIcon="pi pi-spinner pi-spin" />
<Button icon="pi pi-search" rounded aria-label="Search" />

<!-- SplitButton -->
<SplitButton label="Save" :model="menuItems" @click="save" />
```

Props: `label`, `icon`, `iconPos` (`left`|`right`|`top`|`bottom`), `severity`, `outlined`, `text`, `raised`, `rounded`, `size`, `loading`, `loadingIcon`, `badge`, `badgeSeverity`, `disabled`, `link`

## InputText / Textarea

```vue
<InputText v-model="value" placeholder="Type here" />
<InputText v-model="value" :invalid="!!error" />
<Textarea v-model="text" rows="5" autoResize />
<FloatLabel><InputText id="name" v-model="value" /><label for="name">Name</label></FloatLabel>
<IconField><InputIcon class="pi pi-search" /><InputText v-model="q" /></IconField>
```

## Select (Dropdown)

```vue
<Select v-model="selected" :options="cities" optionLabel="name" optionValue="code" placeholder="Select" />
<Select v-model="val" :options="items" filter showClear />

<!-- Custom option template -->
<Select v-model="val" :options="items" optionLabel="name">
  <template #option="{ option }">
    <div class="flex items-center gap-2">
      <img :src="option.flag" class="w-6" />
      <span>{{ option.name }}</span>
    </div>
  </template>
</Select>
```

Props: `options`, `optionLabel`, `optionValue`, `optionDisabled`, `optionGroupLabel`, `optionGroupChildren`, `placeholder`, `filter`, `filterPlaceholder`, `showClear`, `editable`, `loading`, `virtualScrollerOptions`

## MultiSelect

```vue
<MultiSelect v-model="selected" :options="items" optionLabel="name" placeholder="Select items" :maxSelectedLabels="3" />
<MultiSelect v-model="selected" :options="items" optionLabel="name" display="chip" filter />
```

Props: same as Select plus `display` (`comma`|`chip`), `selectionLimit`, `maxSelectedLabels`, `selectedItemsLabel`

## Checkbox / RadioButton / ToggleSwitch

```vue
<Checkbox v-model="checked" :binary="true" />
<Checkbox v-model="selectedFruits" value="Apple" inputId="apple" />
<label for="apple">Apple</label>

<RadioButton v-model="pizza" value="Margherita" inputId="m" />
<label for="m">Margherita</label>

<ToggleSwitch v-model="active" />
```

## DatePicker

```vue
<DatePicker v-model="date" dateFormat="dd/mm/yy" />
<DatePicker v-model="date" showTime hourFormat="24" />
<DatePicker v-model="range" selectionMode="range" :manualInput="false" />
<DatePicker v-model="dates" selectionMode="multiple" />
```

Props: `dateFormat`, `showTime`, `hourFormat`, `selectionMode` (`single`|`multiple`|`range`), `minDate`, `maxDate`, `disabledDates`, `disabledDays`, `numberOfMonths`, `view` (`date`|`month`|`year`), `inline`, `showIcon`, `showButtonBar`

## InputNumber

```vue
<InputNumber v-model="value" :min="0" :max="100" />
<InputNumber v-model="price" mode="currency" currency="USD" locale="en-US" />
<InputNumber v-model="pct" suffix="%" :minFractionDigits="2" />
```

## Slider / Rating / Knob

```vue
<Slider v-model="val" :min="0" :max="100" :step="5" />
<Slider v-model="range" range />
<Rating v-model="stars" :stars="5" :cancel="false" />
<Knob v-model="val" :min="0" :max="100" valueTemplate="{value}%" />
```

## Tag / Badge / Chip

```vue
<Tag value="New" severity="success" />
<Tag :value="status" :severity="statusSeverity(status)" rounded />
<Badge value="5" severity="danger" />
<Chip label="Action" icon="pi pi-user" removable @remove="fn" />
```

## Avatar / Skeleton

```vue
<Avatar label="JD" shape="circle" size="large" />
<Avatar :image="user.photo" shape="circle" />
<AvatarGroup><Avatar label="A" /><Avatar label="B" /></AvatarGroup>
<Skeleton width="10rem" height="2rem" />
<Skeleton shape="circle" size="4rem" />
```

## ProgressBar / ProgressSpinner

```vue
<ProgressBar :value="75" />
<ProgressBar mode="indeterminate" />
<ProgressSpinner />
<ProgressSpinner strokeWidth="4" animationDuration=".5s" />
```

## Card / Panel / Fieldset

```vue
<Card>
  <template #title>Title</template>
  <template #subtitle>Subtitle</template>
  <template #content>Body content</template>
  <template #footer><Button label="Go" /></template>
</Card>

<Panel header="Details" toggleable>Content here</Panel>
<Fieldset legend="Personal Info" toggleable>Content here</Fieldset>
```

## Tabs / Accordion / Stepper

```vue
<!-- Tabs -->
<Tabs value="0">
  <TabList><Tab value="0">One</Tab><Tab value="1">Two</Tab></TabList>
  <TabPanels><TabPanel value="0">Content 1</TabPanel></TabPanels>
</Tabs>

<!-- Accordion -->
<Accordion value="0">
  <AccordionPanel value="0">
    <AccordionHeader>Header</AccordionHeader>
    <AccordionContent>Content</AccordionContent>
  </AccordionPanel>
</Accordion>

<!-- Stepper -->
<Stepper value="1">
  <StepList><Step value="1">Step 1</Step><Step value="2">Step 2</Step></StepList>
  <StepPanels>
    <StepPanel value="1" v-slot="{ activateCallback }">
      <Button label="Next" @click="activateCallback('2')" />
    </StepPanel>
  </StepPanels>
</Stepper>
```
