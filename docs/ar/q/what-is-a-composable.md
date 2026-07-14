---
order: 90
title: 'ما هو composable؟'
difficulty: 'beginner'
tags: ['composables', 'composition-api', 'vueuse', 'watchers']
summary: 'دالة تغلف منطقًا قابلًا لإعادة الاستخدام باستخدام Composition API (refs, computed, watchers). تُرجع حالة تفاعلية ودوال.'
---

مع نمو مكوناتك، ستلاحظ قطعًا من المنطق لا تنتمي إلى أي مكون واحد: أنماط جلب البيانات، التحقق من صحة النماذج، المؤقتات، مستمعات الأحداث. composable هو دالة تحزم ذلك المنطق القابل لإعادة الاستخدام باستخدام [Composition API](https://vuejs.org/guide/extras/composition-api-faq.html)، بحيث يمكنك مشاركته عبر المكونات دون تكرار الكود.

## المشكلة التي تحلها composables

تخيل مكونين كلاهما يحتاج عدادًا مع زيادة ونقصان وإعادة تعيين. بدون composables، ستنسخ وتلصق نفس `ref` + الدوال في كلا المكونين. عندما تحتاج لتغيير السلوك، سيكون عليك تحديث كلا المكانين.

composable يستخرج ذلك المنطق إلى دالة:

```ts
// composables/useCounter.ts
import { ref, computed } from 'vue'

export function useCounter(initial = 0) {
  const count = ref(initial)
  const doubled = computed(() => count.value * 2)

  function increment() {
    count.value++
  }
  function decrement() {
    count.value--
  }
  function reset() {
    count.value = initial
  }

  return { count, doubled, increment, decrement, reset }
}
```

```vue
<!-- أي مكون يحتاج عدادًا -->
<script setup>
import { useCounter } from '@/composables/useCounter'

const { count, increment, reset } = useCounter(10)
</script>

<template>
  <p>{{ count }}</p>
  <button @click="increment">+</button>
  <button @click="reset">إعادة تعيين</button>
</template>
```

<PlaygroundLink code="<script setup>
import { useCounter } from '@/composables/useCounter'
&#10;const { count, increment, reset } = useCounter(10)
</script>
&#10;<template>
  <p>{{ count }}</p>
  <button @click=&quot;increment&quot;>+</button>
  <button @click=&quot;reset&quot;>Reset</button>
</template>" />

كل مكون يستدعي `useCounter()` يحصل على نسخته المستقلة الخاصة. لا يشاركون الحالة إلا إذا صممت composable للقيام بذلك صراحة.

## مثال من العالم الحقيقي: useFetch

تتألق composables للأنماط التي تكررها في كل مكان، مثل جلب البيانات:

```ts
// composables/useFetch.ts
import { ref, watchEffect } from 'vue'

export function useFetch<T>(url: () => string) {
  const data = ref<T | null>(null)
  const error = ref<Error | null>(null)
  const loading = ref(false)

  watchEffect(async () => {
    loading.value = true
    error.value = null
    try {
      const res = await fetch(url())
      data.value = await res.json()
    } catch (e) {
      error.value = e as Error
    } finally {
      loading.value = false
    }
  })

  return { data, error, loading }
}
```

```vue
<script setup>
import { useFetch } from '@/composables/useFetch'

const { data: users, loading, error } = useFetch<User[]>(() => '/api/users')
</script>
```

<PlaygroundLink code="<script setup>
import { useFetch } from '@/composables/useFetch'
&#10;const { data: users, loading, error } = useFetch<User[]>(() => '/api/users')
</script>" />

الآن كل مكون يجلب البيانات يحصل على حالة التحميل، معالجة الأخطاء، وتتبع URL تفاعلي مجانًا.

## الاتفاقيات

- **الاسم يبدأ بـ `use`**: `useCounter`، `useFetch`، `useAuth`. هذا يشير إلى أن الدالة تستخدم حالة تفاعلية ويجب استدعاؤها داخل `setup`.
- **أعد كائنًا**: أعد خصائص مسماة حتى يتمكن المستدعون من تفكيك ما يحتاجونه.
- **اقبل refs أو getters كمدخلات**: هذا يجعل composables تفاعلية مع المدخلات المتغيرة.
- **أبقها مركزة**: composable واحد = اهتمام واحد. لا تحزم منطقًا غير مرتبط.

## Composables مقابل mixins

Composables تحل محل mixins في Vue 2. Mixins كانت بها مشكلات خطيرة: تصادمات أسماء الخصائص، مصادر بيانات غير واضحة، وتبعيات ضمنية. Composables تحل الثلاثة لأن كل شيء يُستورد ويُعاد بشكل صريح.

انظر أيضًا: [ما هو مكافئ المكونات عالية المستوى (HOC) في Vue؟](/ar/q/hoc-equivalents-vue) · [ما هو Composition API؟](/ar/q/composition-api-vs-options-api)

## المراجع

- [Composables](https://vuejs.org/guide/reusability/composables.html) - وثائق Vue.js
- [أسئلة شائعة عن Composition API](https://vuejs.org/guide/extras/composition-api-faq.html) - وثائق Vue.js
