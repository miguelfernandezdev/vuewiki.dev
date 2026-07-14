---
order: 147
title: 'كيف يعمل التوجيه المبني على نظام الملفات في Nuxt؟'
difficulty: 'beginner'
tags: ['nuxt', 'vue-router', 'vueuse']
summary: 'كل ملف .vue في مجلد pages/ يصبح مسارًا تلقائيًا. استخدم [brackets] للمقاطع الديناميكية و [...slug] للمسارات الشاملة.'
---

في Nuxt، لا تحتاج إلى تكوين المسارات يدويًا. كل ملف `.vue` داخل مجلد `pages/` يصبح مسارًا تلقائيًا. نظام الملفات هو تكوين الموجه.

<img src="/diagrams/en/nuxt-file-based-routing.svg" alt="مخطط يوضح كيفية تحويل هيكل مجلد pages/ في Nuxt إلى مسارات URL" style="max-width: 100%;" />

## المسارات الأساسية

```
pages/
├── index.vue        → /
├── about.vue        → /about
└── contact.vue      → /contact
```

المجلدات المتداخلة تنشئ مسارات متداخلة:

```
pages/
└── posts/
    ├── index.vue    → /posts
    └── create.vue   → /posts/create
```

## المسارات الديناميكية

الأقواس في اسم الملف تنشئ مقاطع ديناميكية:

```
pages/
├── users/
│   └── [id].vue         → /users/:id
├── posts/
│   └── [...slug].vue    → /posts/*  (شامل)
└── [[optional]].vue     → /:optional?  (معامل اختياري)
```

الوصول إلى معاملات المسار باستخدام `useRoute`:

```vue
<!-- pages/users/[id].vue -->
<script setup>
const route = useRoute()
const { data } = await useFetch(`/api/users/${route.params.id}`)
</script>
```

## التنقل

`NuxtLink` يحل محل وسوم `<a>` للتنقل الداخلي. يقوم تلقائيًا بتحميل الصفحات المرتبطة مسبقًا عندما تظهر في نطاق الرؤية:

```vue
<template>
  <nav>
    <NuxtLink to="/">الرئيسية</NuxtLink>
    <NuxtLink to="/about">حول</NuxtLink>
    <NuxtLink :to="`/users/${user.id}`">الملف الشخصي</NuxtLink>
  </nav>
</template>
```

التنقل البرمجي:

```ts
// أداة Nuxt (موصى بها)
navigateTo('/posts/1')

// Vue Router (يعمل أيضًا)
const router = useRouter()
router.push({ name: 'posts-id', params: { id: 1 } })
```

## التحقق من المسار

تحقق من المعاملات قبل عرض الصفحة. استخدم `false` لتشغيل خطأ 404:

```vue
<!-- pages/users/[id].vue -->
<script setup>
definePageMeta({
  validate: (route) => {
    return /^\d+$/.test(route.params.id as string)
  }
})
</script>
```

## بيانات الصفحة

تكوين خيارات على مستوى الصفحة مثل التخطيط والوسطاء والبيانات المخصصة:

```vue
<script setup>
definePageMeta({
  layout: 'admin',
  middleware: 'auth',
  title: 'لوحة التحكم'
})
</script>
```

## مجلد pages اختياري

إذا كان تطبيقك عبارة عن صفحة واحدة بدون توجيه (أداة، لوحة تحكم)، يمكنك تخطي مجلد `pages/` بالكامل واستخدام `app.vue` كعرض وحيد. يقوم Nuxt بتمكين vue-router فقط عندما يكون مجلد `pages/` موجودًا.

## مرجع تسمية الملفات

| الملف                  | المسار        | مثال مطابق              |
| --------------------- | ------------ | ------------------------ |
| `index.vue`           | `/`          | `/`                      |
| `about.vue`           | `/about`     | `/about`                 |
| `posts/index.vue`     | `/posts`     | `/posts`                 |
| `posts/[id].vue`      | `/posts/:id` | `/posts/42`              |
| `posts/[...slug].vue` | `/posts/*`   | `/posts/2024/my-article` |
| `[[lang]]/index.vue`  | `/:lang?`    | `/` أو `/es`             |

انظر أيضًا: [كيف يعمل Vue Router؟](/ar/q/vue-router-navigation-guards) · [ما هو هيكل دليل Nuxt؟](/ar/q/nuxt-directory-structure) · [ما هو وسيط Nuxt؟](/ar/q/nuxt-middleware)

## المراجع

- [التوجيه](https://nuxt.com/docs/getting-started/routing) - وثائق Nuxt
- [دليل pages/](https://nuxt.com/docs/guide/directory-structure/pages) - وثائق Nuxt
- [بدء الاستخدام](https://router.vuejs.org/guide/) - وثائق Vue Router
