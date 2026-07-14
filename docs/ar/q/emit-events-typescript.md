---
order: 106
title: 'كيف تُصدر الأحداث (emit) باستخدام TypeScript؟'
difficulty: 'beginner'
tags: ['typescript', 'components']
summary: 'استخدم defineEmits مع معامل نوع لتعريف أسماء الأحداث وأنواع الحمولة. TypeScript يفرض استدعاءات emit() الصحيحة في وقت الترجمة.'
---

في Vue 3 مع `<script setup>`، تعلن عن الأحداث باستخدام [`defineEmits`](https://vuejs.org/api/sfc-script-setup.html#defineprops-defineemits)، وهو ماكرو مترجم، مثل `defineProps`. كتابة TypeScript تضمن أن كل استدعاء `emit()` في مكونك لديه اسم الحدث الصحيح وأنواع الحمولة الصحيحة.

## تعريف emits معنونة

مرّر نوعًا إلى `defineEmits` حيث كل خاصية هي اسم حدث والقيمة هي tuple من أنواع المعاملات:

```vue
<script setup lang="ts">
const emit = defineEmits<{
  update: [value: string]
  delete: [id: number]
  submit: []
}>()

emit('update', 'قيمة جديدة') // ✅
emit('update', 42) // ❌ خطأ نوع: المتوقع string
emit('submit') // ✅
emit('submit', 'extra') // ❌ خطأ نوع: المتوقع 0 معاملات
emit('typo') // ❌ خطأ نوع: حدث غير معروف
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const emit = defineEmits<{
  update: [value: string]
  delete: [id: number]
  submit: []
}>()
&#10;emit('update', 'new value') // ✅
emit('update', 42) // ❌ Type error: expected string
emit('submit') // ✅
emit('submit', 'extra') // ❌ Type error: expected 0 arguments
emit('typo') // ❌ Type error: unknown event
</script>" />

صيغة tuple المسماة (`[value: string]`) تعطي أسماء معاملات تظهر في تلميحات IDE. يمكنك أيضًا استخدام tuples غير مسماة (`[string]`)، لكن المسماة أوضح.

> **ملاحظة:** صيغة نوع emit القائمة على الكائن (`defineEmits<{ event: [args] }>()`) تتطلب **Vue 3.3+**. في Vue 3.2 والإصدارات السابقة، يجب استخدام صيغة توقيع الاستدعاء بدلاً من ذلك: `defineEmits<{ (e: 'change', id: number): void }>()`.

## جانب المكون الأب

عندما يُصدر مكون أحداثًا معنونة، يستخدم المكون الأب `@eventName` (أو `v-on:eventName`) ويحصل على استنتاج نوع كامل على معاملات رد الاتصال:

```vue
<!-- ChildComponent يُصدر: { update: [value: string] } -->

<template>
  <ChildComponent @update="handleUpdate" @delete="handleDelete" />
</template>

<script setup lang="ts">
function handleUpdate(value: string) {
  // `value` معنون بشكل صحيح كـ string
}

function handleDelete(id: number) {
  // `id` معنون بشكل صحيح كـ number
}
</script>
```

<PlaygroundLink code="<template>
  <ChildComponent @update=&quot;handleUpdate&quot; @delete=&quot;handleDelete&quot; />
</template>
&#10;<script setup lang=&quot;ts&quot;>
function handleUpdate(value: string) {
  // `value` is correctly typed as string
}
&#10;function handleDelete(id: number) {
  // `id` is correctly typed as number
}
</script>" />

## Emits مع التحقق (صيغة وقت التشغيل)

إذا كنت تحتاج التحقق في وقت التشغيل، وليس فقط التحقق من الأنواع، استخدم صيغة الكائن بدلاً من ذلك:

```vue
<script setup lang="ts">
const emit = defineEmits({
  update(value: string) {
    return value.length > 0
  },
  submit() {
    return true
  }
})

emit('update', '') // يُصدر، لكن Vue يسجل تحذيرًا لأن التحقق أعاد false
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const emit = defineEmits({
  update(value: string) {
    return value.length > 0
  },
  submit() {
    return true
  }
})
&#10;emit('update', '') // emits, but Vue logs a warning because validation returned false" />

دالة التحقق تُشغّل في وقت التشغيل وتسجل تحذيرًا (في بيئة التطوير) عندما تعيد `false`. هذا منفصل عن التحقق في وقت الترجمة من TypeScript. يمكنك دمج كلا الطريقتين في مواقف مختلفة.

## لماذا emits المعنونة مهمة

بدون emits معنونة، لا شيء يمنعك من إصدار `'updte'` (خطأ إملائي) أو تمرير نوع حمولة خاطئ. معالج المكون الأب يستقبل `undefined` أو النوع الخطأ بصمت، ويظهر الخطأ بعيدًا عن مكان حدوث الخطأ. emits المعنونة تلتقط هذا في وقت الترجمة، في المكون الذي ارتكب الخطأ.

انظر أيضًا: [كيف تعلن عن props باستخدام TypeScript؟](/ar/q/props-with-typescript) · [ما هو تدفق البيانات أحادي الاتجاه؟](/ar/q/flux-unidirectional-data-flow) · [ما هي السمات المنقولة (fallthrough attributes)؟](/ar/q/fallthrough-attrs)

## المراجع

- [كتابة أنواع Emits المكونات](https://vuejs.org/guide/typescript/composition-api.html#typing-component-emits) - وثائق Vue.js
- [defineEmits()](https://vuejs.org/api/sfc-script-setup.html#defineprops-defineemits) - وثائق Vue.js
- [أحداث المكونات](https://vuejs.org/guide/components/events.html) - وثائق Vue.js
