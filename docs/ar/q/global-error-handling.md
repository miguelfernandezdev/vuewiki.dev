---
order: 167
title: 'كيف تنفذ معالجة أخطاء عامة في تطبيق Vue؟'
difficulty: 'advanced'
tags: ['error-handling', 'architecture']
summary: 'app.config.errorHandler يلتقط كل الأخطاء غير المعالجة عالميًا. ادمج مع onErrorCaptured لحدود الشجرة و try/catch للعمليات غير المتزامنة.'
---

يوفر Vue طبقات متعددة لالتقاط الأخطاء: `app.config.errorHandler` للأخطاء غير المعالجة عالميًا، `onErrorCaptured` للأخطاء في شجرة مكون فرعية، و try/catch للعمليات غير المتزامنة. تطبيق إنتاج يجب أن يدمج الثلاثة، بالإضافة إلى واجهة مستخدم للخطأ.

<img src="/diagrams/en/global-error-handling.svg" alt="مخطط انسيابي يظهر معالجة أخطاء ثلاثية الطبقات: try/catch، حدود onErrorCaptured، app.config.errorHandler" style="max-width: 100%;" />

## app.config.errorHandler (التقاط شامل عالمي)

هذا هو خط الدفاع الأخير. يلتقط أي خطأ غير معالج من المكونات، المراقبين، خطافات دورة الحياة، ومعالجات الأحداث:

```ts
// main.ts
const app = createApp(App)

app.config.errorHandler = (err, instance, info) => {
  console.error('خطأ غير معالج:', err)
  console.error('المكون:', instance?.$options?.name || 'غير معروف')
  console.error('الخطاف:', info)

  // أرسل إلى خدمة تتبع الأخطاء
  reportToSentry(err, { component: instance?.$options?.name, info })
}
```

| المعامل     | ما يحتويه                                                                                                                                                                                                                                                |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `err`       | كائن الخطأ                                                                                                                                                                                                                                               |
| `instance`  | مثيل المكون الذي ألقى الخطأ (أو null)                                                                                                                                                                                                                   |
| `info`      | أين حدث الخطأ: `'setup function'`، `'render function'`، `'watcher callback'`، إلخ. في بنيات الإنتاج، `info` هو رمز رقمي مختصر بدلاً من السلسلة الكاملة. انظر [مرجع الخطأ](https://vuejs.org/error-reference/) للتوصيفات. |

## onErrorCaptured (حدود على مستوى المكون)

`onErrorCaptured` يلتقط الأخطاء من أي مكون تابع. يعمل مثل حد الخطأ: يمكنك معالجة الخطأ محليًا ومنع انتشاره للأعلى.

```vue
<!-- components/ErrorBoundary.vue -->
<script setup lang="ts">
const error = ref<Error | null>(null)

onErrorCaptured((err) => {
  error.value = err
  return false // أوقف الانتشار — لا تصل إلى app.config.errorHandler
})

function retry() {
  error.value = null
}
</script>

<template>
  <div v-if="error" class="error-state">
    <h3>حدث خطأ</h3>
    <p>{{ error.message }}</p>
    <button @click="retry">حاول مرة أخرى</button>
  </div>
  <slot v-else />
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const error = ref<Error | null>(null)
&#10;onErrorCaptured((err) => {
  error.value = err
  return false // stop propagation — don't reach app.config.errorHandler
})
&#10;function retry() {
  error.value = null
}
</script>
&#10;<template>
  <div v-if=&quot;error&quot; class=&quot;error-state&quot;>
    <h3>Something went wrong</h3>
    <p>{{ error.message }}</p>
    <button @click=&quot;retry&quot;>Try again</button>
  </div>
  <slot v-else />
</template>" />

لفّ أقسام تطبيقك التي يمكن أن تفشل:

```vue
<template>
  <AppHeader />
  <ErrorBoundary>
    <RouterView />
  </ErrorBoundary>
  <AppFooter />
</template>
```

<PlaygroundLink code="<template>
  <AppHeader />
  <ErrorBoundary>
    <RouterView />
  </ErrorBoundary>
  <AppFooter />
</template>" />

إذا تعطلت صفحة، يبقى الرأس والتذييل مرئيين. يرى المستخدم رسالة خطأ مع زر إعادة محاولة بدلاً من شاشة فارغة.

## قيمة إرجاع onErrorCaptured

| الإرجاع           | التأثير                                                               |
| ----------------- | --------------------------------------------------------------------- |
| `false`           | تم التقاط الخطأ، يتوقف الانتشار                                       |
| `true` أو لا شيء  | الخطأ يستمر إلى المكون الأب وفي النهاية إلى `app.config.errorHandler` |

## معالجة الأخطاء غير المتزامنة

`app.config.errorHandler` يلتقط الأخطاء في خطافات دورة الحياة غير المتزامنة والمراقبين. لكن `$fetch` أو `fetch` أو أي promise في معالج حدث يحتاج try/catch صريح:

```vue
<script setup>
const error = ref<string | null>(null)
const isLoading = ref(false)

async function submitForm(data: FormData) {
  error.value = null
  isLoading.value = true
  try {
    await $fetch('/api/submit', { method: 'POST', body: data })
    navigateTo('/success')
  } catch (e) {
    error.value = e instanceof Error ? e.message : 'حدث خطأ'
  } finally {
    isLoading.value = false
  }
}
</script>

<template>
  <div v-if="error" class="alert-error">{{ error }}</div>
  <form @submit.prevent="submitForm">...</form>
</template>
```

<PlaygroundLink code="<script setup>
const error = ref<string | null>(null)
const isLoading = ref(false)
&#10;async function submitForm(data: FormData) {
  error.value = null
  isLoading.value = true
  try {
    await $fetch('/api/submit', { method: 'POST', body: data })
    navigateTo('/success')
  } catch (e) {
    error.value = e instanceof Error ? e.message : 'Something went wrong'
  } finally {
    isLoading.value = false
  }
}
</script>
&#10;<template>
  <div v-if=&quot;error&quot; class=&quot;alert-error&quot;>{{ error }}</div>
  <form @submit.prevent=&quot;submitForm&quot;>...</form>
</template>" />

## Composable للعمليات غير المتزامنة

استخرج نمط try/catch في composable قابل لإعادة الاستخدام:

```ts
// composables/useAsyncAction.ts
export function useAsyncAction<T>(action: () => Promise<T>) {
  const isLoading = ref(false)
  const error = ref<string | null>(null)

  async function execute() {
    isLoading.value = true
    error.value = null
    try {
      const result = await action()
      return result
    } catch (e) {
      error.value = e instanceof Error ? e.message : 'خطأ غير متوقع'
      return null
    } finally {
      isLoading.value = false
    }
  }

  return { execute, isLoading, error }
}
```

```vue
<script setup>
const {
  execute: submit,
  isLoading,
  error
} = useAsyncAction(() =>
  $fetch('/api/submit', { method: 'POST', body: formData })
)
</script>
```

<PlaygroundLink code="<script setup>
const {
  execute: submit,
  isLoading,
  error
} = useAsyncAction(() =>
  $fetch('/api/submit', { method: 'POST', body: formData })
)
</script>" />

## معالجة الأخطاء في Nuxt

يضيف Nuxt معالجة أخطاء على مستوى الإطار فوق Vue:

**error.vue** يلتقط الأخطاء الفادحة ويعرض شاشة خطأ كاملة الصفحة:

```vue
<!-- error.vue -->
<script setup lang="ts">
const props = defineProps<{ error: { statusCode: number; message: string } }>()

function goHome() {
  clearError({ redirect: '/' })
}
</script>

<template>
  <div class="error-page">
    <h1>{{ error.statusCode }}</h1>
    <p>{{ error.message }}</p>
    <button @click="goHome">الصفحة الرئيسية</button>
  </div>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const props = defineProps<{ error: { statusCode: number; message: string } }>()
&#10;function goHome() {
  clearError({ redirect: '/' })
}
</script>
&#10;<template>
  <div class=&quot;error-page&quot;>
    <h1>{{ error.statusCode }}</h1>
    <p>{{ error.message }}</p>
    <button @click=&quot;goHome&quot;>Go home</button>
  </div>
</template>" />

**showError / createError** للرمي الصريح للأخطاء:

```ts
// في صفحة أو middleware
throw createError({ statusCode: 404, statusMessage: 'الصفحة غير موجودة' })
```

**NuxtErrorBoundary** لالتقاط الأخطاء النطاقية:

```vue
<template>
  <NuxtErrorBoundary>
    <SomeRiskyComponent />
    <template #error="{ error, clearError }">
      <p>{{ error.message }}</p>
      <button @click="clearError">إعادة محاولة</button>
    </template>
  </NuxtErrorBoundary>
</template>
```

<PlaygroundLink code="<template>
  <NuxtErrorBoundary>
    <SomeRiskyComponent />
    <template #error=&quot;{ error, clearError }&quot;>
      <p>{{ error.message }}</p>
      <button @click=&quot;clearError&quot;>Retry</button>
    </template>
  </NuxtErrorBoundary>
</template>" />

## طبقات معالجة الأخطاء

```
Try/catch في معالجات الأحداث (محلي، صريح)
        ↓ غير ملتقط
onErrorCaptured في ErrorBoundary (شجرة مكون فرعية)
        ↓ ينتشر إذا لم يُرجع false
app.config.errorHandler (التقاط شامل عالمي)
        ↓ في Nuxt
error.vue (أخطاء فادحة على مستوى الصفحة)
```

انظر أيضًا: [كيف تنقح طلبات SSR؟](/ar/q/debug-ssr-requests) · [ما الذي يسبب عدم تطابق التروية في SSR؟](/ar/q/ssr-hydration-mismatch) · [كيف يعمل نظام الإضافات في Vue؟](/ar/q/plugin-system)

## المراجع

- [errorHandler](https://vuejs.org/api/application.html#app-config-errorhandler) - وثائق Vue.js
- [onErrorCaptured](https://vuejs.org/api/composition-api-lifecycle.html#onerrorcaptured) - وثائق Vue.js
- [معالجة الأخطاء](https://nuxt.com/docs/getting-started/error-handling) - وثائق Nuxt
