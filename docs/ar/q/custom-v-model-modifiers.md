---
order: 51
title: 'كيف تعمل معدّلات v-model المخصصة؟'
difficulty: 'advanced'
tags: ['components', 'directives', 'v-model']
summary: 'عرّف تحويلات set/get في defineModel لإنشاء معدّلات مثل .capitalize أو .round تحوّل قيم v-model أثناء تدفقها داخلاً أو خارجاً.'
---

Vue لديه ثلاث معدّلات مدمجة لـ `v-model` على المدخلات الأصلية (`.lazy`، `.number`، `.trim`). على المكونات المخصصة، يمكنك تعريف معدّلاتك الخاصة التي تحول القيمة أثناء تدفقها داخلاً أو خارجاً.

## ملخص المعدّلات المدمجة

```vue
<template>
  <input v-model.lazy="msg" />
  <!-- sync on change, not input -->
  <input v-model.number="age" />
  <!-- cast to number via parseFloat -->
  <input v-model.trim="name" />
  <!-- trim whitespace -->
</template>
```

<PlaygroundLink code="<template>
  <input v-model.lazy=&quot;msg&quot; />
&#10;  <input v-model.number=&quot;age&quot; />
&#10;  <input v-model.trim=&quot;name&quot; />
&#10;</template>" />

معدّل `.number` له ملاحظة: يُعيد سلسلة نصية فارغة (وليس `0` أو `NaN`) عندما يتم مسح الإدخال، و `parseFloat("123abc")` يُعيد `123`، وليس `NaN`.

## المعدّلات المخصصة مع defineModel (Vue 3.4+)

`defineModel` يُعيد مجموعة `[ref, modifiers]` عندما تفككها. تحويل `set` اختياري؛ تحتاجه فقط عندما تريد تعديل القيمة قبل تخزينها:

```vue
<!-- CurrencyInput.vue -->
<script setup lang="ts">
const [model, modifiers] = defineModel<number>({
  set(value) {
    if (modifiers.round) {
      return Math.round(value)
    }
    return value
  }
})
</script>

<template>
  <input type="number" v-model="model" />
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const [model, modifiers] = defineModel<number>({
  set(value) {
    if (modifiers.round) {
      return Math.round(value)
    }
    return value
  }
})
</script>
&#10;<template>
  <input type=&quot;number&quot; v-model=&quot;model&quot; />
</template>" />

```vue
<!-- Parent.vue -->
<template>
  <CurrencyInput v-model.round="price" />
</template>
```

<PlaygroundLink code="<template>
  <CurrencyInput v-model.round=&quot;price&quot; />
</template>" />

عندما يكتب المستخدم `9.7`، يستلم المكون الأب `10`.

## معدّلات متعددة

المعدّلات هي مجرد علامات منطقية على كائن. يمكنك دمجها:

```vue
<script setup lang="ts">
const [model, modifiers] = defineModel<string>({
  set(value) {
    let result = value
    if (modifiers.capitalize) {
      result = result.charAt(0).toUpperCase() + result.slice(1)
    }
    if (modifiers.trim) {
      result = result.trim()
    }
    return result
  }
})
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const [model, modifiers] = defineModel<string>({
  set(value) {
    let result = value
    if (modifiers.capitalize) {
      result = result.charAt(0).toUpperCase() + result.slice(1)
    }
    if (modifiers.trim) {
      result = result.trim()
    }
    return result
  }
})
</script>" />

```vue
<!-- Parent -->
<TextInput v-model.capitalize.trim="name" />
```

<PlaygroundLink code="<TextInput v-model.capitalize.trim=&quot;name&quot; />" />

## تحويل get

يمكنك أيضًا تحويل القيمة القادمة من المكون الأب:

```vue
<script setup lang="ts">
const [model, modifiers] = defineModel<string>({
  get(value) {
    if (modifiers.uppercase) {
      return value.toUpperCase()
    }
    return value
  },
  set(value) {
    return value.toLowerCase()
  }
})
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const [model, modifiers] = defineModel<string>({
  get(value) {
    if (modifiers.uppercase) {
      return value.toUpperCase()
    }
    return value
  },
  set(value) {
    return value.toLowerCase()
  }
})
</script>" />

## نماذج مسماة مع معدّلات

المعدّلات المخصصة تعمل مع `v-model` المسمى أيضًا:

```vue
<script setup lang="ts">
const [firstName, firstModifiers] = defineModel<string>('firstName')
const [lastName, lastModifiers] = defineModel<string>('lastName')
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const [firstName, firstModifiers] = defineModel<string>('firstName')
const [lastName, lastModifiers] = defineModel<string>('lastName')
</script>" />

```vue
<UserForm
  v-model:first-name.capitalize="first"
  v-model:last-name.capitalize="last"
/>
```

<PlaygroundLink code="<UserForm
  v-model:first-name.capitalize=&quot;first&quot;
  v-model:last-name.capitalize=&quot;last&quot;
/>" />

## قبل defineModel (Vue < 3.4)

المعدّلات تصل كخاصية اسمها `modelModifiers` (أو `nameModifiers` للنماذج المسماة):

```vue
<script setup lang="ts">
const props = defineProps<{
  modelValue: string
  modelModifiers?: { capitalize?: boolean }
}>()

const emit = defineEmits<{
  'update:modelValue': [value: string]
}>()

function handleInput(e: Event) {
  let value = (e.target as HTMLInputElement).value
  if (props.modelModifiers?.capitalize) {
    value = value.charAt(0).toUpperCase() + value.slice(1)
  }
  emit('update:modelValue', value)
}
</script>

<template>
  <input :value="modelValue" @input="handleInput" />
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const props = defineProps<{
  modelValue: string
  modelModifiers?: { capitalize?: boolean }
}>()
&#10;const emit = defineEmits<{
  'update:modelValue': [value: string]
}>()
&#10;function handleInput(e: Event) {
  let value = (e.target as HTMLInputElement).value
  if (props.modelModifiers?.capitalize) {
    value = value.charAt(0).toUpperCase() + value.slice(1)
  }
  emit('update:modelValue', value)
}
</script>
&#10;<template>
  <input :value=&quot;modelValue&quot; @input=&quot;handleInput&quot; />
</template>" />

`defineModel` يلغي كل هذه النماذج البرمجية.

انظر أيضًا: [كيف يعمل v-model على المكونات المخصصة؟](/ar/q/v-model-custom-components) · [كيف تعمل ربطات v-model المتعددة؟](/ar/q/multiple-v-model)

## المراجع

- [Handling v-model Modifiers](https://vuejs.org/guide/components/v-model.html#handling-v-model-modifiers) - Vue.js docs
- [defineModel()](https://vuejs.org/api/sfc-script-setup.html#definemodel) - Vue.js docs
