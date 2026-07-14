---
order: 149
title: 'ما هي تخطيطات Nuxt وكيف تعمل؟'
difficulty: 'beginner'
tags: ['nuxt', 'components']
summary: 'تغلف التخطيطات الصفحات بواجهة مشتركة (رؤوس، تذييلات). تختار الصفحات تخطيطًا عبر definePageMeta أو default.vue يطبق تلقائيًا.'
---

التخطيطات هي مكونات غلاف تحيط بصفحاتك. تحدد واجهة مشتركة مثل الرؤوس والتذييلات والأشرطة الجانبية. بدلاً من تكرار ذلك الهيكل في كل صفحة، يمكنك تعريفه مرة واحدة في تخطيط والسماح لـ Nuxt بتغليف صفحاتك تلقائيًا.

<img src="/diagrams/en/nuxt-layouts.svg" alt="مخطط يوضح NuxtLayout وهو يغلف محتوى الصفحة عبر slot" style="max-width: 100%;" />

## التخطيط الافتراضي

أنشئ `layouts/default.vue`. كل صفحة تستخدمه تلقائيًا ما لم يُطلب خلاف ذلك:

```vue
<!-- layouts/default.vue -->
<template>
  <div>
    <AppHeader />
    <main>
      <slot />
    </main>
    <AppFooter />
  </div>
</template>
```

`<slot />` هو المكان الذي يتم فيه عرض محتوى الصفحة.

## تخطيطات مخصصة

أنشئ تخطيطات إضافية لأقسام مختلفة من تطبيقك:

```vue
<!-- layouts/admin.vue -->
<template>
  <div class="admin-layout">
    <AdminSidebar />
    <main class="admin-content">
      <slot />
    </main>
  </div>
</template>
```

```vue
<!-- layouts/auth.vue -->
<template>
  <div class="auth-layout">
    <slot />
  </div>
</template>
```

## تعيين تخطيط لصفحة

استخدم `definePageMeta` لاختيار تخطيط:

```vue
<!-- pages/dashboard.vue -->
<script setup>
definePageMeta({
  layout: 'admin'
})
</script>

<template>
  <h1>لوحة التحكم</h1>
</template>
```

```vue
<!-- pages/login.vue -->
<script setup>
definePageMeta({
  layout: 'auth'
})
</script>

<template>
  <LoginForm />
</template>
```

الصفحات بدون `definePageMeta({ layout })` تستخدم التخطيط `default`.

## تعطيل التخطيط

بعض الصفحات لا تحتاج إلى تخطيط على الإطلاق:

```vue
<!-- pages/embed.vue -->
<script setup>
definePageMeta({
  layout: false
})
</script>

<template>
  <WidgetEmbed />
</template>
```

## تغيير التخطيط ديناميكيًا

استخدم `setPageLayout` لتبديل التخطيطات في وقت التشغيل:

```vue
<script setup>
function switchToAdmin() {
  setPageLayout('admin')
}
</script>

<template>
  <button @click="switchToAdmin">الدخول إلى وضع المشرف</button>
</template>
```

## انتقالات التخطيط

أضف انتقالات عند التبديل بين التخطيطات:

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  app: {
    layoutTransition: { name: 'layout', mode: 'out-in' }
  }
})
```

```css
/* assets/css/main.css */
.layout-enter-active,
.layout-leave-active {
  transition: opacity 0.3s;
}

.layout-enter-from,
.layout-leave-to {
  opacity: 0;
}
```

## استخدام NuxtLayout في app.vue

إذا كان لديك `app.vue`، فأنت بحاجة إلى `<NuxtLayout>` لتفعيل التخطيطات:

```vue
<!-- app.vue -->
<template>
  <NuxtLayout>
    <NuxtPage />
  </NuxtLayout>
</template>
```

بدون `<NuxtLayout>`، يتم تجاهل التخطيطات حتى لو أعلنتها الصفحات.

## هيكل دليل التخطيطات

```
layouts/
├── default.vue    ← تستخدمه جميع الصفحات ما لم يتم تجاوزه
├── admin.vue      ← الصفحات تختاره عبر definePageMeta
└── auth.vue       ← تخطيط بسيط لتسجيل الدخول/التسجيل
```

## متى تستخدم التخطيطات مقابل المكونات

| الحاجة                                           | استخدم               |
| ---------------------------------------------- | ----------------- |
| رأس/تذييل/شريط جانبي مشترك عبر العديد من الصفحات            | تخطيط            |
| غلاف تستخدمه مكونات قليلة فقط         | مكون عادي |
| هيكل مختلف للصفحات العامة مقابل صفحات المشرف  | تخطيطات متعددة  |
| لا غلاف على الإطلاق (تضمين، أداة)              | `layout: false`   |

انظر أيضًا: [كيف يتعامل Nuxt مع إدارة الحالة؟](/ar/q/nuxt-state-management) · [كيف تعمل الفتحات؟](/ar/q/slots)

## المراجع

- [التخطيطات](https://nuxt.com/docs/guide/directory-structure/layouts) - وثائق Nuxt
- [الصفحات](https://nuxt.com/docs/guide/directory-structure/pages) - وثائق Nuxt
- [الانتقالات](https://nuxt.com/docs/getting-started/transitions) - وثائق Nuxt
