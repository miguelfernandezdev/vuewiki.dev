---
order: 152
title: 'ما هي وسائط Nuxt وكيف تعمل؟'
difficulty: 'intermediate'
tags: ['nuxt', 'vue-router']
summary: 'وسيط المسار يحمي تنقلات الصفحة (المصادقة، إعادة التوجيه). وسيط الخادم يتعامل مع اهتمامات HTTP (CORS، التسجيل) قبل تشغيل Vue.'
---

Nuxt لديه نوعان من الوسائط تعمل في طبقات مختلفة. وسيط المسار يعمل في Vue قبل عرض الصفحة (العميل والخادم). وسيط الخادم يعمل في Nitro قبل أن يصل الطلب إلى Vue على الإطلاق.

## وسيط المسار

وسيط المسار يعترض التنقل. استخدمه للمصادقة وإعادة التوجيه وحراس مستوى الصفحة.

### الوسيط المسّمى

أنشئ ملفًا في `middleware/` وطبقه على صفحات محددة:

```ts
// middleware/auth.ts
export default defineNuxtRouteMiddleware((to, from) => {
  const { loggedIn } = useUserSession()

  if (!loggedIn.value) {
    return navigateTo('/login')
  }
})
```

```vue
<!-- pages/dashboard.vue -->
<script setup>
definePageMeta({
  middleware: 'auth'
})
</script>
```

تطبيق وسائط متعددة بالترتيب:

```vue
<script setup>
definePageMeta({
  middleware: ['auth', 'admin']
})
</script>
```

### الوسيط العام

أضف `.global` إلى اسم الملف. يعمل على كل تغيير مسار دون الحاجة إلى `definePageMeta`:

```ts
// middleware/analytics.global.ts
export default defineNuxtRouteMiddleware((to, from) => {
  if (import.meta.client) {
    trackPageView(to.fullPath)
  }
})
```

### الوسيط المضمن

عرّف الوسيط مباشرة في الصفحة لمنطق لمرة واحدة:

```vue
<script setup>
definePageMeta({
  middleware: [
    function (to, from) {
      if (to.query.legacy) {
        return navigateTo(to.path, { replace: true })
      }
    }
  ]
})
</script>
```

### ما يمكنك إرجاعه

| القيمة المعادة             | التأثير                                  |
| ------------------------ | --------------------------------------- |
| لا شيء (`undefined`)    | متابعة التنقل                     |
| `navigateTo('/path')`    | إعادة توجيه إلى مسار آخر               |
| `abortNavigation()`      | إلغاء التنقل، البقاء في الصفحة الحالية |
| `abortNavigation(error)` | إلغاء وإظهار صفحة الخطأ              |

## وسيط الخادم

وسيط الخادم يعمل في طبقة Nitro، قبل أن يعالج Vue الطلب. يتعامل مع طلبات HTTP الخام، مشابه لوسيط Express.

```ts
// server/middleware/log.ts
export default defineEventHandler((event) => {
  console.log(`${event.method} ${getRequestURL(event)}`)
  // لا تُرجع أي شيء — يسمح بمواصلة الطلب
})
```

```ts
// server/middleware/cors.ts
export default defineEventHandler((event) => {
  setResponseHeaders(event, {
    'Access-Control-Allow-Origin': '*',
    'Access-Control-Allow-Methods': 'GET, POST, PUT, DELETE'
  })

  if (event.method === 'OPTIONS') {
    event.node.res.statusCode = 204
    event.node.res.end()
  }
})
```

ملفات وسيط الخادم في `server/middleware/` تعمل على كل طلب خادم تلقائيًا. لست بحاجة إلى تسجيلها.

## وسيط المسار مقابل وسيط الخادم

|                            | وسيط المسار                  | وسيط الخادم                     |
| -------------------------- | --------------------------------- | ------------------------------------- |
| الموقع                   | `middleware/`                     | `server/middleware/`                  |
| يعمل في                    | Vue (العميل + الخادم)             | Nitro (الخادم فقط)                   |
| لديه وصول إلى              | تركيبات Vue، المسار، المخازن    | طلب/استجابة HTTP خام             |
| استخدم لـ                    | حراس المصادقة، إعادة التوجيه، التحليلات | CORS، التسجيل، الرؤوس، تحديد المعدل |
| يطبق على                 | صفحات محددة أو بشكل عام        | جميع طلبات الخادم                   |
| يمكن إعادة التوجيه إلى مسارات Vue | نعم (`navigateTo`)                | لا (إعادة توجيه HTTP فقط)              |

<img src="/diagrams/en/nuxt-middleware.svg" alt="مخططان يوضحان مقارنة بين مساري وسيط خادم Nuxt ووسيط المسار" style="max-width: 100%;" />

انظر أيضًا: [ما الفرق بين وسيط الخادم ووسيط المسار؟](/ar/q/nuxt-server-vs-route-middleware) · [كيف تنفذ المصادقة في Nuxt؟](/ar/q/nuxt-authentication) · [كيف يعمل Vue Router؟](/ar/q/vue-router-navigation-guards)

## المراجع

- [دليل middleware/](https://nuxt.com/docs/guide/directory-structure/middleware) - وثائق Nuxt
- [دليل server/middleware/](https://nuxt.com/docs/guide/directory-structure/server#server-middleware) - وثائق Nuxt
- [وسيط المسار](https://nuxt.com/docs/getting-started/routing#route-middleware) - وثائق Nuxt
