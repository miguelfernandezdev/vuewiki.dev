---
order: 160
title: 'ماذا يحدث إذا استدعيت useFetch داخل معالج حدث؟'
difficulty: 'intermediate'
tags: ['nuxt', 'errors', 'vueuse']
summary: 'useFetch يحتاج إلى سياق المكون. استدعه في أعلى setup()، وليس داخل معالجات الأحداث. استخدم $fetch للطلبات التي يطلقها المستخدم.'
---

لا يعمل كما هو متوقع. يجب استدعاء `useFetch` و `useAsyncData` في المستوى الأعلى من `<script setup>` (أو في إضافة/وسيط، أو في المستوى الأعلى من دالة في خطافات دورة الحياة)، وليس داخل معالجات الأحداث أو الاستدعاءات. يعتمدان على سياق مكون Nuxt لتسجيل أنفسهما لنقل حمل SSR وإلغاء التكرار. داخل معالج حدث، يختفي ذلك السياق. استخدم `$fetch` مباشرة للطلبات التي تطلقها إجراءات المستخدم.

## المشكلة

```vue
<script setup>
async function handleClick() {
  // هذا سيحذر أو يتصرف بشكل غير صحيح
  const { data } = await useFetch('/api/submit')
}
</script>

<template>
  <button @click="handleClick">إرسال</button>
</template>
```

`useFetch` داخليًا يستدعي `useAsyncData`، الذي يستدعي `getCurrentInstance()` لربط نفسه بدورة حياة المكون. داخل معالج حدث، قد يكون السياق غير المتزامن قد فقد، لذا لا يمكن للتركيبة التسجيل بشكل صحيح. النتيجة: فقدان تكامل الحمل، تفاعل مكسور، أو تحذير وقت التشغيل حول استدعاء التركيبات خارج setup.

## لماذا يوجد هذا التقييد

تركيبات Nuxt مثل `useFetch` تفعل عدة أشياء أثناء setup:

1. تسجيل مفتاح في نظام حمل SSR
2. التحقق مما إذا كانت البيانات موجودة بالفعل في الحمل (لتخطي الجلب عند التhydration من جانب العميل)
3. ربط المراجع التفاعلية بمثيل المكون
4. إعداد إلغاء الطلب التلقائي عند إلغاء التثبيت

كل هذا يعتمد على توفر سياق المكون. أثناء setup، هو متاح. داخل معالج حدث يعمل بعد دقائق، غير مضمون.

## الإصلاح: استخدم $fetch

للطلبات التي تطلقها إجراءات المستخدم، استخدم `$fetch` مباشرة:

```vue
<script setup>
const result = ref(null)
const isLoading = ref(false)
const error = ref(null)

async function handleSubmit() {
  isLoading.value = true
  error.value = null
  try {
    result.value = await $fetch('/api/submit', {
      method: 'POST',
      body: { name: 'أليس' }
    })
  } catch (e) {
    error.value = e
  } finally {
    isLoading.value = false
  }
}
</script>

<template>
  <button @click="handleSubmit" :disabled="isLoading">إرسال</button>
  <p v-if="error">{{ error.message }}</p>
  <p v-if="result">تم!</p>
</template>
```

`$fetch` هو عميل HTTP بسيط (مبني على ofetch). لا يحتاج إلى سياق المكون ويعمل في أي مكان: معالجات الأحداث، المراقبون، دوال الأدوات، مسارات الخادم.

## بديل: useFetch مع immediate: false

إذا كنت تريد وسائل الراحة التفاعلية لـ `useFetch` (مراجع `data` و `error` و `status` التلقائية) لكنك لا تريدها أن تنفذ فورًا، أعلنها في المستوى الأعلى مع `immediate: false` واستدع `execute` في المعالج:

```vue
<script setup>
const { data, error, status, execute } = useFetch('/api/submit', {
  method: 'POST',
  body: { name: 'أليس' },
  immediate: false
})

function handleSubmit() {
  execute()
}
</script>

<template>
  <button @click="handleSubmit" :disabled="status === 'pending'">إرسال</button>
  <p v-if="error">{{ error.message }}</p>
  <p v-if="data">تم!</p>
</template>
```

استدعاء `useFetch` يحدث أثناء setup (السياق متاح)، لكن طلب HTTP الفعلي يحدث فقط عند استدعاء `execute()`. هذا يعطيك حالة تحميل/خطأ تفاعلية بدون إدارة المراجع يدويًا.

## نفس القاعدة تنطبق على useAsyncData

```vue
<script setup>
// سيئ: داخل استدعاء
function onClick() {
  const { data } = useAsyncData('key', () => $fetch('/api/data'))
}

// جيد: مستوى أعلى مع تنفيذ كسول
const { data, execute } = useAsyncData('key', () => $fetch('/api/data'), {
  immediate: false
})

function onClick() {
  execute()
}
</script>
```

## تحديث البيانات الموجودة من معالج

إذا كان لديك بالفعل `useFetch` قام بتحميل البيانات عند تحميل الصفحة وتريد إعادة تحميلها بعد إجراء مستخدم، استخدم `refresh`:

```vue
<script setup>
const { data: users, refresh } = useFetch('/api/users')

async function handleDelete(id: number) {
  await $fetch(`/api/users/${id}`, { method: 'DELETE' })
  refresh()
}
</script>
```

`refresh()` يعيد تنفيذ `useFetch` الأصلي مع سياقه المسجل. هذا يختلف عن استدعاء `useFetch` مرة أخرى داخل المعالج.

## مرجع سريع

| السيناريو                            | استخدم                                              |
| ----------------------------------- | ------------------------------------------------ |
| تحميل البيانات عند عرض الصفحة (SSR)      | `useFetch` / `useAsyncData` في المستوى الأعلى         |
| إرسال نموذج عند النقر على زر         | `$fetch` في المعالج                          |
| تحميل البيانات عند الطلب (كسول)          | `useFetch` مع `immediate: false` + `execute()` |
| إعادة تحميل البيانات الموجودة بعد طفرة | `refresh()` على `useFetch` الموجود           |
| جلب في دالة أداة         | `$fetch` (لا حاجة لسياق مكون)           |

انظر أيضًا: [كيف يعمل جلب البيانات في Nuxt؟](/ar/q/nuxt-data-fetching) · [كيف يعمل حمل SSR في Nuxt؟](/ar/q/nuxt-payload) · [كيف تعمل مسارات خادم Nitro؟](/ar/q/nuxt-nitro-server-routes)

## المراجع

- [useFetch](https://nuxt.com/docs/api/composables/use-fetch) - وثائق Nuxt
- [جلب البيانات](https://nuxt.com/docs/getting-started/data-fetching) - وثائق Nuxt
- [$fetch](https://nuxt.com/docs/api/utils/dollarfetch) - وثائق Nuxt
