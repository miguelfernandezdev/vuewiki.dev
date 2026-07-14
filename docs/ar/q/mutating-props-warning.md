---
order: 20
title: 'لماذا يسبب تغيير props مباشرة تحذيرات؟'
difficulty: 'beginner'
tags: ['components', 'errors', 'v-model']
summary: 'Props للقراءة فقط (تدفق بيانات أحادي الاتجاه). تغييرها مباشرة يسبب تحذيرات لأن المكون الأب سيعيد كتابة التغيير في إعادة العرض التالية.'
---

لأن Vue يفرض **تدفق البيانات أحادي الاتجاه**: props تنتقل للأسفل (من الأب للطفل)، والأحداث تنتقل للأعلى (من الطفل للأب). إذا قام طفل بتعديل prop مباشرة، المكون الأب لا يعرف عنه، وفي المرة التالية التي يعيد فيها الأب العرض، سيعيد كتابة تغيير الطفل.

```vue
<script setup lang="ts">
const props = defineProps<{ count: number }>()

function increment() {
  props.count++ // ⚠️ تحذير: محاولة تغيير prop "count"
}
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const props = defineProps<{ count: number }>()
&#10;function increment() {
  props.count++ // ⚠️ Warning: Attempting to mutate prop &quot;count&quot;
}
</script>" />

Vue يظهر هذا التحذير لأنه دائمًا ما يكون خطأ. مالك البيانات (الأب) ومغير البيانات (الطفل) خارج التزامن.

## كيفية الإصلاح

**الخيار 1:** أرسل حدثًا ودع المكون الأب يتعامل مع التغيير.

```vue
<!-- الطفل -->
<script setup lang="ts">
const props = defineProps<{ count: number }>()
const emit = defineEmits<{ update: [value: number] }>()

function increment() {
  emit('update', props.count + 1)
}
</script>

<!-- المكون الأب -->
<Counter :count="count" @update="count = $event" />
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const props = defineProps<{ count: number }>()
const emit = defineEmits<{ update: [value: number] }>()
&#10;function increment() {
  emit('update', props.count + 1)
}
</script>
&#10;<Counter :count=&quot;count&quot; @update=&quot;count = $event&quot; />" />

**الخيار 2:** استخدم `v-model` (اختصار للنمط أعلاه).

```vue
<!-- الطفل -->
<script setup lang="ts">
const count = defineModel<number>()
</script>

<template>
  <button @click="count++">{{ count }}</button>
</template>

<!-- المكون الأب -->
<Counter v-model="count" />
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const count = defineModel<number>()
</script>
&#10;<template>
  <button @click=&quot;count++&quot;>{{ count }}</button>
</template>
&#10;<Counter v-model=&quot;count&quot; />" />

**الخيار 3:** استخدم نسخة محلية إذا كان prop مجرد قيمة أولية.

```ts
const props = defineProps<{ initialCount: number }>()
const count = ref(props.initialCount)
```

سمِّ prop باسم `initialX` للإشارة إلى أنه يُستخدم مرة واحدة فقط ولن يظل متزامنًا مع المكون الأب.

انظر أيضًا: [ما الفرق بين props و state؟](/ar/q/props-vs-state) · [ما هو رفع الحالة؟](/ar/q/lifting-state-up) · [ما هو تدفق البيانات أحادي الاتجاه؟](/ar/q/flux-unidirectional-data-flow)

## المراجع

- [تدفق البيانات أحادي الاتجاه](https://vuejs.org/guide/components/props.html#one-way-data-flow) - توثيق Vue.js
- [أحداث المكونات](https://vuejs.org/guide/components/events.html) - توثيق Vue.js
