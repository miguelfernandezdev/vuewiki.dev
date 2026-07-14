---
order: 57
title: 'هل يمكنك استخدام await مباشرة في script setup؟ متى؟'
difficulty: 'intermediate'
tags: ['composition-api', 'nuxt', 'vueuse', 'watchers', 'suspense']
summary: 'نعم. يغلّفه المترجم في async setup(). القيد: يجب أن يوفر المكون الأب حدود <Suspense>. Nuxt يفعل هذا تلقائيًا.'
---

نعم، يمكنك استخدام `await` على المستوى الأعلى في [`<script setup>`](https://vuejs.org/api/sfc-script-setup.html). يغلّف المترجم كتلة الإعداد في دالة `async setup()` تلقائيًا. القيد: المكونات غير المتزامنة تتطلب حدود `<Suspense>` في المكون الأب للتعامل مع الحالة المعلقة أثناء تنفيذ await. بدون حدود `<Suspense>` في مكون أب، قد لا يتم عرض المكون غير المتزامن كما هو متوقع. يغلّف Nuxt كل صفحة في `<Suspense>` افتراضيًا، لذا في Nuxt يمكنك استخدام `await` بحرية في الصفحات والتخطيطات دون التفكير في الأمر.

## مثال أساسي

```vue
<!-- UserProfile.vue -->
<script setup>
const response = await fetch('/api/user/1')
const user = await response.json()
</script>

<template>
  <h1>{{ user.name }}</h1>
</template>
```

<PlaygroundLink code="<script setup>
const response = await fetch('/api/user/1')
const user = await response.json()
</script>
&#10;<template>
  <h1>{{ user.name }}</h1>
</template>" />

يُترجم هذا إلى:

```js
export default {
  async setup() {
    const response = await fetch('/api/user/1')
    const user = await response.json()
    return { user }
  }
}
```

المكون الآن هو مكون غير متزامن. Vue يعلق العرض حتى يتم حل الإعداد.

## شرط Suspense

المكون غير المتزامن يجب أن يكون له سلف `<Suspense>`. بدونه، يبقى المكون في حالة معلقة إلى الأبد:

```vue
<!-- Parent.vue -->
<template>
  <!-- BAD: no Suspense → UserProfile never appears -->
  <UserProfile />

  <!-- GOOD: Suspense handles the pending state -->
  <Suspense>
    <UserProfile />
    <template #fallback>
      <p>Loading profile...</p>
    </template>
  </Suspense>
</template>
```

<PlaygroundLink code="<template>
&#10;  <UserProfile />
&#10;  <Suspense>
    <UserProfile />
    <template #fallback>
      <p>Loading profile...</p>
    </template>
  </Suspense>
</template>" />

فتحة `#fallback` تُعرض أثناء تعليق الإعداد غير المتزامن. بمجرد حل await، يستبدل Vue المحتوى الحقيقي.

## في Nuxt: يعمل فورًا

يغلّف Nuxt كل مكون صفحة في `<Suspense>` تلقائيًا عبر `<NuxtPage>`. لست بحاجة لإضافة `<Suspense>` بنفسك:

```vue
<!-- pages/users/[id].vue — Nuxt page -->
<script setup>
const route = useRoute()
const { data: user } = await useFetch(`/api/users/${route.params.id}`)
</script>

<template>
  <h1>{{ user.name }}</h1>
</template>
```

<PlaygroundLink code="<script setup>
const route = useRoute()
const { data: user } = await useFetch(`/api/users/${route.params.id}`)
</script>
&#10;<template>
  <h1>{{ user.name }}</h1>
</template>" />

هذا يعمل فورًا لأن `app.vue` في Nuxt يحتوي على `<NuxtPage>`، الذي يوفر داخليًا حدود `<Suspense>`. أثناء SSR، يتم حل await على الخادم. أثناء التنقل على العميل، يظهر Nuxt مؤشر تحميل بينما يتم حل إعداد الصفحة الجديدة.

## المراقبون وخطافات دورة الحياة بعد await

عند استخدام `await`، أي كود بعده يعمل في مهمة صغيرة مختلفة. يتعامل مترجم `<script setup>` في Vue مع هذا عبر `withAsyncContext`، الذي يحافظ على نسخة المكون عبر حدود await. هذا يعني أن `watch()` وخطافات دورة الحياة المسجلة بعد `await` تعمل بشكل صحيح.

ومع ذلك، [`getCurrentInstance()`](https://vuejs.org/api/composition-api-setup.html#getcurrentinstance) هي واجهة برمجة داخلية قد لا تكون موثوقة بعد `await`، لذا الكود الذي يعتمد عليها مباشرة قد يتصرف بشكل غير متوقع.

```vue
<script setup>
// These work — registered before any await
const count = ref(0)
watch(count, (val) => console.log(val))
onMounted(() => console.log('mounted'))

const data = await fetch('/api/data').then((r) => r.json())

// These also work — withAsyncContext preserves the instance
watch(data, (val) => console.log(val)) // works
onMounted(() => console.log('after await')) // works
</script>
```

<PlaygroundLink code="<script setup>
// These work — registered before any await
const count = ref(0)
watch(count, (val) => console.log(val))
onMounted(() => console.log('mounted'))
&#10;const data = await fetch('/api/data').then((r) => r.json())
&#10;// These also work — withAsyncContext preserves the instance
watch(data, (val) => console.log(val)) // works
onMounted(() => console.log('after await')) // works
</script>" />

التوصية: تسجيل المراقبون وخطافات دورة الحياة و composables قبل أول `await` لا يزال ممارسة جيدة لسهولة القراءة والوضوح. ضع التصريحات التفاعلية في الأعلى، والعمليات غير المتزامنة في الأسفل.

```vue
<script setup>
// 1. All reactive state and composables first
const count = ref(0)
const items = ref([])
watch(count, (val) => console.log(val))
onMounted(() => console.log('mounted'))

// 2. Async operations last
const response = await fetch('/api/data')
items.value = await response.json()
</script>
```

<PlaygroundLink code="<script setup>
// 1. All reactive state and composables first
const count = ref(0)
const items = ref([])
watch(count, (val) => console.log(val))
onMounted(() => console.log('mounted'))
&#10;// 2. Async operations last
const response = await fetch('/api/data')
items.value = await response.json()
</script>" />

## متى تستخدم await مقابل useFetch

في Nuxt، فضّل `useFetch` على `await fetch()` الخام:

```vue
<script setup>
// Prefer this — handles SSR payload, caching, cancellation
const { data } = await useFetch('/api/users')

// Avoid this — no payload transfer, double-fetches on hydration
const data = ref(await fetch('/api/users').then((r) => r.json()))
</script>
```

<PlaygroundLink code="<script setup>
// Prefer this — handles SSR payload, caching, cancellation
const { data } = await useFetch('/api/users')
&#10;// Avoid this — no payload transfer, double-fetches on hydration
const data = ref(await fetch('/api/users').then((r) => r.json()))
</script>" />

كلاهما يستخدم `await`، لكن `useFetch` يتكامل مع نظام الحمولة في Nuxt. `fetch` الخام يعمل مرة أخرى على العميل أثناء الترطيب.

## متى لا تستخدم await في الإعداد

**بيانات تُحمَل بعد تفاعل المستخدم**: استخدم `$fetch` في معالجات الأحداث أو `useFetch` مع `immediate: false`.

**بيانات من مصادر مستقلة متعددة**: الجلب المتوازي أفضل من awaits المتسلسلة.

```vue
<script setup>
// BAD: sequential — total time = A + B
const users = await useFetch('/api/users')
const posts = await useFetch('/api/posts')

// GOOD: parallel — total time = max(A, B)
const [{ data: users }, { data: posts }] = await Promise.all([
  useFetch('/api/users'),
  useFetch('/api/posts')
])
</script>
```

<PlaygroundLink code="<script setup>
// BAD: sequential — total time = A + B
const users = await useFetch('/api/users')
const posts = await useFetch('/api/posts')
&#10;// GOOD: parallel — total time = max(A, B)
const [{ data: users }, { data: posts }] = await Promise.all([
  useFetch('/api/users'),
  useFetch('/api/posts')
])
</script>" />

## الملخص

| السياق                      | هل await في الإعداد يعمل؟    | هل Suspense مطلوب؟             |
| ---------------------------- | ------------------------ | ---------------------------- |
| صفحة/تخطيط Nuxt             | نعم                      | لا (تلقائي)               |
| مكون Nuxt داخل صفحة | نعم                      | نعم (أضف Suspense في المكون الأب) |
| Vue عادي (بدون Nuxt)          | نعم                      | نعم (يجب عليك إضافته)        |
| داخل معالج حدث         | غير قابل للتطبيق (استخدم $fetch بدلاً من ذلك) | لا                           |

انظر أيضًا: [ما هي خطافات دورة الحياة في Vue 3؟](/ar/q/lifecycle-hooks) · [ما هو script setup؟](/ar/q/script-setup)

## المراجع

- [\<script setup\>](https://vuejs.org/api/sfc-script-setup.html) - Vue.js docs
- [Suspense](https://vuejs.org/guide/built-ins/suspense.html) - Vue.js docs
- [getCurrentInstance](https://vuejs.org/api/composition-api-setup.html#getcurrentinstance) - Vue.js docs
