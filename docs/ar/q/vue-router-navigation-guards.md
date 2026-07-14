---
order: 103
title: 'كيف يعمل Vue Router وما هي حراس التنقل؟'
difficulty: 'intermediate'
tags: ['vue-router']
summary: 'Vue Router يربط عناوين URL بالمكونات. حراس التنقل (beforeEach, beforeEnter, beforeRouteLeave) يتيحون لك التحكم في الوصول، إعادة التوجيه، أو إلغاء التنقلات.'
---

Vue Router يربط مسارات URL بالمكونات. عندما يتغير URL، Vue Router يعرض المكون المطابق دون إعادة تحميل كاملة للصفحة. حراس التنقل هم خطافات تُشغّل قبل أو أثناء أو بعد كل تنقل، مما يتيح لك التحكم في الوصول، إلغاء التنقلات، أو تشغيل تأثيرات جانبية.

## الإعداد الأساسي

```ts
import { createRouter, createWebHistory } from 'vue-router'

const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/', component: () => import('./views/Home.vue') },
    {
      path: '/dashboard',
      component: () => import('./views/Dashboard.vue'),
      meta: { requiresAuth: true }
    },
    {
      path: '/:pathMatch(.*)*',
      component: () => import('./views/NotFound.vue')
    }
  ]
})
```

`createWebHistory()` يستخدم واجهة History API للمتصفح لعناوين URL نظيفة (`/dashboard`). `createWebHashHistory()` يستخدم عناوين URL قائمة على التجزئة (`/#/dashboard`) للبيئات التي لا تحتوي على إعادة كتابة URL من جانب الخادم.

كل `() => import(...)` هو استيراد ديناميكي ينشئ جزء JavaScript منفصل، يُحمّل فقط عندما يتنقل المستخدم إلى ذلك المسار.

## حراس التنقل

الحراس يعترضون التنقلات على ثلاثة مستويات: عام، لكل مسار، وداخل المكون.

### الحراس العامة

تُشغّل على كل تنقل في التطبيق:

```ts
router.beforeEach((to, from) => {
  if (to.meta.requiresAuth && !isAuthenticated()) {
    return { path: '/login', query: { redirect: to.fullPath } }
  }
})
```

إرجاع كائن مسار يعيد التوجيه. إرجاع `false` يلغي التنقل. إرجاع لا شيء (أو `true`) يسمح به.

### حراس لكل مسار

تُشغّل فقط لمسار محدد:

```ts
const routes = [
  {
    path: '/admin',
    component: () => import('./views/Admin.vue'),
    beforeEnter: (to, from) => {
      if (!isAdmin()) return { path: '/' }
    }
  }
]
```

### حراس داخل المكون

تُشغّل داخل المكون الذي يتم التنقل إليه أو منه:

```vue
<script setup>
import { onBeforeRouteLeave, onBeforeRouteUpdate } from 'vue-router'

onBeforeRouteLeave((to, from) => {
  if (hasUnsavedChanges.value) {
    return confirm('المغادرة بدون حفظ؟')
  }
})

onBeforeRouteUpdate((to, from) => {
  // نفس المكون، معاملات مختلفة (مثل /users/1 → /users/2)
  loadUser(to.params.id)
})
</script>
```

<PlaygroundLink code="<script setup>
import { onBeforeRouteLeave, onBeforeRouteUpdate } from 'vue-router'
&#10;onBeforeRouteLeave((to, from) => {
  if (hasUnsavedChanges.value) {
    return confirm('Leave without saving?')
  }
})
&#10;onBeforeRouteUpdate((to, from) => {
  // same component, different params (e.g. /users/1 → /users/2)
  loadUser(to.params.id)
})
</script>" />

## ترتيب تنفيذ الحراس

عند التنقل من `/a` إلى `/b`:

<img src="/diagrams/en/navigation-guards.svg" alt="مخطط انسيابي يوضح ترتيب تنفيذ حراس التنقل في Vue Router من onBeforeRouteLeave إلى afterEach" style="max-width: 100%;" />

1. `onBeforeRouteLeave` في المكون الذي يتم مغادرته
2. `router.beforeEach` (عام)
3. `beforeEnter` على المسار الهدف (لكل مسار)
4. `onBeforeRouteUpdate` إذا كان يعيد استخدام مكون
5. `router.beforeResolve` (عام، بعد حل المكونات غير المتزامنة)
6. تأكيد التنقل
7. `router.afterEach` (عام، لا يمكن الإلغاء)

## بيانات المسار الوصفية

أرفق بيانات عشوائية بالمسارات عبر `meta`. الحراس والمكونات يمكنهم قراءتها:

```ts
const routes = [
  {
    path: '/settings',
    component: () => import('./views/Settings.vue'),
    meta: { requiresAuth: true, title: 'الإعدادات' }
  }
]

router.afterEach((to) => {
  document.title = (to.meta.title as string) ?? 'تطبيقي'
})
```

## الأنماط الشائعة

| الاحتياج                                    | الحارس               | أين         |
| --------------------------------------- | -------------------- | ------------ |
| حماية المسارات المصادق عليها            | `beforeEach`         | عام       |
| منع مغادرة النماذج غير المحفوظة           | `onBeforeRouteLeave` | داخل المكون |
| إعادة توجيه عناوين URL قديمة              | `beforeEnter`        | لكل مسار    |
| تتبع التحليلات/الصفحات                    | `afterEach`          | عام       |
| تعيين عنوان الصفحة                        | `afterEach`          | عام       |
| انتظار البيانات غير المتزامنة قبل عرض الصفحة | `beforeResolve`      | عام       |

انظر أيضًا: [كيف تنفذ المصادقة مع Vue Router؟](/ar/q/auth-with-vue-router) · [كيف يعمل التوجيه القائم على الملفات في Nuxt؟](/ar/q/nuxt-file-based-routing) · [كيف تنفذ التحميل البطيء؟](/ar/q/lazy-loading-code-splitting)

## المراجع

- [حراس التنقل](https://router.vuejs.org/guide/advanced/navigation-guards.html) - وثائق Vue Router
- [حقول البيانات الوصفية للمسار](https://router.vuejs.org/guide/advanced/meta.html) - وثائق Vue Router
- [البدء](https://router.vuejs.org/guide/) - وثائق Vue Router
