---
order: 158
title: 'ما هي الاختلافات بين Nuxt 2 و Nuxt 3؟'
difficulty: 'intermediate'
tags: ['nuxt', 'migration', 'pinia', 'vite', 'vueuse', 'vuex']
summary: 'Nuxt 3 يعيد كتابة كل شيء على Vue 3 و Vite و Nitro. APIs جديدة لجلب البيانات (useFetch)، والحالة (useState)، وتجربة مطور تركز على TypeScript.'
---

Nuxt 3 هو إعادة كتابة كاملة فوق Vue 3 و Vite ومحرك خادم Nitro. التغييرات تتجاوز التحول من Vue 2 إلى Vue 3: أداة البناء، طبقة الخادم، جلب البيانات، إدارة الحالة، نظام الوحدات، وتجربة TypeScript كلها مختلفة. الفلسفة الأساسية هي نفسها (الاتفاقية بدلاً من التكوين، التوجيه القائم على الملفات، SSR افتراضيًا)، لكن كل سطح API تقريبًا تغير.

## مقارنة جنبًا إلى جنب

| الجانب           | Nuxt 2                              | Nuxt 3                                              |
| ---------------- | ----------------------------------- | --------------------------------------------------- |
| إصدار Vue      | Vue 2 (Options API)                 | Vue 3 (Composition API)                             |
| أداة البناء       | Webpack                             | Vite (افتراضي)، Webpack اختياري                    |
| محرك الخادم    | Connect                             | Nitro (مبني على h3)                                 |
| إدارة الحالة | Vuex                                | Pinia / `useState`                                  |
| ملف الإعدادات      | `nuxt.config.js`                    | `nuxt.config.ts`                                    |
| الاستيرادات التلقائية     | المكونات فقط (جزئي)           | مكونات، تركيبات، أدوات، أدوات خادم        |
| TypeScript       | اختياري، إعداد مؤلم               | درجة أولى، بدون تكوين                            |
| تأليف الوحدات | خطافات Nuxt 2                        | API `@nuxt/kit`                                     |
| جلب البيانات    | `asyncData` / `fetch` (Options API) | `useFetch` / `useAsyncData` (Composition API)       |
| الوسائط       | كائن `context`                    | تركيبات + `navigateTo`                          |
| الإضافات          | `inject` + `context`                | `defineNuxtPlugin` + `nuxtApp`                      |
| التقديم        | SSR أو ثابت                       | SSR، ثابت، هجين (قواعد لكل مسار)               |
| النشر       | Node.js بشكل أساسي                      | عالمي (Node، Vercel، Netlify، Cloudflare، Deno) |

## جلب البيانات

أكبر تغيير في API. استخدم Nuxt 2 خيارات المكون (`asyncData`، `fetch`) التي تستقبل كائن `context`. يستخدم Nuxt 3 تركيبات في `<script setup>`:

```ts
// Nuxt 2: asyncData يستقبل سياقًا
export default {
  async asyncData({ $axios, params }) {
    const user = await $axios.$get(`/users/${params.id}`)
    return { user }
  }
}
```

```vue
<!-- Nuxt 3: تركيبة في script setup -->
<script setup>
const route = useRoute()
const { data: user } = await useFetch(`/api/users/${route.params.id}`)
</script>
```

<PlaygroundLink code="<script setup>
const route = useRoute()
const { data: user } = await useFetch(`/api/users/${route.params.id}`)
</script>" />

`useFetch` يتعامل مع التخزين المؤقت وإلغاء التكرار ونقل حمل SSR وإلغاء الطلب تلقائيًا. في Nuxt 2، كنت تدير كل ذلك يدويًا.

## محرك الخادم: Nitro

استخدم Nuxt 2 Connect (نفس الخادم خلف Express). يستخدم Nuxt 3 Nitro، محرك خادم مستقل مبني على h3:

```
server/
  api/          → نقاط نهاية /api/*
  routes/       → مسارات خادم مخصصة
  middleware/   → وسيط خادم (يعمل على كل طلب)
  plugins/      → خطافات دورة حياة Nitro
  utils/        → أدوات خادم مستوردة تلقائيًا
```

Nitro يجمّع خادمك إلى مخرج مكتفي بذاته يعمل على أي منصة. نفس قاعدة الكود تُنشر على Node.js أو Vercel serverless أو Cloudflare Workers أو Netlify Edge بدون تغيير كودك.

## الوسائط

```ts
// Nuxt 2: وسيط قائم على السياق
export default function ({ store, redirect }) {
  if (!store.state.auth.loggedIn) {
    redirect('/login')
  }
}
```

```ts
// Nuxt 3: وسيط قائم على التركيبات
export default defineNuxtRouteMiddleware(() => {
  const { loggedIn } = useAuth()
  if (!loggedIn.value) {
    return navigateTo('/login')
  }
})
```

Nuxt 3 أيضًا يميز بين وسيط المسار (يعمل على التنقل، يوجد في `middleware/`) ووسيط الخادم (يعمل على كل طلب HTTP، يوجد في `server/middleware/`).

## إدارة الحالة

```ts
// Nuxt 2: مخزن Vuex مع الطفرات
export const state = () => ({ count: 0 })
export const mutations = {
  INCREMENT(state) {
    state.count++
  }
}
export const actions = {
  increment({ commit }) {
    commit('INCREMENT')
  }
}
```

```ts
// Nuxt 3: مخزن Pinia (أو useState للحالات البسيطة)
export const useCounterStore = defineStore('counter', () => {
  const count = ref(0)
  function increment() {
    count.value++
  }
  return { count, increment }
})

// أو لحالة مشتركة بسيطة بدون Pinia:
const count = useState('count', () => 0)
```

الطفرات اختفت. الإجراءات تعدل الحالة مباشرة. `useState` آمن لـ SSR (على عكس `ref` عادي في نطاق الوحدة، الذي يتسرب بين الطلبات).

## الاستيرادات التلقائية

Nuxt 2 استورد المكونات تلقائيًا من دليل `components/` لكن لا شيء آخر. Nuxt 3 يستورد كل شيء تلقائيًا:

- APIs Vue (`ref`، `computed`، `watch`، `onMounted`)
- تركيبات Nuxt (`useFetch`، `useRoute`، `useState`، `navigateTo`)
- تركيباتك من `composables/`
- أدواتك من `utils/`
- أدوات الخادم من `server/utils/`
- المكونات من `components/`

لا حاجة لاستيرادات يدوية. TypeScript لا يزال يوفر فحصًا كاملاً للأنواع وإكمالًا تلقائيًا عبر `.nuxt/imports.d.ts` المولد.

## TypeScript

Nuxt 2 دعم TypeScript عبر `@nuxt/typescript-build`، الذي تطلب تكوينًا إضافيًا وكانت تغطية الأنواع غير كاملة. Nuxt 3 هو TypeScript أولاً:

```ts
// nuxt.config.ts — إعداد TypeScript خارج الصندوق
export default defineNuxtConfig({
  modules: ['@pinia/nuxt'],
  runtimeConfig: {
    apiSecret: '',
    public: {
      apiBase: ''
    }
  }
})
```

يتم إنشاء الأنواع تلقائيًا للمسارات والوسائط والإضافات والمكونات والتركيبات. لا حاجة لإعداد.

## التقديم الهجين

Nuxt 2 كان إما SSR كامل أو ثابت كامل (`nuxt generate`). Nuxt 3 يدعم قواعد تقديم لكل مسار:

```ts
export default defineNuxtConfig({
  routeRules: {
    '/': { prerender: true },
    '/dashboard/**': { ssr: false },
    '/blog/**': { isr: 3600 },
    '/api/**': { cors: true }
  }
})
```

صفحات مختلفة في نفس التطبيق يمكنها استخدام SSR أو SSG أو ISR أو تقديم جانب العميل فقط. Nuxt 2 لم يستطع فعل هذا.

## تأليف الوحدات

```ts
// Nuxt 2: وحدة مع خطافات
export default function MyModule() {
  this.nuxt.hook('build:before', () => {
    /* ... */
  })
  this.addPlugin({ src: resolve(__dirname, 'plugin.js') })
}
```

```ts
// Nuxt 3: API @nuxt/kit
import { defineNuxtModule, addPlugin, createResolver } from '@nuxt/kit'

export default defineNuxtModule({
  meta: { name: 'my-module' },
  setup(options, nuxt) {
    const { resolve } = createResolver(import.meta.url)
    addPlugin(resolve('./runtime/plugin'))
  }
})
```

`@nuxt/kit` يوفر مساعدات مقيدة بالأنواع (`addPlugin`، `addComponent`، `addImports`، `addServerHandler`) التي تحل محل طرق `this.addX` المخصصة من Nuxt 2.

انظر أيضًا: [ما هي نقاط الاحتكاك عند الهجرة من Nuxt 2 إلى Nuxt 3؟](/ar/q/nuxt2-to-nuxt3-friction) · [كيف تعمل الاستيرادات التلقائية في Nuxt؟](/ar/q/nuxt-auto-imports) · [ما هي أوضاع التقديم في Nuxt؟](/ar/q/nuxt-rendering-modes)

## المراجع

- [الهجرة من Nuxt 2 إلى Nuxt 3](https://nuxt.com/docs/migration/overview) - وثائق Nuxt
- [مقدمة](https://nuxt.com/docs/getting-started/introduction) - وثائق Nuxt 3
- [دليل مؤلف الوحدة](https://nuxt.com/docs/guide/going-further/modules) - وثائق Nuxt
