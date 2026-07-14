---
order: 24
title: 'كيف يعمل v-model على المكونات المخصصة؟'
difficulty: 'intermediate'
tags: ['components', 'directives', 'v-model']
summary: 'v-model على المكون يربط خاصية modelValue ويستمع لحدث update:modelValue. استخدم defineModel() (Vue 3.4+) لتبسيط الكود.'
---

عندما تكتب `v-model` على عنصر `<input>` أصلي، يقوم Vue بربط قيمته والاستماع لأحداث الإدخال. عندما تكتب `v-model` على مكون مخصص، يقوم Vue بشيء مشابه: يمرر خاصية `modelValue` ويستمع لحدث `update:modelValue`. يتحكم المكون فيما يراه المستخدم ومتى يصدر التحديثات.

<img src="/diagrams/en/v-model-custom-components.svg" alt="مخطط تدفق البيانات لـ v-model مع المكونات المخصصة باستخدام defineModel" style="max-width: 100%;" />

## إلى ماذا يتحول v-model

```vue
<!-- هذان السطران متكافئان -->
<SearchInput v-model="query" />
<SearchInput :modelValue="query" @update:modelValue="query = $event" />
```

<PlaygroundLink code="<SearchInput v-model=&quot;query&quot; />
<SearchInput :modelValue=&quot;query&quot; @update:modelValue=&quot;query = $event&quot; />" />

المكون الأب يقدم البيانات عبر خاصية. المكون الابن يصدر حدثًا عندما يجب أن تتغير البيانات. المكون الأب يقرر ما إذا كان سيقبل التغيير. هذا يحافظ على [تدفق البيانات أحادي الاتجاه](/ar/q/flux-unidirectional-data-flow).

## defineModel (Vue 3.4+)

[`defineModel`](https://vuejs.org/api/sfc-script-setup.html#definemodel) هي الطريقة الحديثة لتنفيذ `v-model` في المكون الابن. تنشئ ref يمكنك قراءته وكتابته. Vue يتولى ربط الخاصية وإصدار الحدث خلف الكواليس:

```vue
<!-- SearchInput.vue -->
<script setup lang="ts">
const model = defineModel<string>()
</script>

<template>
  <input
    :value="model"
    @input="model = ($event.target as HTMLInputElement).value"
  />
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const model = defineModel<string>()
</script>
&#10;<template>
  <input
    :value=&quot;model&quot;
    @input=&quot;model = ($event.target as HTMLInputElement).value&quot;
  />
</template>" />

أو اربطه مباشرة باستخدام `v-model` على عنصر إدخال أصلي:

```vue
<template>
  <input v-model="model" />
</template>
```

<PlaygroundLink code="<template>
  <input v-model=&quot;model&quot; />
</template>" />

قبل Vue 3.4، كان عليك تعريف الخاصية والحدث بشكل منفصل. `defineModel` يزيل هذا الكود الزائد.

## v-model المُسمى (ارتباطات متعددة)

يمكن لمكون واحد أن يحتوي على عدة ارتباطات `v-model` بإعطاء كل منها اسمًا:

```vue
<!-- المكون الأب -->
<UserForm v-model:firstName="first" v-model:lastName="last" />
```

<PlaygroundLink code="<UserForm v-model:firstName=&quot;first&quot; v-model:lastName=&quot;last&quot; />" />

```vue
<!-- UserForm.vue -->
<script setup lang="ts">
const firstName = defineModel<string>('firstName')
const lastName = defineModel<string>('lastName')
</script>

<template>
  <input v-model="firstName" placeholder="الاسم الأول" />
  <input v-model="lastName" placeholder="اسم العائلة" />
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const firstName = defineModel<string>('firstName')
const lastName = defineModel<string>('lastName')
</script>
&#10;<template>
  <input v-model=&quot;firstName&quot; placeholder=&quot;First name&quot; />
  <input v-model=&quot;lastName&quot; placeholder=&quot;Last name&quot; />
</template>" />

كل `v-model` مُسمى يصبح زوج خاصية/حدث خاص به: `:firstName` + `@update:firstName`.

## معدّلات v-model

Vue يحتوي على معدّلات مدمجة (`.trim`, `.number`, `.lazy`)، ويمكنك تعريف معدّلات مخصصة. المكون الأب يمرر المعدّلات، والمكون الابن يصل إليها عبر `defineModel`:

```vue
<!-- المكون الأب -->
<SearchInput v-model.capitalize="query" />
```

<PlaygroundLink code="<SearchInput v-model.capitalize=&quot;query&quot; />" />

```vue
<!-- SearchInput.vue -->
<script setup lang="ts">
const [model, modifiers] = defineModel<string>({
  set(value) {
    if (modifiers.capitalize) {
      return value.charAt(0).toUpperCase() + value.slice(1)
    }
    return value
  }
})
</script>

<template>
  <input v-model="model" />
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const [model, modifiers] = defineModel<string>({
  set(value) {
    if (modifiers.capitalize) {
      return value.charAt(0).toUpperCase() + value.slice(1)
    }
    return value
  }
})
</script>
&#10;<template>
  <input v-model=&quot;model&quot; />
</template>" />

انظر أيضًا: [كيف تعمل ارتباطات v-model المتعددة؟](/ar/q/multiple-v-model) · [ما هي معدّلات v-model المخصصة؟](/ar/q/custom-v-model-modifiers) · [لماذا لا يؤدي تغيير كائن عبر defineModel إلى تحديث المكون الأب؟](/ar/q/definemodel-object-mutation)

## المراجع

- [مكون v-model](https://vuejs.org/guide/components/v-model.html) - وثائق Vue.js
- [defineModel()](https://vuejs.org/api/sfc-script-setup.html#definemodel) - وثائق Vue.js
- [معدّلات v-model](https://vuejs.org/guide/components/v-model.html#handling-v-model-modifiers) - وثائق Vue.js
