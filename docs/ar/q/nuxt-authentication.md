---
order: 164
title: 'كيف تتعامل مع المصادقة (authentication) في Nuxt 3؟'
difficulty: 'advanced'
tags: ['nuxt', 'architecture']
summary: 'اجمع بين useAuth composable، وإضافة لتهيئة الجلسة، و middleware للمسار لحماية الصفحات، وملفات تعريف الارتباط (cookies) بدلاً من localStorage لتخزين الرموز بشكل آمن مع SSR.'
---

النمط القياسي يستخدم أربعة أجزاء تعمل معًا: composable باسم `useAuth` يعرض حالة المصادقة والدوال، وإضافة تهيئ جلسة المستخدم عند بدء التطبيق، و middleware للمسار يحمي الصفحات، و middleware للخادم يحمي مسارات API. تُخزّن الرموز في ملفات تعريف الارتباط (cookies) وليس localStorage لأن ملفات تعريف الارتباط متاحة أثناء SSR.

<img src="/diagrams/en/nuxt-authentication.svg" alt="مخطط تسلسل يوضح تدفق المصادقة في Nuxt عبر route middleware و useAuth composable والتحقق من الخادم" style="max-width: 100%;" />

## لماذا cookies وليس localStorage

localStorage غير موجود على الخادم. أثناء SSR، يحتاج الخادم لمعرفة هوية المستخدم لعرض محتوى مخصص وحماية الصفحات. ملفات تعريف الارتباط تُرسل مع كل طلب HTTP، لذا يمكن للخادم قراءتها أثناء SSR واستدعاءات API.

```ts
// composables/useAuth.ts
export function useAuth() {
  const user = useState<User | null>('auth-user', () => null)
  const token = useCookie('auth-token', {
    maxAge: 60 * 60 * 24 * 7, // 7 أيام
    sameSite: 'lax',
    secure: true
  })

  const loggedIn = computed(() => !!user.value)

  async function login(email: string, password: string) {
    const response = await $fetch<{ user: User }>('/api/auth/login', {
      method: 'POST',
      body: { email, password }
    })
    // لا حاجة لتعيين token.value يدويًا — الخادم يعينه عبر
    // setCookie، و useCookie('auth-token') يلتقطه تلقائيًا
    user.value = response.user
  }

  async function logout() {
    await $fetch('/api/auth/logout', { method: 'POST' })
    token.value = null
    user.value = null
    navigateTo('/login')
  }

  async function fetchUser() {
    if (!token.value) {
      user.value = null
      return
    }
    try {
      user.value = await $fetch<User>('/api/auth/me')
    } catch {
      token.value = null
      user.value = null
    }
  }

  return { user, token, loggedIn, login, logout, fetchUser }
}
```

`useCookie` آمن مع SSR: يقرأ من ترويسات الطلب على الخادم ومن `document.cookie` على العميل. `useState` يضمن عدم تسرب حالة المستخدم بين الطلبات على الخادم.

## الإضافة: تهيئة الجلسة عند بدء التطبيق

```ts
// plugins/auth.ts
export default defineNuxtPlugin(async () => {
  const { fetchUser } = useAuth()
  await fetchUser()
})
```

هذا يعمل مرة واحدة عند بدء التطبيق (على كل من الخادم والعميل). إذا كان لدى المستخدم ملف تعريف ارتباط رمز صالح، `fetchUser` يحمل ملفه الشخصي. إذا كان الرمز منتهي الصلاحية أو غير صالح، يمسح حالة المصادقة.

## Middleware للمسار: حماية الصفحات

```ts
// middleware/auth.ts
export default defineNuxtRouteMiddleware(() => {
  const { loggedIn } = useAuth()

  if (!loggedIn.value) {
    return navigateTo('/login')
  }
})
```

```ts
// middleware/guest.ts (يعيد توجيه المستخدمين المسجلين من صفحة تسجيل الدخول)
export default defineNuxtRouteMiddleware(() => {
  const { loggedIn } = useAuth()

  if (loggedIn.value) {
    return navigateTo('/dashboard')
  }
})
```

طبّقها على الصفحات باستخدام `definePageMeta`:

```vue
<!-- pages/dashboard.vue -->
<script setup>
definePageMeta({ middleware: 'auth' })
</script>
```

```vue
<!-- pages/login.vue -->
<script setup>
definePageMeta({ middleware: 'guest' })
</script>
```

## Middleware للخادم: حماية مسارات API

Middleware للمسار يحمي الصفحات فقط. أي شخص يمكنه استدعاء `/api/admin/users` مباشرة. احمِ البيانات في طبقة الخادم:

```ts
// server/middleware/auth.ts
export default defineEventHandler((event) => {
  const url = getRequestURL(event).pathname

  if (!url.startsWith('/api/') || url.startsWith('/api/auth/')) {
    return // تخطى المسارات غير API ونقاط API العامة
  }

  const token = getCookie(event, 'auth-token')
  if (!token) {
    throw createError({ statusCode: 401, statusMessage: 'غير مصرح' })
  }

  try {
    event.context.user = verifyJWT(token)
  } catch {
    throw createError({ statusCode: 401, statusMessage: 'رمز غير صالح' })
  }
})
```

الآن كل مسار API يمكنه الوصول إلى المستخدم المصادق من خلال `event.context.user`:

```ts
// server/api/auth/me.get.ts
export default defineEventHandler((event) => {
  const user = event.context.user
  if (!user) throw createError({ statusCode: 401 })
  return user
})
```

## مسارات API للخادم: تسجيل الدخول والخروج

```ts
// server/api/auth/login.post.ts
export default defineEventHandler(async (event) => {
  const { email, password } = await readBody(event)

  const user = await findUserByEmail(email)
  if (!user || !(await verifyPassword(password, user.passwordHash))) {
    throw createError({ statusCode: 401, statusMessage: 'بيانات اعتماد غير صالحة' })
  }

  const token = signJWT({ userId: user.id, role: user.role })

  // غير httpOnly — composable العميل (useCookie) يقرأ ويكتب
  // ملف تعريف الارتباط هذا مباشرة. إذا كنت تحتاج cookies httpOnly لحماية أفضل
  // من XSS، يجب على الخادم إدارة جميع عمليات الوصول إلى cookies ويجب
  // على العميل التحقق من حالة المصادقة عبر نقطة نهاية خادم
  // (مثل /api/auth/me) بدلاً من قراءة cookie باستخدام useCookie.
  setCookie(event, 'auth-token', token, {
    secure: true,
    sameSite: 'lax',
    maxAge: 60 * 60 * 24 * 7
  })

  return {
    user: { id: user.id, name: user.name, email: user.email, role: user.role }
  }
})
```

```ts
// server/api/auth/logout.post.ts
export default defineEventHandler((event) => {
  deleteCookie(event, 'auth-token')
  return { ok: true }
})
```

لأن composable العميل `useCookie('auth-token')` يقرأ ويكتب ملف تعريف الارتباط مباشرة (لتسجيل الدخول، الخروج، وفحص `loggedIn`)، يجب ألا يكون cookie من نوع `httpOnly`. cookie من نوع `httpOnly` لا يمكن الوصول إليه بواسطة JavaScript على الإطلاق، لذلك `useCookie` سيقرأ `null`. إذا كنت تحتاج حماية أقوى من XSS عبر cookies httpOnly، يجب على الخادم إدارة جميع عمليات cookies ويجب ألا يستخدم العميل `useCookie` لقراءة الرمز. بدلاً من ذلك، تحقق من حالة المصادقة من خلال نقطة نهاية خادم مثل `/api/auth/me`.

## كيف تتصل الأجزاء

```
يبدأ التطبيق
  → إضافة auth تشتغل → fetchUser() → تقرأ cookie → تحمل المستخدم

يزور المستخدم /dashboard
  → middleware auth → loggedIn? → نعم → اعرض الصفحة
                                 → لا  → إعادة توجيه إلى /login

يستدعي المستخدم /api/admin/users
  → middleware الخادم → رمز صالح? → نعم → أرفق المستخدم بالسياق → تعامل مع الطلب
                                      → لا  → 401 غير مصرح

ينقر المستخدم على تسجيل الخروج
  → useAuth().logout() → POST /api/auth/logout → امسح cookie → امسح الحالة → إعادة توجيه
```

## الملخص

| القطعة                | الموقع                | المسؤولية                                |
| -------------------- | ----------------------- | --------------------------------------------- |
| composable `useAuth` | `composables/`          | حالة المصادقة، دوال تسجيل الدخول/الخروج              |
| إضافة Auth          | `plugins/`              | تهيئة الجلسة عند بدء التطبيق               |
| Middleware المسار     | `middleware/`           | حماية الصفحات، إعادة توجيه المستخدمين غير المصادقين |
| Middleware الخادم    | `server/middleware/`    | حماية مسارات API، التحقق من الرموز           |
| مسارات API الخادم    | `server/api/auth/`      | تسجيل الدخول، الخروج، إدارة الرموز               |
| Cookie               | يُرسَل مع كل طلب | تخزين الرمز (آمن مع SSR)                      |

انظر أيضًا: [كيف تنفذ المصادقة مع Vue Router؟](/ar/q/auth-with-vue-router) · [ما هو Nuxt middleware؟](/ar/q/nuxt-middleware) · [ما الفرق بين middleware الخادم والمسار؟](/ar/q/nuxt-server-vs-route-middleware)

## المراجع

- [nuxt-auth-utils](https://github.com/atinux/nuxt-auth-utils) - GitHub
- [دليل middleware/](https://nuxt.com/docs/guide/directory-structure/middleware) - توثيق Nuxt
- [useCookie](https://nuxt.com/docs/api/composables/use-cookie) - توثيق Nuxt
