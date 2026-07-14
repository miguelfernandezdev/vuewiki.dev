---
order: 104
title: 'كيف تنفذ المصادقة مع Vue Router؟'
difficulty: 'advanced'
tags: ['vue-router', 'architecture']
summary: 'اجمع بين متجر/ composable للمصادقة، وحراس التنقل beforeEach، وحقول البيانات الوصفية للمسار. خزن الرموز في cookies لتوافق SSR.'
---

النهج القياسي يجمع بين composable أو متجر لحالة المصادقة، وحارس تنقل لحماية المسارات، وبيانات وصفية للمسار لتحديد أي الصفحات تحتاج مصادقة. يتحقق الحارس من حالة المصادقة قبل كل تنقل ويعيد توجيه المستخدمين غير الموثقين إلى صفحة تسجيل الدخول.

<img src="/diagrams/en/auth-with-vue-router.svg" alt="مخطط تدفق يوضح حارس مصادقة Vue Router: تحقق من requiresAuth meta، تحقق من المصادقة، اسمح أو أعد التوجيه إلى تسجيل الدخول" style="max-width: 100%;" />

## Composable المصادقة

```ts
// composables/useAuth.ts
// Module-scope state — fine for client-only SPAs.
// In SSR/Nuxt, this is shared across requests. See "Cross-request state pollution"
// (/q/ssr-cross-request-state-pollution) for the safe alternative using useState or per-request factories.
const user = ref<User | null>(null)
const token = ref<string | null>(localStorage.getItem('token'))

export function useAuth() {
  const isAuthenticated = computed(() => !!token.value)

  async function login(credentials: { email: string; password: string }) {
    const response = await fetch('/api/login', {
      method: 'POST',
      body: JSON.stringify(credentials),
      headers: { 'Content-Type': 'application/json' }
    })

    if (!response.ok) throw new Error('Invalid credentials')

    const data = await response.json()
    token.value = data.token
    user.value = data.user
    localStorage.setItem('token', data.token)
  }

  function logout() {
    token.value = null
    user.value = null
    localStorage.removeItem('token')
  }

  return { user, token, isAuthenticated, login, logout }
}
```

## البيانات الوصفية للمسار

حدد أي المسارات تتطلب مصادقة:

```ts
// router/index.ts
const routes = [
  { path: '/login', component: LoginPage },
  { path: '/', component: HomePage },
  {
    path: '/dashboard',
    component: DashboardPage,
    meta: { requiresAuth: true }
  },
  {
    path: '/admin',
    component: AdminPage,
    meta: { requiresAuth: true, role: 'admin' }
  },
  {
    path: '/profile',
    component: ProfilePage,
    meta: { requiresAuth: true }
  }
]
```

## حارس التنقل

```ts
// router/index.ts
const router = createRouter({
  history: createWebHistory(),
  routes
})

router.beforeEach((to) => {
  const { isAuthenticated, user } = useAuth()

  if (to.meta.requiresAuth && !isAuthenticated.value) {
    return { path: '/login', query: { redirect: to.fullPath } }
  }

  if (to.meta.role && user.value?.role !== to.meta.role) {
    return { path: '/' }
  }
})
```

معامل الاستعلام `redirect` يتذكر أين كان المستخدم ذاهبًا. بعد تسجيل الدخول، أعد توجيههم مرة أخرى:

```ts
// In login page after successful login
const route = useRoute()
const router = useRouter()

async function handleLogin() {
  await login(credentials)
  const redirect = (route.query.redirect as string) || '/dashboard'
  router.push(redirect)
}
```

## اطبع البيانات الوصفية للمسار

```ts
// router/index.ts
declare module 'vue-router' {
  interface RouteMeta {
    requiresAuth?: boolean
    role?: 'admin' | 'user'
  }
}
```

الآن `to.meta.requiresAuth` و `to.meta.role` مطبوعان في جميع أنحاء التطبيق.

## إرسال الرمز مع الطلبات

استخدم غلاف fetch أو معترض يرفق الرمز بكل طلب:

```ts
// utils/api.ts
export async function apiFetch(url: string, options: RequestInit = {}) {
  const { token } = useAuth()

  const response = await fetch(url, {
    ...options,
    headers: {
      ...options.headers,
      'Content-Type': 'application/json',
      ...(token.value && { Authorization: `Bearer ${token.value}` })
    }
  })

  if (response.status === 401) {
    const { logout } = useAuth()
    logout()
    window.location.href = '/login'
  }

  return response
}
```

## حفظ المصادقة عند التحديث

الرمز موجود في localStorage، لكن كائن المستخدم ليس كذلك. استعده عند بدء التطبيق:

```ts
// plugins/auth.ts or App.vue
const { token, user } = useAuth()

if (token.value && !user.value) {
  try {
    const response = await fetch('/api/me', {
      headers: { Authorization: `Bearer ${token.value}` }
    })
    user.value = await response.json()
  } catch {
    token.value = null
    localStorage.removeItem('token')
  }
}
```

## نهج Nuxt

في Nuxt، استخدم وسيطة المسار بدلاً من `router.beforeEach`:

```ts
// middleware/auth.ts
export default defineNuxtRouteMiddleware(() => {
  const { isAuthenticated } = useAuth()

  if (!isAuthenticated.value) {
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

<PlaygroundLink code="<script setup>
definePageMeta({
  middleware: 'auth'
})
</script>" />

استخدم `useCookie` بدلاً من `localStorage` لتخزين الرمز الآمن لـ SSR:

```ts
const token = useCookie('auth-token')
```

## ملخص تدفق المصادقة

```
1. User visits /dashboard
2. Guard checks meta.requiresAuth → true
3. Guard checks isAuthenticated → false
4. Guard redirects to /login?redirect=/dashboard
5. User logs in → token saved, user loaded
6. Router pushes to /dashboard (from redirect query)
7. Guard checks isAuthenticated → true → allows navigation
```

انظر أيضًا: [كيف يعمل Vue Router؟](/ar/q/vue-router-navigation-guards) · [كيف تنفذ المصادقة في Nuxt؟](/ar/q/nuxt-authentication) · [ما الفرق بين وسيطة الخادم ووسيطة المسار؟](/ar/q/nuxt-server-vs-route-middleware)

## المراجع

- [Navigation Guards](https://router.vuejs.org/guide/advanced/navigation-guards.html) - Vue Router docs
- [Route Meta Fields](https://router.vuejs.org/guide/advanced/meta.html) - Vue Router docs
- [Per-Route Guard](https://router.vuejs.org/guide/advanced/navigation-guards.html#Per-Route-Guard) - Vue Router docs
