# PrimeVue Forms (`@primevue/forms`)

## Installation

```bash
pnpm add @primevue/forms
# Resolver packages (install whichever you use):
pnpm add zod          # Zod resolver
pnpm add yup          # Yup resolver
pnpm add valibot      # Valibot resolver
```

## Basic Usage

```vue
<script setup>
import { Form, FormField } from '@primevue/forms'
import { zodResolver } from '@primevue/forms/resolvers/zod'
import { z } from 'zod'

const schema = z.object({
  email: z.string().email('Invalid email'),
  password: z.string().min(8, 'Min 8 characters')
})

const initialValues = { email: '', password: '' }

function onSubmit({ valid, values, errors }) {
  if (valid) console.log('Submitted:', values)
}
</script>

<template>
  <Form :resolver="zodResolver(schema)" :initialValues @submit="onSubmit" v-slot="$form">
    <FormField name="email" v-slot="{ invalid, errorMessage }">
      <InputText name="email" :invalid />
      <Message v-if="invalid" severity="error">{{ errorMessage }}</Message>
    </FormField>

    <FormField name="password" v-slot="{ invalid, errorMessage }">
      <Password name="password" :invalid toggleMask />
      <Message v-if="invalid" severity="error">{{ errorMessage }}</Message>
    </FormField>

    <Button type="submit" label="Submit" :disabled="!$form.valid" />
  </Form>
</template>
```

## Form Slot (`$form`)

```ts
// Available from Form's default slot via v-slot="$form"
$form.valid        // boolean — all fields valid
$form.invalid      // boolean
$form.errors       // Record<field, string>
$form.values       // current form values
$form.dirty        // boolean — any field changed
$form.reset()      // reset to initialValues
$form.submit()     // programmatic submit
```

## FormField Slot

```ts
// Available from FormField's default slot via v-slot="{ ... }"
invalid        // boolean
errorMessage   // string | undefined
value          // current field value
onChange       // handler to update value (for custom components)
onBlur         // handler for blur
```

## Resolvers

```ts
// Zod
import { zodResolver } from '@primevue/forms/resolvers/zod'
const resolver = zodResolver(z.object({ name: z.string().min(1) }))

// Yup
import { yupResolver } from '@primevue/forms/resolvers/yup'
import * as yup from 'yup'
const resolver = yupResolver(yup.object({ name: yup.string().required() }))

// Valibot
import { valibotResolver } from '@primevue/forms/resolvers/valibot'
import { object, string, minLength } from 'valibot'
const resolver = valibotResolver(object({ name: string([minLength(1)]) }))

// Custom resolver (no library)
const resolver = ({ values }) => ({
  errors: {
    name: values.name ? undefined : { message: 'Required' }
  }
})
```

## Programmatic Access

```vue
<script setup>
const formRef = ref()

function submitForm() {
  formRef.value.submit()
}
function resetForm() {
  formRef.value.reset()
}
</script>

<template>
  <Form ref="formRef" :resolver :initialValues @submit="onSubmit">
    ...
  </Form>
</template>
```

## Nested Fields

```vue
<FormField name="address.street" v-slot="{ invalid, errorMessage }">
  <InputText name="address.street" :invalid />
</FormField>
```

Schema: `z.object({ address: z.object({ street: z.string() }) })`

## Array Fields

```vue
<FormField v-for="(_, i) in fields" :key="i" :name="`tags.${i}`" v-slot="{ invalid }">
  <InputText :name="`tags.${i}`" :invalid />
</FormField>
```

## FloatLabel + IftaLabel Integration

```vue
<FormField name="email" v-slot="{ invalid }">
  <FloatLabel>
    <InputText id="email" name="email" :invalid />
    <label for="email">Email</label>
  </FloatLabel>
</FormField>

<!-- In-field top-aligned label -->
<FormField name="email" v-slot="{ invalid }">
  <IftaLabel>
    <InputText id="email" name="email" :invalid />
    <label for="email">Email</label>
  </IftaLabel>
</FormField>
```

Docs: https://primevue.dev/forms
