---
order: 166
title: 'ما هي نقاط الاحتكاك الرئيسية عند الهجرة من Nuxt 2 إلى Nuxt 3؟'
difficulty: 'advanced'
tags: ['nuxt', 'migration', 'pinia', 'vueuse', 'vuex', 'provide-inject']
summary: 'الاحتكاك الرئيسي: Vuex إلى Pinia، asyncData إلى تركيبات، النظام البيئي للطرف الثالث المكسور، ومشاكل تفاعل Composition API.'
---

هناك أربعة محاور للاحتكاك: إدارة الحالة (Vuex إلى Pinia يتطلب إعادة تفكير في تدفق البيانات، وليس فقط بناء الجملة)، جلب البيانات (asyncData/fetch إلى تركيبات)، النظام البيئي (مكتبات الطرف الثالث بدون دعم Vue 3)، وتحول Composition API (اتفاقيات الفريق، فقدان `this`، مشاكل تفاعل جديدة). يجب أن تكون الهجرة تدريجية، ومن الأفضل استخدام Nuxt Bridge كخطوة وسيطة.

## 1. Vuex إلى Pinia

هذا ليس بحثًا واستبدالًا. النموذج العقلي بأكمله يتغير:

```ts
// Nuxt 2: Vuex مع الطفرات، وحدات ذات نطاق أسماء
// store/user.js
export const state = () => ({ user: null })
export const mutations = {
  SET_USER(state, user) {
    state.user = user
  }
}
export const actions = {
  async fetchUser({ commit }, id) {
    const user = await this.$axios.$get(`/users/${id}`)
    commit('SET_USER', user)
  }
}
```

```ts
// Nuxt 3: مخزن Pinia
// stores/user.ts
export const useUserStore = defineStore('user', () => {
  const user = ref<User | null>(null)

  async function fetchUser(id: number) {
    user.value = await $fetch(`/api/users/${id}`)
  }

  return { user, fetchUser }
})
```

ما يتغير:

- الطفرات اختفت. الإجراءات تعدل الحالة مباشرة.
- الوحدات ذات النطاق تصبح مخازن مستقلة تستورد بعضها البعض.
- `this.$store.dispatch('user/fetchUser', id)` يصبح `useUserStore().fetchUser(id)`.
- أسماء الإجراءات القائمة على النصوص تصبح استدعاءات دوال مقيدة بالأنواع.
- المخزن لم يعد مفردًا عالميًا بهيكل صارم، بل هو تركيبة.

الاحتكاك تنظيمي: كل مكون استخدم `this.$store` أو `mapState`/`mapGetters` يحتاج إعادة كتابة.

## 2. جلب البيانات

كل نمط جلب بيانات يتغير:

```ts
// Nuxt 2: asyncData يستقبل كائن سياق
export default {
  async asyncData({ $axios, params, error }) {
    try {
      const user = await $axios.$get(`/users/${params.id}`)
      return { user }
    } catch (e) {
      error({ statusCode: 404 })
    }
  }
}
```

```vue
<!-- Nuxt 3: تركيبات في script setup -->
<script setup>
const route = useRoute()
const { data: user, error } = await useFetch(`/api/users/${route.params.id}`)
</script>
```

<PlaygroundLink code="<script setup>
const route = useRoute()
const { data: user, error } = await useFetch(`/api/users/${route.params.id}`)
</script>" />

ما يتغير:

- `asyncData` و `fetch` (خيار مكون Nuxt 2) غير موجودين.
- كائن `context` (`{ $axios, store, redirect, error }`) اختفى. كل قدرة الآن هي تركيبة منفصلة (`useRoute`، `useRouter`، `navigateTo`، `useFetch`).
- `$axios` عادة ما يُستبدل بـ `$fetch` (مدمج في Nuxt 3 عبر ofetch).
- معالجة الأخطاء تستخدم `createError` أو المرجع `error` من `useFetch`.

## 3. الوسائط

```ts
// Nuxt 2: قائم على السياق
export default function ({ store, redirect }) {
  if (!store.state.auth.loggedIn) {
    redirect('/login')
  }
}
```

```ts
// Nuxt 3: قائم على التركيبات
export default defineNuxtRouteMiddleware(() => {
  const { loggedIn } = useAuth()
  if (!loggedIn.value) {
    return navigateTo('/login')
  }
})
```

معامل `context` يختفي تمامًا. تستخدم التركيبات بدلاً منه. `redirect()` يصبح `navigateTo()`. وسيط الخادم الآن مفهوم منفصل في `server/middleware/`.

## 4. الإضافات

```ts
// Nuxt 2: حقن في السياق
export default function ({ app }, inject) {
  inject('analytics', new Analytics())
}
// الاستخدام: this.$analytics.track(...)
```

```ts
// Nuxt 3: توفير عبر nuxtApp
export default defineNuxtPlugin((nuxtApp) => {
  const analytics = new Analytics()
  nuxtApp.provide('analytics', analytics)
})
// الاستخدام: const { $analytics } = useNuxtApp()
```

كل إضافة استخدمت `inject` تحتاج إعادة كتابة. المكونات التي وصلت إلى القيم المحقونة عبر `this.$something` تستخدم الآن `useNuxtApp()`.

## 5. النظام البيئي للطرف الثالث

العديد من مكتبات Vue 2 / Nuxt 2 لم تنجُ من الانتقال:

| المكتبة                  | الحالة                                                               |
| ------------------------ | -------------------------------------------------------------------- |
| `vue-class-component`    | ميتة، لا يوجد بديل لـ Vue 3                                            |
| `vue-property-decorator` | ميتة                                                                 |
| `vuetify@2`              | Vuetify 3 موجود لكن الهجرة استغرقت سنوات                        |
| `@nuxtjs/axios`          | تم استبداله بـ `$fetch` المدمج                                        |
| `@nuxtjs/auth`           | لا توجد نسخة رسمية لـ Nuxt 3، استخدم `sidebase/nuxt-auth` أو ابنِ مخصصًا |
| وحدات `nuxt-community` | بعضها هاجر، الكثير مهجور                                        |

تحتاج إلى مراجعة كل تبعية مبكرًا. بعضها له بدائل لـ Nuxt 3، بعضها يحتاج استبدالاً، بعضها يحتاج إعادة تنفيذ مخصص.

## 6. مشاكل تفاعل Composition API

المطورون القادمون من Options API يواجهون مشاكل جديدة:

- نسيان `.value` على الـ refs (الخطأ الأكثر شيوعًا)
- تفكيك كائنات `reactive()` يفقد التفاعل (تحتاج `toRefs()`)
- `this` غير موجود في `<script setup>`
- سلوك `watch` يختلف (مصدر صريح مطلوب مقابل مراقبي النصوص في Options API)
- `computed` يُرجع ref، وليس قيمة عادية

## استراتيجية الهجرة

النهج الموصى به تدريجي، وليس إعادة كتابة كبيرة:

1. **Nuxt Bridge أولاً**: ثبّت `@nuxt/bridge` في مشروع Nuxt 2 الخاص بك. هذا يعطيك وقت تشغيل Vue 3 مع APIs Nuxt 3 (`useFetch`، `useState`، `defineNuxtPlugin`) مع الحفاظ على تشغيل كودك الحالي.

2. **هاجر إدارة الحالة**: Vuex إلى Pinia. يمكن أن يحدث هذا أثناء وجودك على Bridge.

3. **هاجر المكونات تدريجيًا**: حوّل من Options API إلى `<script setup>` مكونًا واحدًا في كل مرة. كلا الأسلوبين يعملان جنبًا إلى جنب.

4. **هاجر جلب البيانات**: استبدل `asyncData`/`fetch` بـ `useFetch`/`useAsyncData`.

5. **هاجر الوسائط والإضافات**: استبدل أنماط `context` بالتركيبات.

6. **هاجر الوحدات**: أعد الكتابة باستخدام `@nuxt/kit` إذا كان لديك وحدات مخصصة.

7. **أزل Bridge**: انتقل إلى Nuxt 3 كامل، حدّث `nuxt.config.ts`، قم بتشغيل اختبار نهائي.

8. **أزل APIs المهملة**: `$listeners`، `$on`/`$off` ناقل الأحداث، الفلاتر، `$set`/`$delete`.

الاختبار في كل خطوة أمر بالغ الأهمية. أضف اختبارات e2e للتدفقات الحرجة قبل بدء الهجرة حتى يكون لديك شبكة أمان.

انظر أيضًا: [ما هي الاختلافات بين Nuxt 2 و Nuxt 3؟](/ar/q/nuxt2-vs-nuxt3) · [كيف تعمل الاستيرادات التلقائية في Nuxt؟](/ar/q/nuxt-auto-imports) · [كيف يعمل جلب البيانات في Nuxt؟](/ar/q/nuxt-data-fetching)

## المراجع

- [الهجرة من Nuxt 2 إلى Nuxt 3](https://nuxt.com/docs/migration/overview) - وثائق Nuxt
- [Nuxt Bridge](https://nuxt.com/docs/bridge/overview) - وثائق Nuxt
- [الإعدادات](https://nuxt.com/docs/migration/configuration) - وثائق Nuxt
