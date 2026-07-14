---
order: 120
title: 'كيف تنفذ التمرير اللانهائي (infinite scroll) مع Vue؟'
difficulty: 'intermediate'
tags: ['performance', 'composables', 'vueuse', 'watchers']
summary: 'استخدم IntersectionObserver على عنصر حارس في أسفل القائمة. عندما يدخل نطاق الرؤية، احصل على الصفحة التالية.'
---

التمرير اللانهائي يحمل المزيد من المحتوى عندما يقترب المستخدم من أسفل الصفحة. النهج القياسي يستخدم `IntersectionObserver` على عنصر حارس في نهاية القائمة. عندما يدخل الحارس نطاق الرؤية، تحصل على الصفحة التالية.

## التنفيذ الأساسي

```vue
<script setup lang="ts">
interface Post {
  id: number
  title: string
}

const posts = ref<Post[]>([])
const page = ref(1)
const isLoading = ref(false)
const hasMore = ref(true)
const sentinel = ref<HTMLElement | null>(null)

async function loadMore() {
  if (isLoading.value || !hasMore.value) return

  isLoading.value = true
  const newPosts = await $fetch<Post[]>('/api/posts', {
    params: { page: page.value, limit: 20 }
  })

  posts.value.push(...newPosts)
  hasMore.value = newPosts.length === 20
  page.value++
  isLoading.value = false
}

onMounted(() => {
  const observer = new IntersectionObserver(
    ([entry]) => {
      if (entry.isIntersecting) loadMore()
    },
    { rootMargin: '200px' }
  )

  watchEffect(() => {
    if (sentinel.value) observer.observe(sentinel.value)
  })

  onUnmounted(() => observer.disconnect())
})

loadMore()
</script>

<template>
  <div>
    <div v-for="post in posts" :key="post.id" class="post">
      <h3>{{ post.title }}</h3>
    </div>

    <div ref="sentinel" />

    <p v-if="isLoading">جارٍ التحميل...</p>
    <p v-if="!hasMore">لا توجد منشورات أخرى.</p>
  </div>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
interface Post {
  id: number
  title: string
}
&#10;const posts = ref<Post[]>([])
const page = ref(1)
const isLoading = ref(false)
const hasMore = ref(true)
const sentinel = ref<HTMLElement | null>(null)
&#10;async function loadMore() {
  if (isLoading.value || !hasMore.value) return
&#10;  isLoading.value = true
  const newPosts = await $fetch<Post[]>('/api/posts', {
    params: { page: page.value, limit: 20 }
  })
&#10;  posts.value.push(...newPosts)
  hasMore.value = newPosts.length === 20
  page.value++
  isLoading.value = false
}
&#10;onMounted(() => {
  const observer = new IntersectionObserver(
    ([entry]) => {
      if (entry.isIntersecting) loadMore()
    },
    { rootMargin: '200px' }
  )
&#10;  watchEffect(() => {
    if (sentinel.value) observer.observe(sentinel.value)
  })
&#10;  onUnmounted(() => observer.disconnect())
})
&#10;loadMore()
</script>
&#10;<template>
  <div>
    <div v-for=&quot;post in posts&quot; :key=&quot;post.id&quot; class=&quot;post&quot;>
      <h3>{{ post.title }}</h3>
    </div>
&#10;    <div ref=&quot;sentinel&quot; />
&#10;    <p v-if=&quot;isLoading&quot;>Loading...</p>
    <p v-if=&quot;!hasMore&quot;>No more posts.</p>
  </div>
</template>" />

`rootMargin: '200px'` يُشغّل التحميل قبل 200 بكسل من رؤية الحارس، لذلك يظهر المحتوى قبل أن يصل المستخدم إلى الأسفل.

## نسخة Composable

استخرج المنطق ليتمكن أي قائمة من استخدامه:

```ts
// composables/useInfiniteScroll.ts
export function useInfiniteScroll<T>(
  fetchFn: (page: number) => Promise<T[]>,
  options: { pageSize?: number; rootMargin?: string } = {}
) {
  const { pageSize = 20, rootMargin = '200px' } = options

  const items = ref<T[]>([]) as Ref<T[]>
  const page = ref(1)
  const isLoading = ref(false)
  const hasMore = ref(true)
  const sentinel = ref<HTMLElement | null>(null)

  async function loadMore() {
    if (isLoading.value || !hasMore.value) return
    isLoading.value = true

    const newItems = await fetchFn(page.value)
    items.value.push(...newItems)
    hasMore.value = newItems.length === pageSize
    page.value++
    isLoading.value = false
  }

  function reset() {
    items.value = []
    page.value = 1
    hasMore.value = true
    loadMore()
  }

  onMounted(() => {
    const observer = new IntersectionObserver(
      ([entry]) => {
        if (entry.isIntersecting) loadMore()
      },
      { rootMargin }
    )

    watchEffect(() => {
      if (sentinel.value) observer.observe(sentinel.value)
    })

    onUnmounted(() => observer.disconnect())
  })

  loadMore()

  return { items, isLoading, hasMore, sentinel, reset }
}
```

```vue
<script setup>
const {
  items: posts,
  isLoading,
  hasMore,
  sentinel
} = useInfiniteScroll((page) =>
  $fetch('/api/posts', { params: { page, limit: 20 } })
)
</script>

<template>
  <div v-for="post in posts" :key="post.id">{{ post.title }}</div>
  <div ref="sentinel" />
  <p v-if="isLoading">جارٍ التحميل...</p>
  <p v-if="!hasMore">نهاية القائمة.</p>
</template>
```

<PlaygroundLink code="<script setup>
const {
  items: posts,
  isLoading,
  hasMore,
  sentinel
} = useInfiniteScroll((page) =>
  $fetch('/api/posts', { params: { page, limit: 20 } })
)
</script>
&#10;<template>
  <div v-for=&quot;post in posts&quot; :key=&quot;post.id&quot;>{{ post.title }}</div>
  <div ref=&quot;sentinel&quot; />
  <p v-if=&quot;isLoading&quot;>Loading...</p>
  <p v-if=&quot;!hasMore&quot;>End of list.</p>
</template>" />

## مع VueUse

VueUse توفر `useIntersectionObserver` الذي يبسط إعداد المراقب:

```vue
<script setup>
import { useIntersectionObserver } from '@vueuse/core'

const sentinel = (ref < HTMLElement) | (null > null)

useIntersectionObserver(
  sentinel,
  ([entry]) => {
    if (entry.isIntersecting) loadMore()
  },
  { rootMargin: '200px' }
)
</script>
```

<PlaygroundLink code="<script setup>
import { useIntersectionObserver } from '@vueuse/core'
&#10;const sentinel = (ref < HTMLElement) | (null > null)
&#10;useIntersectionObserver(
  sentinel,
  ([entry]) => {
    if (entry.isIntersecting) loadMore()
  },
  { rootMargin: '200px' }
)
</script>" />

## الترقيم القائم على المؤشر (Cursor-based pagination)

لواجهات برمجة تستخدم المؤشرات بدلاً من أرقام الصفحات:

```ts
const cursor = ref<string | null>(null)

async function loadMore() {
  if (isLoading.value || !hasMore.value) return
  isLoading.value = true

  const response = await $fetch('/api/posts', {
    params: { cursor: cursor.value, limit: 20 }
  })

  posts.value.push(...response.data)
  cursor.value = response.nextCursor
  hasMore.value = !!response.nextCursor
  isLoading.value = false
}
```

## الدمج مع التقديم الافتراضي (Virtualization)

للقوائم الطويلة جدًا (آلاف العناصر)، التمرير اللانهائي وحده يسبب مشاكل في الأداء لأن جميع العناصر المحملة تبقى في DOM. اجمعه مع قائمة افتراضية:

```vue
<script setup>
import { useVirtualList } from '@vueuse/core'

const { items, isLoading, hasMore, sentinel } = useInfiniteScroll(fetchPosts)

const { list, containerProps, wrapperProps } = useVirtualList(items, {
  itemHeight: 80
})
</script>

<template>
  <div v-bind="containerProps" style="height: 600px; overflow-y: auto">
    <div v-bind="wrapperProps">
      <div v-for="{ data, index } in list" :key="data.id" style="height: 80px">
        {{ data.title }}
      </div>
    </div>
    <div ref="sentinel" />
  </div>
</template>
```

<PlaygroundLink code="<script setup>
import { useVirtualList } from '@vueuse/core'
&#10;const { items, isLoading, hasMore, sentinel } = useInfiniteScroll(fetchPosts)
&#10;const { list, containerProps, wrapperProps } = useVirtualList(items, {
  itemHeight: 80
})
</script>
&#10;<template>
  <div v-bind=&quot;containerProps&quot; style=&quot;height: 600px; overflow-y: auto&quot;>
    <div v-bind=&quot;wrapperProps&quot;>
      <div v-for=&quot;{ data, index } in list&quot; :key=&quot;data.id&quot; style=&quot;height: 80px&quot;>
        {{ data.title }}
      </div>
    </div>
    <div ref=&quot;sentinel&quot; />
  </div>
</template>" />

بهذه الطريقة تحمل البيانات تدريجيًا AND وتعرض فقط العناصر المرئية.

## التمرير اللانهائي مقابل الترقيم

|             | التمرير اللانهائي                      | الترقيم                  |
| ----------- | -------------------------------------- | ------------------------ |
| تجربة المستخدم | تصفح سلس                              | تحكم صريح بالصفحات       |
| زر العودة   | يفقد موضع التمرير                      | سهل للعودة لصفحة         |
| تحسين محركات البحث | أصعب (المحتوى ليس في HTML الأولي)     | كل صفحة لها URL          |
| الأداء       | خطر DOM كبير بمرور الوقت               | حجم DOM ثابت             |
| الأفضل لـ    | خلاصات التواصل الاجتماعي، معارض الصور  | نتائج البحث، جداول البيانات |

انظر أيضًا: [كيف تعمل template refs؟](/ar/q/template-refs) · [ما هو VueUse؟](/ar/q/vueuse)

## المراجع

- [Template Refs](https://vuejs.org/guide/essentials/template-refs.html) - توثيق Vue.js
- [useIntersectionObserver](https://vueuse.org/core/useIntersectionObserver/) - توثيق VueUse
