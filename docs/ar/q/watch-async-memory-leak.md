---
order: 80
title: 'لماذا تسبب المراقبات المنشأة داخل استدعاءات غير متزامنة تسربًا للذاكرة؟'
difficulty: 'advanced'
tags: ['reactivity', 'errors', 'watchers']
summary: 'المراقبات المنشأة داخل استدعاءات غير متزامنة (setTimeout, await) غير مرتبطة بدورة حياة المكون. تستمر في العمل بعد إلغاء التحميل. أوقفها يدويًا.'
---

لأن Vue ينظف تلقائيًا فقط المراقبات التي تُنشأ **بشكل متزامن** أثناء `setup()`. عندما تنشئ [watch](https://vuejs.org/api/reactivity-core.html#watch) أو [watchEffect](https://vuejs.org/api/reactivity-core.html#watcheffect) داخل `setTimeout`، أو `Promise.then`، أو بعد `await`، لا يمكن لـ Vue ربطها بدورة حياة المكون. تستمر في العمل بعد إلغاء تحميل المكون.

```ts
onMounted(async () => {
  await loadInitialData()

  // هذه المراقبة غير مرتبطة بالمكون
  watch(data, (newVal) => {
    processData(newVal) // تستمر في العمل بعد إلغاء التحميل
  })
})
```

نفس المشكلة مع `setTimeout`:

```ts
onMounted(() => {
  setTimeout(() => {
    watchEffect(() => {
      console.log(data.value) // تستمر في العمل بعد إلغاء التحميل
    })
  }, 1000)
})
```

## كيفية الإصلاح

**الخيار 1 (مفضل):** أنشئ المراقبة بشكل متزامن مع منطق شرطي داخلها.

```ts
const config = ref(null)
const userData = ref(null)

// منشأة بشكل متزامن، تُنظف تلقائيًا عند إلغاء التحميل
watch(userData, (newData) => {
  if (config.value && newData) {
    applySettings(config.value, newData)
  }
})

onMounted(async () => {
  config.value = await fetchConfig()
})
```

**الخيار 2:** خزّن دالة الإيقاف واستدعها يدويًا عند إلغاء التحميل.

```ts
let stopWatcher: (() => void) | null = null

onMounted(async () => {
  await loadData()

  stopWatcher = watch(data, (newVal) => {
    processData(newVal)
  })
})

onUnmounted(() => {
  stopWatcher?.()
})
```

الخيار الأول دائمًا أفضل تقريبًا. إذا كان بإمكانك إعادة هيكلة المنطق بحيث تُنشأ المراقبة بشكل متزامن ويتم التحقق من الشرط غير المتزامن داخل الاستدعاء، تتجنب التنظيف اليدوي بالكامل.

انظر أيضًا: [لماذا يفوت watchEffect التبعيات بعد await؟](/ar/q/watcheffect-async-tracking) · [ما هو effectScope ومتى تستخدمه؟](/ar/q/effect-scope)

## المراجع

- [watch() - وثائق Vue](https://vuejs.org/api/reactivity-core.html#watch)
- [watchEffect() - وثائق Vue](https://vuejs.org/api/reactivity-core.html#watcheffect)
- [دليل composables - وثائق Vue](https://vuejs.org/guide/reusability/composables.html)
