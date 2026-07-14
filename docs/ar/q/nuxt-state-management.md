---
order: 156
title: 'كيف تعمل إدارة الحالة في Nuxt؟ (useState, Pinia)'
difficulty: 'intermediate'
tags: ['nuxt', 'state-management', 'pinia']
summary: 'useState لحالة مشتركة آمنة لـ SSR (مسلسلة في الحمل). Pinia للمجالات المعقدة مع الإجراءات والمُحصلات. لا تستخدم ref عادي في نطاق الوحدة.'
---

يوفر Nuxt `useState`، وهي تركيبة آمنة لـ SSR لمشاركة الحالة التفاعلية عبر المكونات. للحالة المعقدة، تضيف Pinia كوحدة. القاعدة الأساسية: لا تستخدم `ref` أو `reactive` عاديين في نطاق الوحدة في Nuxt، لأن تلك الحالة تتسرب بين الطلبات على الخادم.

## useState

`useState` ينشئ مرجعًا تفاعليًا ذو مفتاح يتم تسلسله من الخادم إلى العميل أثناء SSR:

```ts
const count = useState('count', () => 0)
```

الوسيط الأول هو مفتاح فريد. الثاني هو دالة مصنع تعيد القيمة الأولية. أي مكون يستدعي `useState('count')` يحصل على نفس المرجع التفاعلي.

```vue
<!-- components/Counter.vue -->
<script setup>
const count = useState('count', () => 0)
</script>

<template>
  <button @click="count++">العدد: {{ count }}</button>
</template>
```

## تركيبات الحالة المشتركة

لف `useState` في تركيبات للأمان النوعي وإعادة الاستخدام:

```ts
// composables/useUser.ts
export function useUser() {
  return useState<User | null>('user', () => null)
}
```

```vue
<!-- أي مكون — نفس نسخة الحالة في كل مكان -->
<script setup>
const user = useUser()
</script>
```

## لماذا لا تستخدم ref فقط؟

`ref` المعلن في نطاق الوحدة مشترك عبر جميع الطلبات على الخادم. بيانات المستخدم أ تتسرب إلى استجابة المستخدم ب.

```ts
// composables/useBad.ts
const user = ref(null) // خطأ — مشترك عبر الطلبات على الخادم

export function useBad() {
  return user
}
```

```ts
// composables/useGood.ts
export function useGood() {
  return useState('user', () => null) // كل طلب يحصل على نسخته الخاصة
}
```

`useState` محدد النطاق لكل طلب على الخادم ويتم تسلسله إلى العميل عبر حمل Nuxt، لذا تنتقل الحالة نظيفة بدون جلب مزدوج.

## تهيئة الحالة مع بيانات غير متزامنة

استخدم `callOnce` لتشغيل منطق التهيئة مرة واحدة فقط (على الخادم أثناء SSR، لا يُعاد تشغيله على العميل):

```vue
<script setup>
const config = useState('config')

await callOnce(async () => {
  config.value = await $fetch('/api/config')
})
</script>
```

## مسح الحالة

```ts
clearNuxtState('count')

clearNuxtState(['count', 'user'])

clearNuxtState() // يمسح كل شيء
```

## Pinia في Nuxt

للحالة المعقدة مع الإجراءات والمُحصلات وتكامل أدوات المطورين، أضف Pinia:

```bash
npx nuxi module add pinia
```

المخازن تعمل مثل Pinia العادية. وحدة `@pinia/nuxt` تستوردها تلقائيًا من `stores/`:

```ts
// stores/cart.ts
export const useCartStore = defineStore('cart', () => {
  const items = ref<CartItem[]>([])
  const total = computed(() =>
    items.value.reduce((sum, item) => sum + item.price * item.qty, 0)
  )

  function addItem(product: Product) {
    const existing = items.value.find((i) => i.id === product.id)
    if (existing) {
      existing.qty++
    } else {
      items.value.push({ ...product, qty: 1 })
    }
  }

  return { items, total, addItem }
})
```

```vue
<script setup>
const cart = useCartStore()
</script>

<template>
  <p>المجموع: {{ cart.total }}</p>
</template>
```

## useState مقابل Pinia

|             | useState                                           | Pinia                                          |
| ----------- | -------------------------------------------------- | ---------------------------------------------- |
| الإعداد       | مدمج، بدون تكوين                              | يتطلب وحدة `@pinia/nuxt`                  |
| شكل الحالة | قيمة واحدة لكل مفتاح                               | حالة مجمعة + مُحصلات + إجراءات              |
| أدوات المطورين    | أساسية                                              | تصحيح أخطاء كامل مع السفر عبر الزمن                     |
| آمن لـ SSR    | نعم                                                | نعم (مع وحدة Nuxt)                         |
| الأفضل لـ    | قيم مشتركة بسيطة (اللغة، السمة، المستخدم الحالي) | مجالات معقدة (سلة التسوق، المصادقة، نماذج متعددة الخطوات) |

## حدود التسلسل

قيم `useState` تُسلسل إلى JSON عند النقل من الخادم إلى العميل. لا يمكنك تخزين دوال أو نسخ فئات أو رموز أو مراجع دائرية:

```ts
useState('fn', () => () => {}) // سينكسر
useState('data', () => ({ name: 'Vue' })) // يعمل بشكل جيد
```

انظر أيضًا: [كيف تعمل Pinia؟](/ar/q/how-pinia-works) · [متى يجب أن تعيش الحالة في Pinia مقابل تركيبة مقابل ref محلي؟](/ar/q/pinia-vs-composable-vs-local) · [ما هو تلوث الحالة عبر الطلبات في SSR؟](/ar/q/ssr-cross-request-state-pollution)

## المراجع

- [إدارة الحالة](https://nuxt.com/docs/getting-started/state-management) - وثائق Nuxt
- [useState](https://nuxt.com/docs/api/composables/use-state) - وثائق Nuxt
- [Pinia مع Nuxt](https://pinia.vuejs.org/ssr/nuxt.html) - وثائق Pinia
