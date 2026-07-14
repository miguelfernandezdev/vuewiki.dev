---
order: 28
title: 'لماذا يعيد مرجع القالب (template ref) قيمة null؟'
difficulty: 'intermediate'
tags: ['components', 'errors', 'watchers']
summary: "العنصر غير موجود في DOM بعد (أو أُزل بواسطة v-if). افصل إلى المراجع في onMounted أو استخدم مراقباً للتفاعل عندما يصبح المرجع متاحاً."
---

لأن العنصر غير موجود في DOM بعد (أو أُزل بواسطة `v-if`). مراجع القالب تشير إلى عناصر DOM الفعلية، لذا إذا لم يكن العنصر مثبتاً، يكون المرجع `null`.

```vue
<script setup lang="ts">
const inputEl = ref<HTMLInputElement | null>(null)
const showInput = ref(true)

watchEffect(() => {
  inputEl.value.focus() // TypeError when showInput is false
})
</script>

<template>
  <input v-if="showInput" ref="inputEl" />
  <button @click="showInput = !showInput">Toggle</button>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const inputEl = ref<HTMLInputElement | null>(null)
const showInput = ref(true)
&#10;watchEffect(() => {
  inputEl.value.focus() // TypeError when showInput is false
})
</script>
&#10;<template>
  <input v-if=&quot;showInput&quot; ref=&quot;inputEl&quot; />
  <button @click=&quot;showInput = !showInput&quot;>Toggle</button>
</template>" />

عندما يصبح `showInput` مساوياً `false`، يزيل Vue عنصر `<input>` من DOM ويضبط `inputEl.value` إلى `null`. `watchEffect` يُعاد تشغيله ويتعطل.

## كيفية الإصلاح

**الخيار 1:** احمِ بفحص null.

```ts
watchEffect(() => {
  inputEl.value?.focus()
})
```

**الخيار 2:** استخدم `watch` على المرجع نفسه بحيث يُشتعل فقط عندما يظهر العنصر.

```ts
watch(inputEl, (el) => {
  if (el) {
    el.focus()
  }
})
```

**الخيار 3:** استخدم `v-show` بدلاً من `v-if` إذا كنت تحتاج إلى وصول مستمر. `v-show` يبقي العنصر في DOM (فقط يخفيه باستخدام CSS)، لذا المرجع لا يكون null أبداً.

```vue
<input v-show="showInput" ref="inputEl" />
```

<PlaygroundLink code="<input v-show=&quot;showInput&quot; ref=&quot;inputEl&quot; />" />

**الخيار 4 (Vue 3.5+):** استخدم `useTemplateRef` لواجهة أنظف.

```vue
<script setup lang="ts">
const input = useTemplateRef<HTMLInputElement>('my-input')

watchEffect(() => {
  input.value?.focus()
})
</script>

<template>
  <input v-if="showInput" ref="my-input" />
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const input = useTemplateRef<HTMLInputElement>('my-input')
&#10;watchEffect(() => {
  input.value?.focus()
})
</script>
&#10;<template>
  <input v-if=&quot;showInput&quot; ref=&quot;my-input&quot; />
</template>" />

فحص null لا يزال مطلوباً، لكن الكتابة والتسمية أكثر وضوحاً.

انظر أيضاً: [كيف تعمل مراجع القالب؟](/ar/q/template-refs) · [كيف تكتب مراجع القالب في TypeScript؟](/ar/q/typing-template-refs)

## المراجع

- [Template Refs](https://vuejs.org/guide/essentials/template-refs.html) - توثيق Vue.js
- [nextTick()](https://vuejs.org/api/general.html#nexttick) - توثيق Vue.js
- [v-if](https://vuejs.org/api/built-in-directives.html#v-if) - توثيق Vue.js
