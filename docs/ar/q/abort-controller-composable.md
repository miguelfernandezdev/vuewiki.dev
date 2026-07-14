---
order: 94
title: 'كيف تلغي طلب API في composable؟'
difficulty: 'intermediate'
tags: ['composables', 'vueuse', 'watchers', 'v-model']
summary: 'أنشئ AbortController، مرر signal الخاص به إلى fetch، واستدع abort() عند إلغاء التثبيت أو عندما يحل طلب جديد محل طلب قديم.'
---

استخدم واجهة برمجة `AbortController` في المتصفح. أنشئ متحكمًا، مرر `signal` الخاص به إلى `fetch`، واستدع `controller.abort()` عندما تحتاج إلى الإلغاء. في Vue، المشغلان الأكثر شيوعًا للإلغاء هما إلغاء تثبيت المكون (منع تحديثات الحالة على المكونات المدمرة) والطلبات الجديدة التي تحل محل الطلبات القديمة (منع حالات السباق).

## أساسيات AbortController

```js
const controller = new AbortController()

fetch('/api/users', { signal: controller.signal })
  .then((res) => res.json())
  .then((data) => console.log(data))
  .catch((err) => {
    if (err.name === 'AbortError') {
      console.log('Request was cancelled')
    }
  })

// Cancel the request
controller.abort()
```

استدعاء `abort()` يرفض وعد fetch مع خطأ `AbortError`. تتحقق من `err.name` لتمييز الإلغاء عن الأخطاء الحقيقية.

<img src="/diagrams/en/abort-controller-composable.svg" alt="مخطط تسلسلي يوضح AbortController وهو يلغي طلبًا قديمًا عند بدء طلب جديد" style="max-width: 100%;" />

## الإلغاء عند إلغاء التثبيت

عندما يتم إلغاء تثبيت مكون أثناء وجود طلب قيد التنفيذ، تصل الاستجابة بعد تدمير المكون. تعيين حالة على مكون مدمر يسبب تسرب ذاكرة وقد ينتج تحذيرات.

```ts
// composables/useFetch.ts
export function useFetch<T>(url: MaybeRefOrGetter<string>) {
  const data = ref<T | null>(null)
  const error = ref<Error | null>(null)
  const isLoading = ref(false)

  let controller: AbortController | null = null

  async function execute() {
    controller?.abort()
    controller = new AbortController()

    isLoading.value = true
    error.value = null

    try {
      const response = await fetch(toValue(url), {
        signal: controller.signal
      })
      data.value = await response.json()
    } catch (e) {
      if ((e as Error).name !== 'AbortError') {
        error.value = e as Error
      }
    } finally {
      isLoading.value = false
    }
  }

  watch(() => toValue(url), execute, { immediate: true })

  onUnmounted(() => controller?.abort())

  return { data, error, isLoading, execute }
}
```

```vue
<script setup>
const { data: users, isLoading } = useFetch<User[]>('/api/users')
// If the component unmounts, the request is cancelled automatically
</script>
```

<PlaygroundLink code="<script setup>
const { data: users, isLoading } = useFetch<User[]>('/api/users')
// If the component unmounts, the request is cancelled automatically
</script>" />

يقوم خطاف `onUnmounted` بإلغاء أي طلب قيد التنفيذ. يضمن التقاط `AbortError` بقاء حالة الخطأ نظيفة.

## إلغاء الطلبات القديمة (حالة السباق)

عندما يتغير عنوان URL بسرعة (البحث أثناء الكتابة)، يمكن أن تكون طلبات متعددة قيد التنفيذ في نفس الوقت. بدون إلغاء، قد تصل النتائج بترتيب غير صحيح:

```
User types: "v" → "vu" → "vue"
Request 1: /api/search?q=v    (sent first)
Request 2: /api/search?q=vu   (sent second)
Request 3: /api/search?q=vue  (sent third)

Response order: Request 2, Request 3, Request 1
Result displayed: "v" results (wrong!)
```

المكون composable أعلاه يعالج هذا بالفعل. كل استدعاء لـ `execute` يلغي المتحكم السابق قبل إنشاء متحكم جديد:

```vue
<script setup>
const query = ref('')
const searchUrl = computed(() => `/api/search?q=${query.value}`)

const { data: results, isLoading } = useFetch(searchUrl)
</script>

<template>
  <input v-model="query" placeholder="Search..." />
  <ul v-if="results">
    <li v-for="item in results" :key="item.id">{{ item.name }}</li>
  </ul>
</template>
```

<PlaygroundLink code="<script setup>
const query = ref('')
const searchUrl = computed(() => `/api/search?q=${query.value}`)
&#10;const { data: results, isLoading } = useFetch(searchUrl)
</script>
&#10;<template>
  <input v-model=&quot;query&quot; placeholder=&quot;Search...&quot; />
  <ul v-if=&quot;results&quot;>
    <li v-for=&quot;item in results&quot; :key=&quot;item.id&quot;>{{ item.name }}</li>
  </ul>
</template>" />

عندما يتغير `query` من "vu" إلى "vue"، يقوم المراقب بتشغيل `execute`، الذي يلغي طلب "vu" ويبدأ طلب "vue". فقط النتيجة الأخيرة تصل.

## مع axios

يدعم Axios `AbortController` بنفس الطريقة:

```ts
import axios from 'axios'

export function useFetch<T>(url: MaybeRefOrGetter<string>) {
  const data = ref<T | null>(null)
  let controller: AbortController | null = null

  async function execute() {
    controller?.abort()
    controller = new AbortController()

    try {
      const response = await axios.get<T>(toValue(url), {
        signal: controller.signal
      })
      data.value = response.data
    } catch (e) {
      if (!axios.isCancel(e)) {
        // handle real errors
      }
    }
  }

  watch(() => toValue(url), execute, { immediate: true })
  onUnmounted(() => controller?.abort())

  return { data, execute }
}
```

يوفر Axios `axios.isCancel(e)` كفحص أنظف من مقارنة `error.name`.

## المهلة مع AbortSignal.timeout

للطلبات التي يجب أن تفشل بعد حد زمني، استخدم `AbortSignal.timeout` (متاح في المتصفحات الحديثة):

```ts
async function execute() {
  controller?.abort()
  controller = new AbortController()

  const timeoutSignal = AbortSignal.timeout(5000)
  const combinedSignal = AbortSignal.any([controller.signal, timeoutSignal])

  const response = await fetch(toValue(url), {
    signal: combinedSignal
  })
  // ...
}
```

`AbortSignal.any` يجمع إشارات متعددة. يتم إلغاء الطلب إما عند إلغاء تثبيت المكون (إلغاء يدوي) أو بعد مرور 5 ثوانٍ (مهلة).

## الإلغاء المدمج في Nuxt

يتولى `useFetch` و `useAsyncData` في Nuxt الإلغاء تلقائيًا. عند إلغاء تثبيت المكون أو تغيير المعلمات المراقبة، يلغي Nuxt الطلب السابق:

```vue
<script setup>
const query = ref('')

const { data: results } = useFetch('/api/search', {
  query: { q: query }
})
// Nuxt cancels stale requests and cleans up on unmount
</script>
```

<PlaygroundLink code="<script setup>
const query = ref('')
&#10;const { data: results } = useFetch('/api/search', {
  query: { q: query }
})
// Nuxt cancels stale requests and cleans up on unmount
</script>" />

لا حاجة لـ `AbortController` يدوي. هذا أحد أسباب تفضيل جلب بيانات Nuxt على `fetch` الخام في تطبيقات Nuxt.

## متى تلغي

| السيناريو             | لماذا الإلغاء                                        |
| -------------------- | ------------------------------------------------- |
| إلغاء تثبيت المكون   | منع تحديثات الحالة على مكون مدمر      |
| تغيير إدخال البحث | منع النتائج القديمة من استبدال النتائج الجديدة |
| التنقل بين المسارات     | التوقف عن جلب بيانات لصفحة غادرها المستخدم       |
| المهلة              | الفشل بسرعة بدلاً من الانتظار إلى أجل غير مسمى         |
| نقرة المستخدم على "إلغاء" | احترام نية المستخدم الصريحة                      |

انظر أيضًا: [كيف تبني composable لجلب البيانات؟](/ar/q/composable-data-fetching) · [ما هو composable؟](/ar/q/what-is-a-composable) · [كيف تتعامل composables غير المتزامنة مع الأخطاء وحالة التحميل؟](/ar/q/async-composable-error-handling)

## المراجع

- [AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController) - MDN
- [AbortSignal.timeout()](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal/timeout_static) - MDN
- [Composables](https://vuejs.org/guide/reusability/composables.html) - Vue.js docs
- [Data Fetching](https://nuxt.com/docs/getting-started/data-fetching) - Nuxt docs
