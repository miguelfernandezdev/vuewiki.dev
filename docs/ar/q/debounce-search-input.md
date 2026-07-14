---
order: 92
title: 'كيف تنفذ debounce على إدخال بحث؟'
difficulty: 'intermediate'
tags: ['composables', 'performance', 'vueuse', 'watchers', 'v-model']
summary: 'راقب ref الإدخال وأخر تحديث الاستعلام باستخدام setTimeout. استخرجه كـ composable أو استخدم refDebounced من VueUse.'
---

Debounce يؤخر إجراءً حتى يتوقف المستخدم عن الكتابة لمدة زمنية محددة. بدونه، يرسل إدخال البحث طلب API مع كل ضغطة زر. كتابة "vue router" ترسل 10 طلبات، معظمها غير مجدٍ لأن المستخدم لم ينتهِ من الكتابة بعد.

## المنهج المضمن

أبسط طريقة: راقب قيمة الإدخال وأخر تحديث الاستعلام الفعلي:

```vue
<script setup lang="ts">
import { ref, watch } from 'vue'

const searchQuery = ref('')
const debouncedQuery = ref('')

let timeout: ReturnType<typeof setTimeout>

watch(searchQuery, (newVal) => {
  clearTimeout(timeout)
  timeout = setTimeout(() => {
    debouncedQuery.value = newVal
  }, 300)
})
</script>

<template>
  <input v-model="searchQuery" placeholder="بحث..." />
  <SearchResults :query="debouncedQuery" />
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
import { ref, watch } from 'vue'
&#10;const searchQuery = ref('')
const debouncedQuery = ref('')
&#10;let timeout: ReturnType<typeof setTimeout>
&#10;watch(searchQuery, (newVal) => {
  clearTimeout(timeout)
  timeout = setTimeout(() => {
    debouncedQuery.value = newVal
  }, 300)
})
</script>
&#10;<template>
  <input v-model=&quot;searchQuery&quot; placeholder=&quot;Search...&quot; />
  <SearchResults :query=&quot;debouncedQuery&quot; />
</template>" />

يكتب المستخدم في `searchQuery` (رد فعل فوري). بعد 300 مللي ثانية من عدم الكتابة، يتحدّث `debouncedQuery` ويشغل البحث الفعلي. كل ضغطة زر جديدة تعيد ضبط المؤقت.

## استخراج composable قابل لإعادة الاستخدام

إذا كنت تستخدم debounce في أماكن متعددة، استخرج النمط:

```ts
import { ref, watch, type Ref } from 'vue'

export function useDebouncedRef<T>(source: Ref<T>, delay = 300): Ref<T> {
  const debounced = ref(source.value) as Ref<T>
  let timeout: ReturnType<typeof setTimeout>

  watch(source, (val) => {
    clearTimeout(timeout)
    timeout = setTimeout(() => {
      debounced.value = val
    }, delay)
  })

  return debounced
}
```

```vue
<script setup lang="ts">
import { ref } from 'vue'
import { useDebouncedRef } from '@/composables/useDebouncedRef'

const searchQuery = ref('')
const debouncedQuery = useDebouncedRef(searchQuery, 300)
</script>

<template>
  <input v-model="searchQuery" placeholder="بحث..." />
  <SearchResults :query="debouncedQuery" />
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
import { ref } from 'vue'
import { useDebouncedRef } from '@/composables/useDebouncedRef'
&#10;const searchQuery = ref('')
const debouncedQuery = useDebouncedRef(searchQuery, 300)
</script>
&#10;<template>
  <input v-model=&quot;searchQuery&quot; placeholder=&quot;Search...&quot; />
  <SearchResults :query=&quot;debouncedQuery&quot; />
</template>" />

## استخدام VueUse

[VueUse](https://vueuse.org/) يحتوي على [`refDebounced`](https://vueuse.org/shared/refDebounced/) (نفس الفكرة، مجرّب) و [`useDebounceFn`](https://vueuse.org/shared/useDebounceFn/) (يقوم بـ debounce لأي دالة):

```ts
import { ref } from 'vue'
import { refDebounced } from '@vueuse/core'

const searchQuery = ref('')
const debouncedQuery = refDebounced(searchQuery, 300)
```

## Debounce مقابل throttle

**Debounce** ينتظر حتى يتوقف النشاط (يُشغل مرة واحدة بعد آخر حدث). **Throttle** يُشغل على فترات منتظمة أثناء النشاط (مرة واحدة على الأكثر لكل فترة). لإدخالات البحث، debounce عادةً هو الخيار الصحيح لأنك تريد الانتظار حتى ينتهي المستخدم من الكتابة. لمعالجات التمرير أو تغيير الحجم، throttle غالبًا أفضل لأنك تريد تحديثات دورية أثناء الحدث.

انظر أيضًا: [ما هو VueUse؟](/ar/q/vueuse) · [كيف تبني composable لجلب البيانات؟](/ar/q/composable-data-fetching) · [ما هو composable؟](/ar/q/what-is-a-composable)

## المراجع

- [Composables](https://vuejs.org/guide/reusability/composables.html) - وثائق Vue.js
- [refDebounced](https://vueuse.org/shared/refDebounced/) - وثائق VueUse
- [useDebounceFn](https://vueuse.org/shared/useDebounceFn/) - وثائق VueUse
