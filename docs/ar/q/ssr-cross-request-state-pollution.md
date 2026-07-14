---
order: 163
title: 'ما هو تلوث الحالة عبر الطلبات في SSR وكيف تتجنبه؟'
difficulty: 'advanced'
tags: ['nuxt', 'ssr', 'state-management', 'pinia', 'provide-inject']
summary: "الحالة التفاعلية على مستوى الوحدة مشتركة عبر جميع طلبات الخادم. كل طلب يحتاج إلى نسخته الخاصة من الحالة: استخدم provide على مستوى التطبيق أو مخازن Pinia لكل طلب."
---

في SSR، يتعامل عملية الخادم مع طلبات متعددة. إذا أعلنت حالة تفاعلية على مستوى الوحدة، فإن هذه الحالة تكون مفردة مشتركة عبر جميع الطلبات. يمكن أن تتسرب بيانات المستخدم (أ) إلى استجابة المستخدم (ب). هذه ثغرة أمنية، وليس مجرد خطأ.

## كيف يحدث ذلك

```ts
// composables/useUser.ts
const user = ref(null) // module-level singleton

export function useUser() {
  return user
}
```

على الخادم، يتم إنشاء `ref` مرة واحدة عند تحميل الوحدة. كل طلب يستدعي `useUser()` يحصل على نفس المرجع:

1. يصل الطلب (أ)، ويضبط `user.value = { name: 'أحمد' }`
2. يصل الطلب (ب) قبل انتهاء (أ)، ويقرأ `user.value` ويرى بيانات أحمد
3. يضبط الطلب (ب) `user.value = { name: 'محمد' }`
4. استجابة الطلب (أ) تحتوي الآن على بيانات محمد

تنطبق المشكلة على أي حالة قابلة للتغيير على مستوى الوحدة: `ref`، `reactive`، `Map`، `Set`، الكائنات العادية، وحتى متغير عداد.

<img src="/diagrams/en/ssr-cross-request.svg" alt="مخطط تسلسل يوضح كيف تتسرب البيانات بين طلبات SSR المتزامنة بسبب الحالة المفردة المشتركة" style="max-width: 100%;" />

## علامات الخطر

```ts
// ALL of these are dangerous at module scope in SSR
export const user = ref(null)
export const appState = reactive({ theme: 'dark' })
export const cache = new Map()
let requestCount = 0
```

## الحل 1: useState (Nuxt)

`useState` في Nuxt تنشئ نسخة معزولة لكل طلب على الخادم:

```ts
// composables/useUser.ts
export function useUser() {
  return useState<User | null>('user', () => null)
}
```

كل طلب يحصل على حالة `'user'` الخاصة به. بعد SSR، تُسلسَل القيمة في التحميل وتُستعاد على العميل.

## الحل 2: Pinia

يتولى Pinia عزل الطلبات تلقائياً في Nuxt. كل طلب يحصل على نسخة جديدة من Pinia:

```ts
// stores/auth.ts
export const useAuthStore = defineStore('auth', () => {
  const user = ref<User | null>(null)
  const isLoggedIn = computed(() => !!user.value)

  async function login(credentials: Credentials) {
    user.value = await $fetch('/api/login', {
      method: 'POST',
      body: credentials
    })
  }

  return { user, isLoggedIn, login }
})
```

لا حاجة لأي معالجة خاصة. وحدة `@pinia/nuxt` تتولى إنشاء والتخلص من نسخ المخازن لكل طلب.

## الحل 3: نمط المصنع (vanilla Vue SSR)

إذا كنت لا تستخدم Nuxt، أنشئ نسخاً جديدة يدوياً لكل طلب:

```ts
// store.ts
export function createStore() {
  const state = reactive({
    user: null,
    cart: []
  })

  return {
    state: readonly(state),
    setUser(user: User) {
      state.user = user
    },
    addToCart(item: CartItem) {
      state.cart.push(item)
    }
  }
}
```

```ts
// entry-server.ts
export async function render(url: string) {
  const app = createApp(App)
  const store = createStore() // fresh per request
  app.provide('store', store)

  const html = await renderToString(app)
  return { html, state: store.state }
}
```

## القاعدة

لا تعلن أبداً حالة قابلة للتغيير على مستوى الوحدة في كود يعمل على الخادم. استخدم دائماً أحد الخيارات التالية:

| الطريقة | متى تستخدم |
| --------------------------------- | ------------------------------------------------- |
| `useState` | مشاريع Nuxt، القيم المشتركة البسيطة |
| Pinia مع `@pinia/nuxt` | مشاريع Nuxt، الحالة المعقدة مع actions/getters |
| دالة مصنع + provide/inject | Vue SSR عادي بدون Nuxt |

القيم غير القابلة للتغيير على مستوى الوحدة (الثوابت، تعريفات الأنواع، الدوال البحتة) آمنة لأنها لا تتغير بين الطلبات.

انظر أيضاً: [كيف يعمل Pinia؟](/ar/q/how-pinia-works) · [كيف يدير Nuxt حالة التطبيق؟](/ar/q/nuxt-state-management)

## المراجع

- [SSR](https://vuejs.org/guide/scaling-up/ssr.html) - توثيق Vue.js
- [Pinia SSR](https://pinia.vuejs.org/ssr/) - توثيق Pinia
