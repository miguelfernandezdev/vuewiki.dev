---
order: 151
title: 'ما الفرق بين useFetch و useAsyncData و $fetch؟'
difficulty: 'intermediate'
tags: ['nuxt', 'data-fetching', 'vueuse']
summary: 'useFetch لبيانات المكونات الواعية بـ SSR، useAsyncData للمنطق غير المتزامن المخصص، $fetch لإجراءات العميل مثل إرسال النماذج.'
---

Nuxt يوفر ثلاث طرق لجلب البيانات. كل منها يحل مشكلة مختلفة حول SSR والترطيب (hydration) والجلب المزدوج.

<img src="/diagrams/en/nuxt-data-fetching.svg" alt="مخطط تدفق يوضح متى تستخدم useFetch أو useAsyncData أو $fetch في Nuxt" style="max-width: 100%;" />

## $fetch

غلاف خفيف حول Fetch API (مدعوم من `ofetch`). استخدمه لأحداث العميل مثل إرسال النماذج أو نقرات الأزرار.

```vue
<script setup>
async function submitForm(data: FormData) {
  const result = await $fetch('/api/submit', {
    method: 'POST',
    body: data
  })
}
</script>
```

**لا** تستخدم `$fetch` بمفرده في `setup` للبيانات الأولية. يعمل على الخادم وعلى العميل، فيجلب مرتين.

## useFetch

الـ composable الأساسي لبيانات المكونات. يغلف `$fetch` بوعي SSR: البيانات التي جُلبت على الخادم تُسلسل في حمولة HTML، لذا لا يجلب العميل مرة أخرى أثناء الترطيب.

```vue
<script setup>
const { data, status, error, refresh } = await useFetch('/api/posts')
</script>

<template>
  <div v-if="status === 'pending'">جارٍ التحميل...</div>
  <div v-else-if="error">خطأ: {{ error.message }}</div>
  <ul v-else>
    <li v-for="post in data" :key="post.id">{{ post.title }}</li>
  </ul>
</template>
```

### المعاملات التفاعلية

مرر refs كمعاملات استعلام أو استخدم URL محسوبًا. `useFetch` يعيد الجلب تلقائيًا عندما تتغير:

```vue
<script setup>
const page = ref(1)
const { data } = await useFetch('/api/posts', {
  query: { page }
})

const id = ref(1)
const { data: post } = await useFetch(() => `/api/posts/${id.value}`)
</script>
```

### الخيارات الرئيسية

```ts
const { data } = await useFetch('/api/posts', {
  pick: ['id', 'title'], // احتفظ بهذه الحقول فقط في الحمولة
  transform: (posts) => posts.slice(0, 5), // حول قبل التخزين المؤقت
  default: () => [], // القيمة الافتراضية أثناء التحميل
  lazy: true, // لا تمنع التنقل
  server: false, // تخطى جلب الخادم
  immediate: false // لا تجلب حتى تستدعي execute()
})
```

## useAsyncData

مثل `useFetch`، لكن يغلف أي دالة غير متزامنة بدلاً من `$fetch` فقط. استخدمه عندما تأتي بياناتك من مصدر مخصص أو عندما تحتاج لدمج طلبات متعددة:

```vue
<script setup>
const { data } = await useAsyncData('cart', async () => {
  const [coupons, offers] = await Promise.all([
    $fetch('/api/coupons'),
    $fetch('/api/offers')
  ])
  return { coupons, offers }
})
</script>
```

الوسيط الأول هو مفتاح فريد للتخزين المؤقت وإزالة التكرار.

## متى تستخدم أيًا منها

| السيناريو                                     | الاستخدام                                                |
| -------------------------------------------- | -------------------------------------------------- |
| جلب من نقطة نهاية API في مكون    | `useFetch`                                         |
| دمج عدة جلب في جلب واحد            | `useAsyncData` مع `Promise.all`                  |
| جلب من مصدر غير HTTP (قاعدة بيانات، SDK) | `useAsyncData`                                     |
| نقرة زر، إرسال نموذج، إجراء مستخدم       | `$fetch`                                           |
| بيانات أولية في `setup`                      | `useFetch` أو `useAsyncData`، أبدًا `$fetch` بمفرده |

## قيم الإرجاع المشتركة

جميع الـ composables تعيد نفس الشكل:

| الخاصية              | النوع                                               | الوصف                                                                           |
| --------------------- | -------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `data`                | `Ref<T>`                                           | البيانات التي جُلبت                                                                      |
| `error`               | `Ref<Error \| null>`                               | خطأ إذا فشل الطلب                                                           |
| `status`              | `Ref<'idle' \| 'pending' \| 'success' \| 'error'>` | الحالة الحالية                                                                         |
| `refresh` / `execute` | `() => Promise`                                    | أعد جلب البيانات (`execute` هو اسم مستعار لـ `refresh`)                                |
| `clear`               | `() => void`                                       | أعد تعيين `data` و `error` و `status` (إلى `idle`)، وألغِ أي طلبات معلقة |

## مشاركة البيانات عبر المكونات

```vue
<!-- المكون A: يجلب ويخزن مؤقتًا -->
<script setup>
const { data } = await useFetch('/api/user', { key: 'current-user' })
</script>

<!-- المكون B: يقرأ من التخزين المؤقت، لا طلب إضافي -->
<script setup>
const { data } = useNuxtData('current-user')
</script>
```

حدّث البيانات المخزنة مؤقتًا من أي مكان:

```ts
await refreshNuxtData('current-user')
```

انظر أيضًا: [كيف تعمل حمولة SSR في Nuxt؟](/ar/q/nuxt-payload) · [ماذا يحدث إذا استدعيت useFetch داخل معالج حدث؟](/ar/q/nuxt-usefetch-event-handler) · [كيف تعمل مسارات خادم Nitro؟](/ar/q/nuxt-nitro-server-routes)

## المراجع

- [جلب البيانات](https://nuxt.com/docs/getting-started/data-fetching) - توثيق Nuxt
- [useFetch](https://nuxt.com/docs/api/composables/use-fetch) - توثيق Nuxt
- [useAsyncData](https://nuxt.com/docs/api/composables/use-async-data) - توثيق Nuxt
