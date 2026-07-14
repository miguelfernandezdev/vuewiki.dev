---
order: 91
title: 'كيف تبني composable لجلب البيانات؟'
difficulty: 'intermediate'
tags: ['composables', 'pinia', 'vueuse', 'watchers']
summary: 'لفّ مراجع التحميل والخطأ والبيانات مع منطق الجلب في دالة. أعد حالة تفاعلية بحيث يقرأ المكون القيم فقط.'
---

جلب البيانات هو أحد أول الأشياء التي ستستخرجها إلى [composable](/ar/q/what-is-a-composable). كل مكون يُحمّل بيانات من واجهة برمجة يكرر نفس النمط: علامة تحميل، حالة خطأ، البيانات الفعلية، ومنطق الجلب. `useFetch` composable يلف كل ذلك في دالة قابلة لإعادة الاستخدام.

## التنفيذ الأساسي

```ts
import { ref, toValue, watchEffect, type MaybeRefOrGetter } from 'vue'

export function useFetch<T>(url: MaybeRefOrGetter<string>) {
  const data = ref<T | null>(null)
  const error = ref<string | null>(null)
  const loading = ref(false)

  async function execute() {
    loading.value = true
    error.value = null
    try {
      const response = await fetch(toValue(url))
      if (!response.ok) throw new Error(`HTTP ${response.status}`)
      data.value = await response.json()
    } catch (e) {
      error.value = e instanceof Error ? e.message : 'Unknown error'
    } finally {
      loading.value = false
    }
  }

  watchEffect(() => {
    execute()
  })

  return { data, error, loading, refetch: execute }
}
```

قرارات التصميم الرئيسية:

- **`MaybeRefOrGetter<string>`**: يمكن أن يكون عنوان URL سلسلة نصية عادية، أو ref، أو getter. [`toValue()`](https://vuejs.org/api/reactivity-utilities.html#tovalue) يفك غلافه أيًا كان. هذه هي اتفاقية Vue 3.3+ لمدخلات composable.
- **`watchEffect`**: يعمل فورًا (يجلب عند الإنشاء) ويعيد التشغيل كلما تغير عنوان URL. إذا كان عنوان URL ثابتًا، يجلب مرة واحدة.
- **يُعيد مراجع**: يحصل المستدعي على `data` و `error` و `loading` تفاعلية تُحدث مع تقدم الطلب.
- **`refetch`**: يعرض دالة التنفيذ حتى يتمكن المستدعي من إعادة المحاولة أو التحديث يدويًا.

## استخدامه في مكون

```vue
<script setup lang="ts">
import { computed } from 'vue'
import { useFetch } from '@/composables/useFetch'

const props = defineProps<{ userId: number }>()

const {
  data: user,
  error,
  loading
} = useFetch<User>(() => `/api/users/${props.userId}`)
</script>

<template>
  <div v-if="loading">Loading...</div>
  <div v-else-if="error">Error: {{ error }}</div>
  <div v-else-if="user">
    <h2>{{ user.name }}</h2>
    <p>{{ user.email }}</p>
  </div>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
import { computed } from 'vue'
import { useFetch } from '@/composables/useFetch'
&#10;const props = defineProps<{ userId: number }>()
&#10;const {
  data: user,
  error,
  loading
} = useFetch<User>(() => `/api/users/${props.userId}`)
</script>
&#10;<template>
  <div v-if=&quot;loading&quot;>Loading...</div>
  <div v-else-if=&quot;error&quot;>Error: {{ error }}</div>
  <div v-else-if=&quot;user&quot;>
    <h2>{{ user.name }}</h2>
    <p>{{ user.email }}</p>
  </div>
</template>" />

تمرير getter (`() => /api/users/${props.userId}`) يعني أن composable يعيد الجلب تلقائيًا عندما يتغير `userId`.

## ماذا عن AbortController؟

composable إنتاجي يجب أن يلغي الطلبات قيد التنفيذ عندما يتغير عنوان URL أو يتم إلغاء تثبيت المكون. انظر [كيف تستخدم AbortController في composable؟](/ar/q/abort-controller-composable) لهذا النمط.

## متى تستخدم مكتبة بدلاً من ذلك

للتطبيقات الحقيقية، فكر في [`useFetch` من VueUse](https://vueuse.org/core/useFetch/) أو مكتبات جلب بيانات مخصصة مثل [Pinia Colada](https://pinia-colada.esm.dev/) أو [TanStack Query](https://tanstack.com/query/latest/docs/framework/vue/overview). تتعامل مع التخزين المؤقت وإلغاء التكرار ومنطق إعادة المحاولة وأنماط stale-while-revalidate التي لا يغطيها composable بسيط.

انظر أيضًا: [ما هو composable؟](/ar/q/what-is-a-composable) · [كيف تستخدم AbortController في composable؟](/ar/q/abort-controller-composable) · [ما هو VueUse؟](/ar/q/vueuse)

## المراجع

- [Composables](https://vuejs.org/guide/reusability/composables.html) - Vue.js docs
- [Async State Example](https://vuejs.org/guide/reusability/composables.html#async-state-example) - Vue.js docs
- [toValue()](https://vuejs.org/api/reactivity-utilities.html#tovalue) - Vue.js docs
