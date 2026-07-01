# PrimeVue Panels And Layout

## Card, Panel, Fieldset

```vue
<Card>
  <template #title>Title</template>
  <template #subtitle>Subtitle</template>
  <template #content>Body content</template>
  <template #footer><Button label="Action" /></template>
</Card>

<Panel header="Details" toggleable>
  Content
</Panel>

<Fieldset legend="Advanced" toggleable collapsed>
  Advanced settings
</Fieldset>
```

Use `Card` for standalone content, `Panel` for application sections, and `Fieldset` for grouped form/content controls.

## Accordion

```vue
<Accordion value="0">
  <AccordionPanel value="0">
    <AccordionHeader>Header</AccordionHeader>
    <AccordionContent>Content</AccordionContent>
  </AccordionPanel>
</Accordion>
```

Use `multiple` when more than one panel can be open. Values are strings or arrays depending on single/multiple mode.

## Tabs

```vue
<Tabs value="profile">
  <TabList>
    <Tab value="profile">Profile</Tab>
    <Tab value="billing">Billing</Tab>
  </TabList>
  <TabPanels>
    <TabPanel value="profile">Profile content</TabPanel>
    <TabPanel value="billing">Billing content</TabPanel>
  </TabPanels>
</Tabs>
```

Prefer current `Tabs` primitives over legacy tab APIs when available in the installed version.

## Stepper

```vue
<Stepper value="1">
  <StepList>
    <Step value="1">Account</Step>
    <Step value="2">Confirm</Step>
  </StepList>
  <StepPanels>
    <StepPanel value="1" v-slot="{ activateCallback }">
      <Button label="Next" @click="activateCallback('2')" />
    </StepPanel>
    <StepPanel value="2">Done</StepPanel>
  </StepPanels>
</Stepper>
```

Stepper is for wizard-like flows. Use `Steps` in `navigation.md` for progress-only navigation.

## Splitter

```vue
<Splitter style="height: 300px">
  <SplitterPanel :size="25" :minSize="10">Left</SplitterPanel>
  <SplitterPanel :size="75">Right</SplitterPanel>
</Splitter>
```

Use for resizable panes. Do not use as a general grid replacement.

## Toolbar, Divider, Fluid

```vue
<Toolbar>
  <template #start><Button icon="pi pi-plus" /></template>
  <template #center><strong>Title</strong></template>
  <template #end><Button icon="pi pi-search" /></template>
</Toolbar>

<Divider />
<Divider align="left"><b>Section</b></Divider>

<Fluid>
  <InputText v-model="name" />
  <Select v-model="city" :options="cities" optionLabel="name" />
</Fluid>
```

## Scroll Containers And Loading Placeholders

```vue
<ScrollPanel style="width: 100%; height: 200px">Long content</ScrollPanel>
<ScrollArea style="height: 200px">Long content</ScrollArea>
<ScrollTop />

<Skeleton width="10rem" height="2rem" />
<Skeleton shape="circle" size="4rem" />
```

Use `Skeleton` for pending content that has a known approximate shape. Use `ScrollTop` once near the page root.

## Timeline

```vue
<Timeline :value="events" align="alternate">
  <template #content="{ item }">{{ item.status }}</template>
  <template #opposite="{ item }">{{ item.date }}</template>
</Timeline>
```

Docs: https://primevue.dev/card | https://primevue.dev/tabs | https://primevue.dev/stepper | https://primevue.dev/splitter
