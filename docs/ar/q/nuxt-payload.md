---
order: 159
title: 'ما هو حمل Nuxt وكيف يمنع الجلب المزدوج؟'
difficulty: 'intermediate'
tags: ['nuxt', 'ssr', 'pinia', 'vueuse']
summary: 'يقوم الحمل بتسلسل البيانات التي تم جلبها من الخادم إلى HTML بحيث يعيد العميل استخدامها أثناء التhydration بدلاً من إعادة الجلب.'
---

الحمل هو آلية Nuxt لنقل البيانات من الخادم إلى العميل أثناء SSR. عندما يتم حل `useFetch` أو `useAsyncData` أو `useState` على الخادم، يقوم Nuxt بتسلسل نتائجها في وسم `<script>` مضمن في استجابة HTML. على العميل، يقرأ Nuxt تلك البيانات المسلسلة بدلاً من إعادة تنفيذ استدعاءات الجلب. لهذا السبب لا يوجد "جلب مزدوج": الخادم يجلب مرة واحدة، والعميل يعيد استخدام النتيجة.

## كيف يعمل

أثناء SSR، هذا هو التسلسل:

1. يقوم الخادم بتشغيل `<script setup>`، الذي يستدعي `useFetch('/api/users')`
2. ينتظر الخادم حتى يتم حل الجلب ويعرض HTML مع البيانات
3. يقوم Nuxt بتسلسل البيانات التي تم جلبها في وسم `<script>` في HTML
4. يتلقى المتصفح HTML (الذي تم عرضه بالفعل) والحمل المضمن
5. عند التhydration، يقرأ `useFetch` الحمل بدلاً من استدعاء `/api/users` مرة أخرى
6. يصبح التطبيق تفاعليًا بدون طلب شبكة إضافي

<img src="/diagrams/en/nuxt-payload.svg" alt="مخطط تسلسلي يوضح كيف يقوم Nuxt بتسلسل بيانات الخادم في الحمل لتجنب الجلب المزدوج على العميل" style="max-width: 100%;" />

## ما هو موجود في HTML

بعد SSR، يحتوي HTML على شيء مثل هذا:

```html
<div id="__nuxt">
  <!-- HTML المقدم من الخادم مع البيانات المرئية بالفعل -->
  <ul>
    <li>أليس</li>
    <li>بوب</li>
  </ul>
</div>

<!-- الحمل: البيانات المسلسلة من جلب الخادم -->
<script type="application/json" id="__NUXT_DATA__">
  [
    [
      "users",
      [
        { "id": 1, "name": "أليس" },
        { "id": 2, "name": "بوب" }
      ]
    ]
  ]
</script>
```

يحتوي الحمل على كل جزء من الحالة تم حله أثناء SSR: نتائج `useFetch` ونتائج `useAsyncData` وقيم `useState` وحالة مخزن Pinia.

## بدون الحمل (مشكلة الجلب المزدوج)

إذا لم يقم Nuxt بتسلسل البيانات، كان على العميل جلبها مرة أخرى:

```
الخادم: جلب /api/users → عرض HTML → إرسال إلى المتصفح       (جلب #1)
العميل: التhydration → تشغيل useFetch مرة أخرى → جلب /api/users        (جلب #2)
```

يرى المستخدم المحتوى المعروض، ثم يختفي لفترة وجيزة أثناء إعادة جلب العميل، ثم يظهر مرة أخرى. هذا يسبب وميضًا من المحتوى الفارغ ويضاعف حمل API.

مع الحمل، يتخطى العميل الجلب #2 بالكامل.

## ما يتم تضمينه في الحمل

```vue
<script setup>
// كل هذه يتم تسلسلها في الحمل أثناء SSR:

// 1. نتائج useFetch
const { data: users } = await useFetch('/api/users')

// 2. نتائج useAsyncData
const { data: stats } = await useAsyncData('stats', () => {
  return $fetch('/api/stats')
})

// 3. قيم useState
const count = useState('counter', () => 0)
</script>
```

مخازن Pinia المستخدمة أثناء SSR يتم تسلسلها أيضًا. يقوم العميل بتهيئة المخازن من الحمل بدون إعادة تشغيل منطق التهيئة.

## $fetch لا يستخدم الحمل

```vue
<script setup>
// هذا ليس مكررًا — يعمل على كل من الخادم والعميل
const users = ref(await $fetch('/api/users'))
</script>
```

`$fetch` الخام في `<script setup>` يعمل أثناء SSR ثم يعمل مرة أخرى أثناء التhydration من جانب العميل. ليس لديه تكامل مع الحمل. استخدم دائمًا `useFetch` أو `useAsyncData` للبيانات التي يجب نقلها من الخادم إلى العميل.

## تسلسل الحمل مع devalue

منذ Nuxt 3.4+، يتم تسلسل الحمل باستخدام [devalue](https://github.com/Rich-Harris/devalue) بدلاً من JSON العادي. هذا يعني أن الأنواع المضمنة مثل `Date` و `Map` و `Set` و `RegExp` و `BigInt` و `Infinity` و `NaN` و `undefined` وحتى المراجع الدائرية يتم التعامل معها تلقائيًا. لا حاجة لكود مخصص.

المُختزلات والمُحييات المخصصة ضرورية فقط **لنسخ الفئات المخصصة** التي لا يعرفها devalue:

```ts
// plugins/payload.ts
class UserSettings {
  constructor(
    public theme: string,
    public locale: string
  ) {}
}

export default defineNuxtPlugin(() => {
  definePayloadReducer('UserSettings', (value) => {
    return value instanceof UserSettings
      ? { theme: value.theme, locale: value.locale }
      : undefined
  })

  definePayloadReviver('UserSettings', (value) => {
    return new UserSettings(value.theme, value.locale)
  })
})
```

المُختزل يعمل على الخادم (يسلسل)، المُحيي يعمل على العميل (يفك التسلسل).

## فحص الحمل

في بيئة التطوير، يمكنك رؤية الحمل في مكانين:

1. **عرض المصدر**: ابحث عن `__NUXT_DATA__` في استجابة HTML
2. **أدوات مطوري Nuxt**: علامة التبويب Payload تظهر جميع البيانات المسلسلة مع المفاتيح والقيم

في الإنتاج، يتم ضغط الحمل. يمكنك التحقق من علامة التبويب Network لحجم HTML الأولي لمعرفة كمية البيانات التي يتم نقلها.

## اعتبارات حجم الحمل

الأحمال الكبيرة تبطئ تحميل الصفحة الأولي لأن المتصفح يجب أن يحلل كتلة JSON كبيرة قبل أن يبدأ التhydration:

```vue
<script setup>
// سيئ: تسلسل 10,000 عنصر في حمل HTML
const { data: allProducts } = await useFetch('/api/products')

// جيد: ترقيم الصفحات، تسلسل فقط ما تحتاجه الصفحة الأولى
const { data: products } = await useFetch('/api/products', {
  query: { page: 1, limit: 20 }
})
</script>
```

إذا قمت بجلب مجموعة بيانات ضخمة أثناء SSR، فستنتهي مجموعة البيانات بأكملها في HTML. قم بترقيم الصفحات على الخادم للحفاظ على صغر حجم الحمل.

## ملخص

| المفهوم                     | السلوك                                                    |
| --------------------------- | ----------------------------------------------------------- |
| `useFetch` / `useAsyncData` | الخادم يجلب، النتيجة مسلسلة في الحمل، العميل يعيد الاستخدام |
| `useState`                  | الخادم يحدد القيمة، مسلسلة في الحمل، العميل يهيئ   |
| مخازن Pinia                | حالة الخادم مسلسلة، العميل يهيئ                    |
| `$fetch` الخام في setup       | يعمل على كل من الخادم والعميل (جلب مزدوج)               |
| `$fetch` في معالجات الأحداث  | العميل فقط، لا تدخل SSR                             |

انظر أيضًا: [كيف يعمل جلب البيانات في Nuxt؟](/ar/q/nuxt-data-fetching) · [ما هي أوضاع التقديم في Nuxt؟](/ar/q/nuxt-rendering-modes) · [ما هو تلوث الحالة عبر الطلبات في SSR؟](/ar/q/ssr-cross-request-state-pollution)

## المراجع

- [الحمل](https://nuxt.com/docs/api/composables/use-nuxt-app#payload) - وثائق Nuxt
- [جلب البيانات](https://nuxt.com/docs/getting-started/data-fetching) - وثائق Nuxt
- [useState](https://nuxt.com/docs/api/composables/use-state) - وثائق Nuxt
