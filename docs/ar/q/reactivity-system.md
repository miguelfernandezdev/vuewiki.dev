---
order: 69
title: 'كيف يعمل نظام التفاعلية في Vue 3؟'
difficulty: 'intermediate'
tags: ['reactivity', 'watchers']
summary: 'Vue 3 يغلف الكائنات في Proxy يعترض القراءات (تتبع التبعيات) والكتابات (تشغيل التحديثات). التأثيرات تعاد تشغيلها عندما تتغير تبعياتها المتتبعة.'
---

عندما تغير قيمة في Vue ويتم تحديث الصفحة تلقائيًا، هذا هو نظام التفاعلية في العمل.

## الآلية الأساسية: Proxy

Vue 3 يغلف كائناتك في [Proxy](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy) في JavaScript. الـ Proxy هو ميزة لغة مدمجة تعترض العمليات على كائن (قراءات، كتابات، حذف) وتتيح لـ Vue تشغيل كود مخصص عندما تحدث.

عندما تكتب `reactive(obj)`، ينشئ Vue Proxy حول `obj` يقوم بأمرين:

1. **عند القراءة** (`get`): يسجل أي تأثير (computed، watcher، أو تصيير المكون) يعمل حاليًا، ويربطه بالخاصية التي يتم قراءتها. هذا يسمى **التتبع**.
2. **عند الكتابة** (`set`): يبحث عن جميع التأثيرات التي تعتمد على الخاصية التي تغيرت ويجدولها لإعادة التشغيل. هذا يسمى **التشغيل**.

```ts
import { reactive, watchEffect } from 'vue'

const state = reactive({ count: 0 })

watchEffect(() => {
  console.log(state.count)
  // Vue يرى هذه القراءة ويربط هذا التأثير بـ 'count'
})

state.count++ // Vue يرى هذه الكتابة، يجد التأثير المرتبط، ويعيد تشغيله
```

## كيف يعمل ref داخليًا

[`ref`](https://vuejs.org/api/reactivity-core.html#ref) يستخدم نفس آلية التتبع/التشغيل، لكن عبر getter/setter على `.value` بدلاً من Proxy كامل. عندما تكون القيمة داخل `ref` كائنًا، يقوم Vue تلقائيًا بتغليفها في `reactive()` لجعلها تفاعلية بعمق.

```ts
const count = ref(0)
// داخليًا: { get value() { track(); return 0 }, set value(v) { trigger(); ... } }

const user = ref({ name: 'Ana' })
// user.value هو proxy reactive() — user.value.name يتم تتبعه أيضًا
```

## لماذا هذا مهم: المزالق الشائعة

النظام المعتمد على Proxy يشرح عدة سلوكيات تسبب الارتباك:

**التفكيك يكسر التفاعلية.** عندما تفكك كائن `reactive`، فإنك تنسخ القيم الحالية في متغيرات عادية. تلك المتغيرات غير متصلة بالـ Proxy بعد الآن.

```ts
const state = reactive({ count: 0 })
let { count } = state // رقم عادي، ليس تفاعليًا
count++ // لا يفعل شيئًا لواجهة المستخدم — استخدم toRefs() بدلاً من ذلك
```

**إعادة تعيين كائن reactive يكسر المرجع.** الـ Proxy الأصلي ما زال موجودًا، لكن متغيرك الآن يشير إلى مكان آخر.

```ts
let state = reactive({ count: 0 })
state = reactive({ count: 1 }) // Proxy جديد، المراقبون القدامى ما زالوا يراقبون القديم
// استخدم ref() للقيم التي تحتاج لاستبدالها بالكامل
```

**المتغيرات الضحلة تتخطى التتبع العميق.** [shallowRef](https://vuejs.org/api/reactivity-advanced.html#shallowref) و `shallowReactive` يتتبعان فقط المستوى العلوي، وهو مفيد لهياكل البيانات الكبيرة حيث يكون التتبع العميق مكلفًا.

## كيف يعمل التتبع والتشغيل

<img src="/diagrams/en/reactivity.svg" alt="مخطط يوضح كيف يتتبع Vue التفاعلية القراءات عبر get ويشغل التحديثات عبر set" style="max-width: 100%;" />

## Vue 2 مقابل Vue 3

Vue 2 استخدمت `Object.defineProperty`، التي كانت لها قيود حقيقية: لم تكن قادرة على اكتشاف إضافة/حذف الخاصية، لم تعمل مع المصفوفات بشكل أصلي، وتطلبت حلولاً بديلة مثل `Vue.set()`. النظام المعتمد على Proxy في Vue 3 يزيل كل هذه المشكلات.

|                              | Vue 2 (`Object.defineProperty`) | Vue 3 (`Proxy`)          |
| ---------------------------- | ------------------------------- | ------------------------ |
| اكتشاف الخصائص الجديدة       | لا (`Vue.set()` مطلوب)          | نعم                      |
| تتبع تعديل المصفوفات         | جزئيًا (طرق مصححة فقط)          | كامل                     |
| دعم Map/Set                  | لا                              | نعم                      |
| الأداء على الكائنات الكبيرة  | أبطأ (يحول الكل مقدمًا)         | أسرع (كسول، عند الطلب)   |

انظر أيضًا: [ما هو خطر هوية وكيل التفاعلية؟](/ar/q/proxy-identity-hazard) · [لماذا أفقد التفاعلية عند تفكيك كائن reactive؟](/ar/q/reactive-destructuring-gotcha)

## المراجع

- [التفاعلية في العمق](https://vuejs.org/guide/extras/reactivity-in-depth.html) - وثائق Vue.js
- [أساسيات التفاعلية](https://vuejs.org/guide/essentials/reactivity-fundamentals.html) - وثائق Vue.js
- [reactive()](https://vuejs.org/api/reactivity-core.html#reactive) - وثائق Vue.js
