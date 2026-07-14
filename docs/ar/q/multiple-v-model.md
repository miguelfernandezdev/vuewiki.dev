---
order: 37
title: 'كيف تعمل روابط v-model المتعددة على مكون؟'
difficulty: 'intermediate'
tags: ['components', 'directives', 'v-model']
summary: 'أضف اسمًا بعد v-model: v-model:title, v-model:body. كل منها يربط prop منفصل ويصدر update:title, update:body.'
---

منذ Vue 3، يمكنك ربط توجيهات `v-model` متعددة بمكون واحد بإعطاء كل منها اسمًا. هذا يستبدل نمط Vue 2 المكون من `v-model` واحد مع معدّلات `.sync`.

## الاستخدام الأساسي

```vue
<!-- Parent.vue -->
<template>
  <UserForm v-model:first-name="first" v-model:last-name="last" />
</template>

<script setup>
import { ref } from 'vue'

const first = ref('آنا')
const last = ref('غارسيا')
</script>
```

<PlaygroundLink code="<template>
  <UserForm v-model:first-name=&quot;first&quot; v-model:last-name=&quot;last&quot; />
</template>
&#10;<script setup>
import { ref } from 'vue'
&#10;const first = ref('Ana')
const last = ref('García')
</script>" />

```vue
<!-- UserForm.vue -->
<script setup>
const firstName = defineModel('firstName')
const lastName = defineModel('lastName')
</script>

<template>
  <input v-model="firstName" placeholder="الاسم الأول" />
  <input v-model="lastName" placeholder="الاسم الأخير" />
</template>
```

<PlaygroundLink code="<script setup>
const firstName = defineModel('firstName')
const lastName = defineModel('lastName')
</script>
&#10;<template>
  <input v-model=&quot;firstName&quot; placeholder=&quot;First name&quot; />
  <input v-model=&quot;lastName&quot; placeholder=&quot;Last name&quot; />
</template>" />

`defineModel` (Vue 3.4+) ينشئ ربطًا ثنائي الاتجاه تلقائيًا. كل model مسمى يتوافق مع `v-model:name` على المكون الأب.

## كيف يعمل تحت الغطاء

`v-model:firstName="first"` هو اختصار لـ:

```vue
<UserForm :firstName="first" @update:firstName="first = $event" />
```

<PlaygroundLink code="<UserForm :firstName=&quot;first&quot; @update:firstName=&quot;first = $event&quot; />" />

و `defineModel('firstName')` هو اختصار لـ:

```vue
<script setup>
const props = defineProps<{ firstName: string }>()
const emit = defineEmits<{ 'update:firstName': [value: string] }>()

// computed قابل للكتابة يقوم بالوكالة عن prop
const firstName = computed({
  get: () => props.firstName,
  set: (val) => emit('update:firstName', val)
})
</script>
```

<PlaygroundLink code="<script setup>
const props = defineProps<{ firstName: string }>()
const emit = defineEmits<{ 'update:firstName': [value: string] }>()
&#10;// A writable computed that proxies the prop
const firstName = computed({
  get: () => props.firstName,
  set: (val) => emit('update:firstName', val)
})
</script>" />

## v-model الافتراضي (بدون اسم) بجانب المُسمّاة

`v-model` الافتراضي (بدون اسم) يستخدم `modelValue` كاسم prop:

```vue
<!-- Parent.vue -->
<template>
  <SearchInput v-model="query" v-model:filters="activeFilters" />
</template>
```

<PlaygroundLink code="<template>
  <SearchInput v-model=&quot;query&quot; v-model:filters=&quot;activeFilters&quot; />
</template>" />

```vue
<!-- SearchInput.vue -->
<script setup>
const query = defineModel() // maps to v-model (modelValue)
const filters = defineModel('filters') // maps to v-model:filters
</script>
```

<PlaygroundLink code="<script setup>
const query = defineModel() // maps to v-model (modelValue)
const filters = defineModel('filters') // maps to v-model:filters
</script>" />

## إضافة الأنواع

```vue
<script setup lang="ts">
const firstName = defineModel<string>('firstName', { required: true })
const age = defineModel<number>('age', { default: 0 })
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const firstName = defineModel<string>('firstName', { required: true })
const age = defineModel<number>('age', { default: 0 })
</script>" />

## قبل defineModel (Vue < 3.4)

إذا كنت على إصدار Vue 3 أقدم، تعلن عن props و emits يدويًا:

```vue
<script setup>
const props = defineProps<{
  firstName: string
  lastName: string
}>()

const emit = defineEmits<{
  'update:firstName': [value: string]
  'update:lastName': [value: string]
}>()
</script>

<template>
  <input
    :value="firstName"
    @input="emit('update:firstName', ($event.target as HTMLInputElement).value)"
  />
  <input
    :value="lastName"
    @input="emit('update:lastName', ($event.target as HTMLInputElement).value)"
  />
</template>
```

<PlaygroundLink code="<script setup>
const props = defineProps<{
  firstName: string
  lastName: string
}>()
&#10;const emit = defineEmits<{
  'update:firstName': [value: string]
  'update:lastName': [value: string]
}>()
</script>
&#10;<template>
  <input
    :value=&quot;firstName&quot;
    @input=&quot;emit('update:firstName', ($event.target as HTMLInputElement).value)&quot;
  />
  <input
    :value=&quot;lastName&quot;
    @input=&quot;emit('update:lastName', ($event.target as HTMLInputElement).value)&quot;
  />
</template>" />

`defineModel` يزيل كل هذه النماذج المتكررة.

## متى تستخدم v-model المتعددة

| السيناريو                                   | النهج                             |
| ------------------------------------------ | ------------------------------------ |
| قيمة واحدة (حقل بحث، مفتاح تبديل)        | `v-model` (بدون اسم)                  |
| نموذج بعدة حقول ذات صلة           | عدة `v-model` مسماة             |
| كائن معقد كقيمة واحدة           | `v-model` واحد مع نوع كائن |
| قيم غير مرتبطة تتغير بشكل مستقل | عدة `v-model` مسماة             |

انظر أيضًا: [كيف يعمل v-model على المكونات المخصصة؟](/ar/q/v-model-custom-components) · [ما هي معدّلات v-model المخصصة؟](/ar/q/custom-v-model-modifiers) · [لماذا لا يؤدي تغيير كائن عبر defineModel إلى تحديث المكون الأب؟](/ar/q/definemodel-object-mutation)

## المراجع

- [v-model على المكونات](https://vuejs.org/guide/components/v-model.html) - توثيق Vue.js
- [defineModel()](https://vuejs.org/api/sfc-script-setup.html#definemodel) - توثيق Vue.js
- [روابط v-model المتعددة](https://vuejs.org/guide/components/v-model.html#multiple-v-model-bindings) - توثيق Vue.js
