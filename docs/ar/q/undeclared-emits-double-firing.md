---
order: 29
title: 'لماذا تُطلق الأحداث غير المُعلنة مرتين؟'
difficulty: 'intermediate'
tags: ['components', 'errors']
summary: 'إعادة إرسال حدث أصلي دون إعلانه يُطلقه مرتين: مرة عبر تساقط $attrs ومرة عبر emit() الصريحة. أعلنه في defineEmits لإصلاح المشكلة.'
---

لأنه عندما تعيد إرسال حدث أصلي (مثل `click`) دون إعلانه في `defineEmits`، ينتهي الأمر بمستمع المكون الأصلي مربوطاً في مكانين: مرة من خلال تساقط `$attrs` على العنصر الجذر، ومرة من خلال استدعائك الصريح لـ `$emit()`.

```vue
<!-- MyButton.vue — NO defineEmits -->
<template>
  <button @click="$emit('click', $event)">
    <slot />
  </button>
</template>

<!-- Parent.vue -->
<MyButton @click="handleClick">Click me</MyButton>
```

<PlaygroundLink code="<template>
  <button @click=&quot;$emit('click', $event)&quot;>
    <slot />
  </button>
</template>
&#10;<MyButton @click=&quot;handleClick&quot;>Click me</MyButton>" />

ما يحدث عند كل نقرة:

1. النقرة الأصلية تُطلق على `<button>`
2. بما أن `click` غير معلن في emits، `@click` من المكون الأصلي يتساقط إلى العنصر الجذر عبر `$attrs`، مما يُطلق `handleClick`
3. `@click="$emit('click', $event)"` يُطلق أيضاً، مما يُرسل حدث مكون يُشغّل `handleClick` مرة أخرى

النتيجة: `handleClick` يُنفّذ **مرتين**.

## كيفية الإصلاح

**الخيار 1:** أعلن الإرسال. هذا يخبر Vue أن `@click` على المكون هو حدث مكون، وليس حدثاً أصلياً، لذا لن يتساقط.

```vue
<script setup>
const emit = defineEmits<{ click: [event: MouseEvent] }>()
</script>

<template>
  <button @click="emit('click', $event)">
    <slot />
  </button>
</template>
```

<PlaygroundLink code="<script setup>
const emit = defineEmits<{ click: [event: MouseEvent] }>()
</script>
&#10;<template>
  <button @click=&quot;emit('click', $event)&quot;>
    <slot />
  </button>
</template>" />

**الخيار 2:** لا تُعد الإرسال على الإطلاق. إذا كان للمكون عنصر جذر واحد، الحدث الأصلي يتساقط تلقائياً.

```vue
<!-- MyButton.vue — no emit needed, click falls through to <button> -->
<template>
  <button>
    <slot />
  </button>
</template>

<!-- Parent.vue — works, fires once -->
<MyButton @click="handleClick">Click me</MyButton>
```

<PlaygroundLink code="<template>
  <button>
    <slot />
  </button>
</template>
&#10;<MyButton @click=&quot;handleClick&quot;>Click me</MyButton>" />

القاعدة بسيطة: إذا أرسلت `$emit` صريحاً باسم حدث أصلي، يجب أن تعلنه في `defineEmits`. وإلا، المستمع موجود في مكانين.

انظر أيضاً: [كيف تُرسل الأحداث مع TypeScript؟](/ar/q/emit-events-typescript) · [ما هي السمات المتساقطة؟](/ar/q/fallthrough-attrs)

## المراجع

- [defineEmits()](https://vuejs.org/api/sfc-script-setup.html#defineprops-defineemits) - توثيق Vue.js
- [Fallthrough Attributes](https://vuejs.org/guide/components/attrs.html) - توثيق Vue.js
