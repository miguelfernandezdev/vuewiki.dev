---
order: 55
title: 'ما هي خطافات دورة الحياة (lifecycle hooks) في Vue 3؟'
difficulty: 'beginner'
tags: ['composition-api', 'lifecycle']
summary: 'onMounted (DOM جاهز)، onUpdated (بعد إعادة العرض)، onUnmounted (التنظيف)، onBeforeMount، onBeforeUpdate، onBeforeUnmount. تُسجل داخل setup().'
---

خطافات دورة الحياة تتيح لك تشغيل كود في لحظات محددة من حياة المكون: عندما يُنشأ، يُركّب في DOM، يُحدّث، أو يُدمّر. في [Composition API](https://vuejs.org/guide/extras/composition-api-faq.html)، تسجلها كدوال داخل [`<script setup>`](https://vuejs.org/api/sfc-script-setup.html).

## الخطافات الرئيسية

```ts
import {
  onBeforeMount,
  onMounted,
  onBeforeUpdate,
  onUpdated,
  onBeforeUnmount,
  onUnmounted
} from 'vue'

onBeforeMount(() => {
  // DOM غير متوفر بعد
})

onMounted(() => {
  // DOM جاهز، آمن للوصول إلى template refs، بدء المؤقتات، جلب البيانات
})

onBeforeUpdate(() => {
  // الحالة التفاعلية تغيرت، DOM لم يُعد عرضه بعد
})

onUpdated(() => {
  // DOM أُعيد عرضه بالحالة الجديدة
})

onBeforeUnmount(() => {
  // المكون لا يزال يعمل، نظف قبل الإزالة
})

onUnmounted(() => {
  // المكون أُزيل من DOM، كل المراقبين توقفوا
})
```

## تدفق دورة الحياة

<img src="/diagrams/en/lifecycle.svg" alt="مخطط تدفق لخطافات دورة حياة Vue 3 من setup عبر onMounted و onUpdated و onUnmounted" style="max-width: 100%;" />

## أي خطاف لماذا

| المهمة                                      | الخطاف                                    |
| ----------------------------------------- | --------------------------------------- |
| جلب البيانات الأولية                        | `onMounted`                             |
| الوصول إلى template refs                   | `onMounted`                             |
| بدء مؤقت أو مستمع                          | `onMounted` (نظف في `onUnmounted`) |
| الاستجابة لتغييرات DOM بعد التحديث         | `onUpdated`                             |
| تنظيف المؤقتات، المستمعين، الاشتراكات | `onUnmounted`                           |

## نمط شائع: إعداد + تنظيف

```ts
onMounted(() => {
  window.addEventListener('resize', handleResize)
})

onUnmounted(() => {
  window.removeEventListener('resize', handleResize)
})
```

## المقابل في Options API

إذا رأيت كودًا أقدم يستخدم Options API، التطابق مباشر:

| Composition API   | Options API     |
| ----------------- | --------------- |
| `onBeforeMount`   | `beforeMount`   |
| `onMounted`       | `mounted`       |
| `onBeforeUpdate`  | `beforeUpdate`  |
| `onUpdated`       | `updated`       |
| `onBeforeUnmount` | `beforeUnmount` |
| `onUnmounted`     | `unmounted`     |

لا يوجد `onCreated` أو `onBeforeCreate` في Composition API. الكود الذي كان سيذهب إلى هناك يُشغّل مباشرة في `setup()` (أو في المستوى الأعلى من `<script setup>`)، لأن setup نفسه يُشغّل في وقت الإنشاء.

انظر أيضًا: [ما هو Composition API وكيف يختلف عن Options API؟](/ar/q/composition-api-vs-options-api) · [هل يمكنك استخدام await مباشرة في script setup؟](/ar/q/await-in-script-setup)

## المراجع

- [onMounted](https://vuejs.org/api/composition-api-lifecycle.html#onmounted) - توثيق Vue.js
- [دليل خطافات دورة الحياة](https://vuejs.org/guide/essentials/lifecycle.html) - توثيق Vue.js
- [Composition API: خطافات دورة الحياة](https://vuejs.org/api/composition-api-lifecycle.html) - توثيق Vue.js
