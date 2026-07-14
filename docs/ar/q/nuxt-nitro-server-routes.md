---
order: 154
title: 'ما هو Nitro وكيف تعمل مسارات الخادم في Nuxt؟'
difficulty: 'intermediate'
tags: ['nuxt', 'ssr', 'vueuse']
summary: 'Nitro هو محرك خادم Nuxt. الملفات في server/api/ تصبح نقاط نهاية API تلقائيًا مع توجيه قائم على الملفات.'
---

Nitro هو محرك خادم Nuxt. يتعامل مع مسارات API ووسيط الخادم والنشر. تكتب كود الخادم في `server/`، ويقوم Nitro بتجميعه لأي منصة استضافة (Node، Cloudflare Workers، Vercel، Deno، إلخ) بدون تغيير الإعدادات.

<img src="/diagrams/en/nuxt-nitro-server-routes.svg" alt="مخطط توجيه الطلب يوضح طلب HTTP إلى موجه Nitro إلى معالجات API والمسارات و SSR" style="max-width: 100%;" />

## مسارات API

أنشئ ملفات في `server/api/` لتصبح نقاط نهاية تلقائيًا:

```ts
// server/api/hello.ts
export default defineEventHandler(() => {
  return { message: 'مرحبًا من الخادم' }
})
```

هذا يستجيب لجميع طرق HTTP في `/api/hello`. لتقييد طريقة معينة، أضفها إلى اسم الملف:

```ts
// server/api/users.get.ts → GET /api/users
export default defineEventHandler(async () => {
  const users = await db.query('SELECT * FROM users')
  return users
})

// server/api/users.post.ts → POST /api/users
export default defineEventHandler(async (event) => {
  const body = await readBody(event)
  const user = await db.insert('users', body)
  return user
})
```

## مسارات الخادم (غير API)

الملفات في `server/routes/` تعمل بنفس الطريقة لكن بدون بادئة `/api`:

```ts
// server/routes/health.get.ts → GET /health
export default defineEventHandler(() => ({ status: 'ok' }))
```

## معاملات المسار والاستعلام

```ts
// server/api/users/[id].ts → /api/users/42
export default defineEventHandler(async (event) => {
  const id = getRouterParam(event, 'id')
  return await db.findUser(id)
})

// server/api/search.get.ts → /api/search?q=vue&page=1
export default defineEventHandler((event) => {
  const { q, page } = getQuery(event)
  return searchArticles(q, Number(page) || 1)
})
```

## نص الطلب والرؤوس وملفات تعريف الارتباط

```ts
export default defineEventHandler(async (event) => {
  const body = await readBody(event)

  const token = getHeader(event, 'authorization')

  const sessionId = getCookie(event, 'session')
  setCookie(event, 'visited', 'true', { httpOnly: true })

  return { received: body }
})
```

## معالجة الأخطاء

استخدم `createError` لإرجاع أخطاء HTTP مناسبة:

```ts
export default defineEventHandler(async (event) => {
  const id = getRouterParam(event, 'id')
  const user = await db.findUser(id)

  if (!user) {
    throw createError({
      statusCode: 404,
      statusMessage: 'المستخدم غير موجود'
    })
  }

  return user
})
```

## أدوات الخادم

أنشئ منطق قابل لإعادة الاستخدام من جانب الخادم في `server/utils/`. الملفات هناك تُستورد تلقائيًا عبر جميع مسارات الخادم:

```ts
// server/utils/db.ts
export function getDb() {
  return useStorage('db')
}

// server/api/items.get.ts — لا حاجة للاستيراد
export default defineEventHandler(async () => {
  const db = getDb()
  return await db.getKeys()
})
```

## إضافات الخادم

تشغيل كود مرة واحدة عند بدء Nitro. مفيدة لاتصالات قاعدة البيانات أو المهام المجدولة:

```ts
// server/plugins/db.ts
export default defineNitroPlugin((nitro) => {
  const pool = createPool(process.env.DATABASE_URL)

  nitro.hooks.hook('close', () => pool.end())
})
```

> **ملاحظة Nuxt 4:** `defineNitroPlugin` هي API Nuxt 3. في Nuxt 4، تستخدم إضافات الخادم `definePlugin` المستوردة من `'nitro'` بدلاً من ذلك. إذا كنت تهاجر إلى Nuxt 4، استبدل `defineNitroPlugin` بـ `import { definePlugin } from 'nitro'`. كلتا APIs تعمل بنفس الطريقة؛ فقط اسم الاستيراد والدالة يتغير.

## استدعاء مسارات الخادم من العميل

استخدم `useFetch` أو `$fetch`. كلاهما آمن من حيث الأنواع عندما يكون مسار الخادم في مشروعك:

```vue
<script setup>
// useFetch — واعي بـ SSR، مخزّن، تفاعلي
const { data: users } = await useFetch('/api/users')

// $fetch — طلب عادي، جيد للطفرات
async function createUser(name: string) {
  const user = await $fetch('/api/users', {
    method: 'POST',
    body: { name }
  })
}
</script>
```

## هيكل الدليل

```
server/
├── api/              ← مسارات /api/*
│   ├── users.get.ts
│   ├── users.post.ts
│   └── users/
│       └── [id].ts
├── routes/           ← مسارات غير API (بدون بادئة /api)
│   └── health.get.ts
├── middleware/        ← يعمل على كل طلب
│   └── log.ts
├── plugins/          ← يعمل مرة واحدة عند بدء التشغيل
│   └── db.ts
└── utils/            ← أدوات خادم مستوردة تلقائيًا
    └── db.ts
```

انظر أيضًا: [ما الفرق بين وسيط الخادم ووسيط المسار؟](/ar/q/nuxt-server-vs-route-middleware) · [كيف تنشر تطبيق Nuxt؟](/ar/q/nuxt-deployment) · [ما هو هيكل دليل Nuxt؟](/ar/q/nuxt-directory-structure)

## المراجع

- [مسارات الخادم](https://nuxt.com/docs/guide/directory-structure/server) - وثائق Nuxt
- [Nitro](https://nitro.build/) - وثائق Nitro
- [API الخادم والمسارات](https://nuxt.com/docs/getting-started/server) - وثائق Nuxt
