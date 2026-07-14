---
order: 52
title: 'كيف تعمل معالجة الأخطاء في Vue؟'
difficulty: 'advanced'
tags: ['components', 'error-handling', 'suspense']
summary: 'onErrorCaptured يلتقط الأخطاء من المكونات التابعة (حدود الأخطاء). app.config.errorHandler يلتقط الأخطاء العالمية غير المعالجة. defineAsyncComponent لديه خيارات خطأ.'
---

يوفر Vue `onErrorCaptured` لالتقاط الأخطاء من المكونات التابعة، مما يسمح لك ببناء حدود أخطاء مشابهة لـ `componentDidCatch` في React. بالدمج مع `app.config.errorHandler` للأخطاء العالمية وخيارات الخطأ في `defineAsyncComponent`، يمكنك التعامل مع الإخفاقات على كل مستوى.

<img src="/diagrams/en/error-handling.svg" alt="مخطط انسيابي يظهر انتشار الخطأ في Vue: خطأ الطفل يتصاعد عبر onErrorCaptured إلى app.config.errorHandler" style="max-width: 100%;" />

## onErrorCaptured (حدود الخطأ)

يمكن للمكون الأب التقاط الأخطاء التي يرميها أي تابع (بما في ذلك الأخطاء غير المتزامنة من خطافات دورة الحياة والمراقبين):

```vue
<!-- ErrorBoundary.vue -->
<script setup>
import { ref, onErrorCaptured } from 'vue'

const error = (ref < Error) | (null > null)

onErrorCaptured((err, instance, info) => {
  error.value = err
  console.error(`خطأ في ${info}:`, err)
  return false // أوقف الانتشار إلى معالجات الأخطاء الأب
})
</script>

<template>
  <div v-if="error" class="error-state">
    <p>حدث خطأ: {{ error.message }}</p>
    <button @click="error = null">حاول مرة أخرى</button>
  </div>
  <slot v-else />
</template>
```

<PlaygroundLink code="<script setup>
import { ref, onErrorCaptured } from 'vue'
&#10;const error = (ref < Error) | (null > null)
&#10;onErrorCaptured((err, instance, info) => {
  error.value = err
  console.error(`Error in ${info}:`, err)
  return false // stop propagation to parent error handlers
})
</script>
&#10;<template>
  <div v-if=&quot;error&quot; class=&quot;error-state&quot;>
    <p>Something went wrong: {{ error.message }}</p>
    <button @click=&quot;error = null&quot;>Try again</button>
  </div>
  <slot v-else />
</template>" />

```vue
<!-- الاستخدام -->
<template>
  <ErrorBoundary>
    <DashboardWidget />
  </ErrorBoundary>
</template>
```

<PlaygroundLink code="<template>
  <ErrorBoundary>
    <DashboardWidget />
  </ErrorBoundary>
</template>" />

يتلقى رد الاتصال ثلاث وسائط:

| الوسيط      | الوصف                                                                      |
| ----------- | -------------------------------------------------------------------------- |
| `err`       | كائن الخطأ                                                                 |
| `instance`  | مثيل المكون الذي ألقى الخطأ                                                |
| `info`      | سلسلة تصف أين تم التقاط الخطأ (مثل `"render"`, `"setup"`, `"watcher"`)    |

إعادة `false` تمنع الخطأ من الانتشار أكثر. إعادة `true` (أو لا شيء) تسمح له بالتصاعد إلى معالجات الأخطاء الأب و `app.config.errorHandler`.

## معالج الأخطاء العام

يلتقط أي خطأ لم يتم إيقافه بواسطة `onErrorCaptured`:

```ts
// main.ts
const app = createApp(App)

app.config.errorHandler = (err, instance, info) => {
  // أرسل إلى خدمة تتبع الأخطاء
  errorTracker.captureException(err, { info })
}
```

## تدفق الخطأ

```
المكون يرمي → أقرب onErrorCaptured (يمكنه التوقف هنا)
             → onErrorCaptured الأب (يمكنه التوقف هنا)
             → ... للأعلى ...
             → app.config.errorHandler
             → console.error (إذا لم يلتقطه أحد)
```

## أخطاء المكونات غير المتزامنة

`defineAsyncComponent` لديه معالجة أخطاء خاصة به مع منطق إعادة المحاولة:

```ts
const AsyncWidget = defineAsyncComponent({
  loader: () => import('./Widget.vue'),
  errorComponent: ErrorDisplay,
  timeout: 10000,
  onError(error, retry, fail, attempts) {
    if (attempts <= 3) {
      retry()
    } else {
      fail() // يُظهر errorComponent
    }
  }
})
```

## ما تلتقطه معالجة أخطاء Vue

| المصدر                                | ملتقط؟                              |
| ------------------------------------- | ------------------------------------ |
| أخطاء التقديم/القوالب                 | نعم                                  |
| أخطاء خطافات دورة الحياة              | نعم                                  |
| أخطاء رد اتصال المراقب (watcher)      | نعم                                  |
| أخطاء معالج أحداث المكون              | نعم                                  |
| أخطاء خطافات التوجيه المخصص           | نعم                                  |
| استدعاءات `setTimeout`/`setInterval`  | لا (لا يتتبعها Vue)                  |
| مستمعو الأحداث الأصليون المضافون يدويًا | لا                                  |
| أخطاء في المكتبات الخارجية            | لا (إلا إذا استُدعيت من دورة حياة Vue) |

للأخطاء خارج تتبع Vue (المؤقتات، المستمعون اليدويون)، استخدم `window.addEventListener('error', handler)` أو `window.addEventListener('unhandledrejection', handler)`.

## نمط عملي: حدود أخطاء متعددة

لفّ الأقسام المستقلة بحيث لا يؤدي فشل واحد إلى تعطيل الصفحة بأكملها:

```vue
<template>
  <header>
    <ErrorBoundary>
      <Navigation />
    </ErrorBoundary>
  </header>

  <main>
    <ErrorBoundary>
      <RouterView />
    </ErrorBoundary>
  </main>

  <aside>
    <ErrorBoundary>
      <Sidebar />
    </ErrorBoundary>
  </aside>
</template>
```

<PlaygroundLink code="<template>
  <header>
    <ErrorBoundary>
      <Navigation />
    </ErrorBoundary>
  </header>
&#10;  <main>
    <ErrorBoundary>
      <RouterView />
    </ErrorBoundary>
  </main>
&#10;  <aside>
    <ErrorBoundary>
      <Sidebar />
    </ErrorBoundary>
  </aside>
</template>" />

انظر أيضًا: [ما هي المكونات غير المتزامنة؟](/ar/q/async-components) · [كيف يعمل Suspense؟](/ar/q/suspense)

## المراجع

- [onErrorCaptured()](https://vuejs.org/api/composition-api-lifecycle.html#onerrorcaptured) - وثائق Vue.js
- [app.config.errorHandler](https://vuejs.org/api/application.html#app-config-errorhandler) - وثائق Vue.js
