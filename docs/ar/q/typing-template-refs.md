---
order: 108
title: 'كيف تكتب مراجع القالب في TypeScript؟'
difficulty: 'intermediate'
tags: ['typescript', 'components', 'watchers']
summary: "أعلن كـ ref<HTMLElement | null>(null). استخدم التسلسل الاختياري (el.value?.focus()) أو افصل في onMounted حيث يكون مضمون الوجود."
---

مراجع القالب تبدأ كـ `null` وتصبح عنصر DOM أو نسخة المكون بعد التثبيت. في TypeScript، يجب أن تأخذ هذا في الاعتبار باستخدام نوع اتحادي وحماية الوصول بالتسلسل الاختياري أو خطافات دورة الحياة.

## مراجع عناصر DOM

```vue
<script setup lang="ts">
const inputRef = ref<HTMLInputElement | null>(null)

onMounted(() => {
  inputRef.value?.focus()
})
</script>

<template>
  <input ref="inputRef" />
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const inputRef = ref<HTMLInputElement | null>(null)
&#10;onMounted(() => {
  inputRef.value?.focus()
})
</script>
&#10;<template>
  <input ref=&quot;inputRef&quot; />
</template>" />

النوع هو `HTMLInputElement | null` لأن المرجع يكون `null` أثناء الإعداد ويصبح العنصر فقط بعد تثبيت المكون.

## useTemplateRef (Vue 3.5+)

`useTemplateRef` يفصل اسم مرجع القالب عن اسم المتغير ويحسّن استنتاج النوع:

```vue
<script setup lang="ts">
const input = useTemplateRef<HTMLInputElement>('my-input')

onMounted(() => {
  input.value?.focus()
})
</script>

<template>
  <input ref="my-input" />
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const input = useTemplateRef<HTMLInputElement>('my-input')
&#10;onMounted(() => {
  input.value?.focus()
})
</script>
&#10;<template>
  <input ref=&quot;my-input&quot; />
</template>" />

النص `'my-input'` يطابق سمة `ref` في القالب. اسم المتغير `input` مستقل.

## مراجع المكونات

استخدم `InstanceType<typeof Component>` لكتابة مرجع إلى مكون فرعي:

```vue
<script setup lang="ts">
import ChildForm from './ChildForm.vue'

const formRef = ref<InstanceType<typeof ChildForm> | null>(null)

function submit() {
  formRef.value?.validate()
}
</script>

<template>
  <ChildForm ref="formRef" />
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
import ChildForm from './ChildForm.vue'
&#10;const formRef = ref<InstanceType<typeof ChildForm> | null>(null)
&#10;function submit() {
  formRef.value?.validate()
}
</script>
&#10;<template>
  <ChildForm ref=&quot;formRef&quot; />
</template>" />

المكون الفرعي يجب أن يكشف الطريقة باستخدام `defineExpose`:

```vue
<!-- ChildForm.vue -->
<script setup lang="ts">
function validate() {
  // validation logic
  return isValid.value
}

defineExpose({ validate })
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
function validate() {
  // validation logic
  return isValid.value
}
&#10;defineExpose({ validate })
</script>" />

بدون `defineExpose`، لا يمكن للمكون الأصلي الوصول إلى أي من الحالة أو الطرق الداخلية للمكون الفرعي.

## المراجع مع v-if

عندما يكون عنصر خلف `v-if`، يعود المرجع إلى `null` مرة أخرى عندما يكون الشرط خطأ:

```vue
<script setup lang="ts">
const showModal = ref(false)
const modalRef = ref<HTMLDivElement | null>(null)

watch(modalRef, (el) => {
  if (el) {
    el.focus() // element just mounted
  }
})
</script>

<template>
  <div v-if="showModal" ref="modalRef" tabindex="-1">Modal content</div>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const showModal = ref(false)
const modalRef = ref<HTMLDivElement | null>(null)
&#10;watch(modalRef, (el) => {
  if (el) {
    el.focus() // element just mounted
  }
})
</script>
&#10;<template>
  <div v-if=&quot;showModal&quot; ref=&quot;modalRef&quot; tabindex=&quot;-1&quot;>Modal content</div>
</template>" />

استخدم دائماً التسلسل الاختياري أو فحوصات null عندما يكون هدف المرجع قابلاً للعرض بشروط.

## المراجع مع v-for

مع `v-for`، يصبح المرجع مصفوفة. استخدم مرجع دالة لملئه:

```vue
<script setup lang="ts">
const items = ref(['a', 'b', 'c'])
const itemRefs = ref<(HTMLLIElement | null)[]>([])

onMounted(() => {
  itemRefs.value[0]?.focus()
})
</script>

<template>
  <ul>
    <li
      v-for="(item, index) in items"
      :key="item"
      :ref="
        (el) => {
          itemRefs[index] = el as HTMLLIElement
        }
      "
    >
      {{ item }}
    </li>
  </ul>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const items = ref(['a', 'b', 'c'])
const itemRefs = ref<(HTMLLIElement | null)[]>([])
&#10;onMounted(() => {
  itemRefs.value[0]?.focus()
})
</script>
&#10;<template>
  <ul>
    <li
      v-for=&quot;(item, index) in items&quot;
      :key=&quot;item&quot;
      :ref=&quot;
        (el) => {
          itemRefs[index] = el as HTMLLIElement
        }
      &quot;
    >
      {{ item }}
    </li>
  </ul>
</template>" />

## بعد العمليات غير المتزامنة

إذا استخدمت `await` داخل `onMounted`، قد يكون المكون قد فُك تثبيته بحلول وقت حل promise:

```ts
onMounted(async () => {
  await fetchData()

  // component could be gone — check before accessing
  if (inputRef.value) {
    inputRef.value.scrollTop = 0
  }
})
```

## مرجع سريع

| السيناريو | النوع |
| --------------------- | ----------------------------------------------------- |
| عنصر DOM | `ref<HTMLDivElement \| null>(null)` |
| عنصر إدخال | `ref<HTMLInputElement \| null>(null)` |
| عنصر Canvas | `ref<HTMLCanvasElement \| null>(null)` |
| مكون فرعي | `ref<InstanceType<typeof MyComponent> \| null>(null)` |
| مصفوفة من v-for | `ref<(HTMLLIElement \| null)[]>([])` |
| useTemplateRef (3.5+) | `useTemplateRef<HTMLInputElement>('name')` |

انظر أيضاً: [كيف تعمل مراجع القالب؟](/ar/q/template-refs) · [لماذا يكون مرجع القالب null داخل v-if؟](/ar/q/template-ref-null-v-if) · [ما هو defineExpose؟](/ar/q/define-expose)

## المراجع

- [Typing Template Refs](https://vuejs.org/guide/typescript/composition-api.html#typing-template-refs) - توثيق Vue.js
- [useTemplateRef()](https://vuejs.org/api/composition-api-helpers.html#usetemplateref) - توثيق Vue.js
