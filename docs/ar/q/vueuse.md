---
order: 93
title: 'ما هو VueUse وما هي أكثر composables فائدة؟'
difficulty: 'intermediate'
tags: ['composables', 'tooling', 'pinia', 'vueuse', 'watchers', 'v-model']
summary: 'مجموعة من أكثر من 200 composable للمهام الشائعة: واجهات برمجة المتصفح، الحساسات، الحالة، الشبكة. ثبّت @vueuse/core واستخدمها مباشرة.'
---

VueUse هي مجموعة من composables للمهام الشائعة: واجهات برمجة المتصفح، الحساسات، الحالة، الرسوم المتحركة، الشبكة، والمزيد. بدلاً من كتابة `useLocalStorage` أو `useDebounceFn` الخاصة بك من الصفر، تثبّت `@vueuse/core` وتحصل على أكثر من 200 composable مجرّبة تعمل مع نظام التفاعل في Vue 3.

```bash
npm install @vueuse/core
```

## أكثر composables فائدة حسب الفئة

### المتصفح و DOM

**useLocalStorage / useSessionStorage**: تخزين تفاعلي يزامن تلقائيًا.

```ts
const theme = useLocalStorage('theme', 'light')
theme.value = 'dark' // يُحفظ في localStorage فورًا
```

**useClipboard**: نسخ إلى الحافظة.

```ts
const { copy, copied } = useClipboard()
await copy('مرحبًا!')
// copied.value صحيح لمدة 1.5 ثانية
```

**useMediaQuery**: استعلام CSS إعلامي تفاعلي.

```ts
const isMobile = useMediaQuery('(max-width: 768px)')
```

**useDark**: الوضع الداكن مع الاستمرارية.

```ts
const isDark = useDark()
const toggle = useToggle(isDark)
```

**useEventListener**: مستمعات أحداث تُنظف تلقائيًا.

```ts
useEventListener(window, 'resize', () => {
  console.log(window.innerWidth)
})
// المستمع يُزال تلقائيًا عند إلغاء تحميل المكون
```

### الحالة

**useToggle**: تبديل منطقي.

```ts
const [value, toggle] = useToggle(false)
toggle() // true
toggle() // false
```

**useDebounceFn / useThrottleFn**: debounce و throttle.

```ts
const search = useDebounceFn((query: string) => {
  fetchResults(query)
}, 300)
```

**createGlobalState**: حالة مشتركة عبر المكونات بدون Pinia.

```ts
const useGlobalCounter = createGlobalState(() => {
  const count = ref(0)
  return { count }
})
```

### الشبكة

**useFetch**: غلاف تفاعلي لـ fetch (مختلف عن useFetch في Nuxt).

```ts
const { data, error, isFetching } = useFetch('https://api.example.com/posts')
  .get()
  .json<Post[]>()
```

**useWebSocket**: اتصال WebSocket تفاعلي.

```ts
const { data, send, status } = useWebSocket('wss://example.com/ws')

watch(data, (message) => {
  console.log('تم الاستلام:', message)
})
```

### الحساسات

**useMouse**: موضع الماوس تفاعلي.

```ts
const { x, y } = useMouse()
```

**useIntersectionObserver**: كشف رؤية العنصر.

```ts
const target = ref<HTMLElement>()
const isVisible = ref(false)

useIntersectionObserver(target, ([entry]) => {
  isVisible.value = entry.isIntersecting
})
```

**useElementSize**: أبعاد العنصر تفاعلية.

```ts
const el = ref<HTMLElement>()
const { width, height } = useElementSize(el)
```

### الأدوات المساعدة

**watchDebounced**: مراقب مع debounce.

```ts
const search = ref('')

watchDebounced(
  search,
  (value) => {
    fetchResults(value)
  },
  { debounce: 300 }
)
```

**whenever**: مراقب يُشغّل فقط عندما تكون القيمة صحيحة منطقيًا.

```ts
const isReady = ref(false)

whenever(isReady, () => {
  console.log('جاهز!')
})
```

**useAsyncState**: تشغيل دالة غير متزامنة مع حالة تحميل/خطأ تفاعلية.

```ts
const { state, isLoading, error } = useAsyncState(
  () => fetch('/api/user').then((r) => r.json()),
  null // الحالة الأولية
)
```

## الاستخدام في مكون حقيقي

```vue
<script setup>
import { useLocalStorage, useDebounceFn, useMediaQuery } from '@vueuse/core'

const searchQuery = useLocalStorage('search', '')
const isMobile = useMediaQuery('(max-width: 768px)')

const debouncedSearch = useDebounceFn((query: string) => {
  fetchResults(query)
}, 300)

watch(searchQuery, (q) => debouncedSearch(q))
</script>

<template>
  <input
    v-model="searchQuery"
    :placeholder="isMobile ? 'بحث...' : 'بحث في المقالات...'"
  />
</template>
```

<PlaygroundLink code="<script setup>
import { useLocalStorage, useDebounceFn, useMediaQuery } from '@vueuse/core'
&#10;const searchQuery = useLocalStorage('search', '')
const isMobile = useMediaQuery('(max-width: 768px)')
&#10;const debouncedSearch = useDebounceFn((query: string) => {
  fetchResults(query)
}, 300)
&#10;watch(searchQuery, (q) => debouncedSearch(q))
</script>
&#10;<template>
  <input
    v-model=&quot;searchQuery&quot;
    :placeholder=&quot;isMobile ? 'Search...' : 'Search articles...'&quot;
  />
</template>" />

## VueUse مقابل كتابة composables خاصة بك

اكتب composable خاص بك عندما يكون المنطق خاصًا بمجالك. استخدم VueUse عندما تكون المشكلة عامة (debounce، تخزين، استعلامات إعلامية، حافظة، مراقب التقاطع). composables VueUse تتعامل مع الحالات الحدية، وتوافق SSR، والتنظيف الذي سيكون عليك تنفيذه بنفسك.

انظر أيضًا: [ما هو composable؟](/ar/q/what-is-a-composable) · [كيف تبني composable لجلب البيانات؟](/ar/q/composable-data-fetching) · [كيف تنفذ debounce؟](/ar/q/debounce-search-input)

## المراجع

- [VueUse](https://vueuse.org/) - وثائق VueUse
- [Composables](https://vuejs.org/guide/reusability/composables.html) - وثائق Vue.js
