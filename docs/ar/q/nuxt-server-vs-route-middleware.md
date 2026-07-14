---
order: 161
title: 'ما الفرق بين وسيط الخادم ووسيط المسار في Nuxt؟'
difficulty: 'intermediate'
tags: ['nuxt']
summary: 'وسيط الخادم يعمل على كل طلب HTTP في Nitro. وسيط المسار يعمل على تنقلات الصفحة في Vue مع الوصول إلى التركيبات.'
---

يعملان في طبقات مختلفة تمامًا. وسيط الخادم يعمل على كل طلب HTTP يصل إلى خادم Nitro (قبل مسارات API، قبل تقديم الصفحة). وسيط المسار يعمل على تنقلات الصفحة (من جانب الخادم أثناء SSR ومن جانب العميل أثناء تنقل SPA). وسيط الخادم يتعامل مع اهتمامات مستوى HTTP مثل CORS والتسجيل ورؤوس المصادقة. وسيط المسار يتعامل مع اهتمامات مستوى الصفحة مثل التحكم في الوصول وإعادة التوجيه.

## وسيط الخادم

يوجد في `server/middleware/`. يعمل على خادم Nitro لكل طلب وارد، بما في ذلك مسارات API وطلبات الصفحات والأصول الثابتة.

```ts
// server/middleware/log.ts
export default defineEventHandler((event) => {
  console.log(`[${event.method}] ${getRequestURL(event).pathname}`)
})
```

```ts
// server/middleware/auth-header.ts
export default defineEventHandler((event) => {
  const token = getCookie(event, 'auth_token')
  if (token) {
    event.context.user = verifyToken(token)
  }
})
```

وسيط الخادم لا يعيد استجابة (إلا إذا كان يريد حظر الطلب). يعالج الطلب ويمرره إلى المعالج التالي. يتم تحديد ترتيب التنفيذ من خلال تسمية الملف.

### حالات الاستخدام النموذجية

- تسجيل الطلبات
- رؤوس CORS
- تحليل رموز المصادقة من ملفات تعريف الارتباط/الرؤوس وإرفاقها بالسياق
- تحديد معدل الطلبات
- توليد معرف الطلب

## وسيط المسار

يوجد في `middleware/`. يعمل أثناء تنقل الصفحة على كل من الخادم (التحميل الأولي SSR) والعميل (التنقلات اللاحقة). لديه access إلى تركيبات Vue ووقت تشغيل Nuxt.

```ts
// middleware/auth.ts
export default defineNuxtRouteMiddleware((to, from) => {
  const { loggedIn } = useAuth()

  if (!loggedIn.value) {
    return navigateTo('/login')
  }
})
```

### ثلاثة أنواع من وسيط المسار

**الوسيط المُسمى**: معرّف في `middleware/`، يُطبق على صفحات محددة عبر `definePageMeta`:

```ts
// middleware/admin.ts
export default defineNuxtRouteMiddleware(() => {
  const { user } = useAuth()
  if (user.value?.role !== 'admin') {
    return navigateTo('/')
  }
})
```

```vue
<!-- pages/admin.vue -->
<script setup>
definePageMeta({
  middleware: 'admin'
})
</script>
```

**الوسيط المضمن**: معرّف مباشرة في الصفحة، غير قابل لإعادة الاستخدام:

```vue
<script setup>
definePageMeta({
  middleware: [
    function (to, from) {
      if (to.query.token !== 'valid') {
        return abortNavigation()
      }
    }
  ]
})
</script>
```

**الوسيط العام**: أضف لاحقة `.global` إلى اسم الملف. يعمل على كل تنقل صفحة بدون الحاجة إلى `definePageMeta`:

```ts
// middleware/analytics.global.ts
export default defineNuxtRouteMiddleware((to) => {
  trackPageView(to.fullPath)
})
```

## مقارنة جنبًا إلى جنب

|                         | وسيط الخادم            | وسيط المسار                       |
| ----------------------- | ---------------------------- | -------------------------------------- |
| الموقع                | `server/middleware/`         | `middleware/`                          |
| يعمل على                 | كل طلب HTTP           | تنقلات الصفحة                       |
| البيئة             | الخادم فقط (Nitro)          | الخادم (SSR) + العميل (تنقل SPA) |
| لديه access إلى           | `event` (كائن حدث H3)    | `to`، `from` (مسارات Vue Router)       |
| يمكن استخدام تركيبات Vue | لا                           | نعم                                    |
| يمكن استخدام `navigateTo`    | لا (استخدم `sendRedirect`)      | نعم                                    |
| يمكن قراءة ملفات تعريف الارتباط        | `getCookie(event, name)`     | `useCookie(name)`                      |
| يمنع مسارات API       | نعم                          | لا (يؤثر فقط على الصفحات)                |
| الاستخدام النموذجي             | CORS، تسجيل، تحليل الرموز | حراس المصادقة، إعادة التوجيه، التحليلات      |

## كيف يتفاعلان أثناء SSR

عند تحميل صفحة SSR أولي، يعمل كلا الطبقتين بالتسلسل:

```
المتصفح يطلب /dashboard
  → وسيط الخادم يعمل (تسجيل، تحليل رمز المصادقة)
    → Nitro يوجه الطلب إلى عارض الصفحة
      → وسيط المسار يعمل (التحقق من المصادقة، السماح/إعادة التوجيه)
        → مكون الصفحة يُعرض
          → HTML يُرسل إلى المتصفح
```

أثناء تنقل من جانب العميل (النقر على `<NuxtLink>`):

```
المستخدم ينقر على رابط إلى /dashboard
  → وسيط المسار يعمل في المتصفح (التحقق من المصادقة، السماح/إعادة التوجيه)
    → مكون الصفحة يُعرض على العميل
    (وسيط الخادم غير مشارك — لا يوجد طلب HTTP للصفحة)
```

<img src="/diagrams/en/nuxt-server-vs-route.svg" alt="مخطط معماري يوضح أن وسيط الخادم يعمل على التحميل الأولي SSR بينما وسيط المسار يعمل على كل من SSR وتنقل العميل" style="max-width: 100%;" />

## خطأ شائع: استخدام وسيط المسار لحماية API

```ts
// middleware/auth.ts
export default defineNuxtRouteMiddleware(() => {
  const { loggedIn } = useAuth()
  if (!loggedIn.value) return navigateTo('/login')
})
```

هذا يحمي صفحة `/dashboard` من المستخدمين غير المصادق عليهم. لكنه لا يحمي `/api/dashboard-data`. يمكن لأي شخص استدعاء نقطة نهاية API مباشرة. احمِ مسارات API باستخدام وسيط الخادم أو فحوصات جانب الخادم:

```ts
// server/middleware/api-auth.ts
export default defineEventHandler((event) => {
  if (getRequestURL(event).pathname.startsWith('/api/admin')) {
    const user = event.context.user
    if (!user || user.role !== 'admin') {
      throw createError({ statusCode: 403, statusMessage: 'ممنوع' })
    }
  }
})
```

احمِ البيانات دائمًا في طبقة API، وليس فقط في طبقة الصفحة.

انظر أيضًا: [ما هو وسيط Nuxt؟](/ar/q/nuxt-middleware) · [كيف تنفذ المصادقة في Nuxt؟](/ar/q/nuxt-authentication) · [كيف تعمل مسارات خادم Nitro؟](/ar/q/nuxt-nitro-server-routes)

## المراجع

- [دليل middleware/](https://nuxt.com/docs/guide/directory-structure/middleware) - وثائق Nuxt
- [دليل server/middleware/](https://nuxt.com/docs/guide/directory-structure/server#server-middleware) - وثائق Nuxt
- [وسيط المسار](https://nuxt.com/docs/getting-started/routing#route-middleware) - وثائق Nuxt
