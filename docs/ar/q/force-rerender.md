---
order: 46
title: 'كيف تجبر مكونًا على إعادة التقديم؟'
difficulty: 'intermediate'
tags: ['components', 'reactivity']
summary: "غيّر خاصية :key للمكون. Vue يدمر المثيل القديم وينشئ جديدًا من الصفر. تجنب $forceUpdate، فهو يشير إلى تفاعل مكسور."
---

غيّر خاصية `key` للمكون. عندما يتغير المفتاح، يقوم Vue بتدمير المثيل القديم وإنشاء جديد من الصفر، مشغّلاً كل خطافات دورة الحياة مرة أخرى ومعيدًا تعيين كل الحالة المحلية. هذه هي الطريقة النظيفة الوحيدة. تقنيات مثل `$forceUpdate` أو زيادة عداد لتشغيل إعادة تقديم هي دائمًا تقريبًا أعراض لإعداد تفاعل مكسور.

## طريقة key

```vue
<template>
  <UserProfile :user="user" :key="user.id" />
</template>
```

<PlaygroundLink code="<template>
  <UserProfile :user=&quot;user&quot; :key=&quot;user.id&quot; />
</template>" />

عندما يتغير `user.id`، يقوم Vue بفك تثبيت `UserProfile` القديم وتثبيت واحد جديد. هذا مفيد عندما يحتوي المكون على حالة داخلية تحتاج إعادة تعيين عندما يتغير الكيان الأساسي (مثل التبديل بين ملفات تعريف المستخدم التي تشارك نفس المسار).

نسخة أكثر صراحة عندما تحتاج مشغلًا يدويًا:

```vue
<script setup>
const componentKey = ref(0)

function forceRecreate() {
  componentKey.value++
}
</script>

<template>
  <ExpensiveComponent :key="componentKey" />
  <button @click="forceRecreate">إعادة تعيين</button>
</template>
```

<PlaygroundLink code="<script setup>
const componentKey = ref(0)
&#10;function forceRecreate() {
  componentKey.value++
}
</script>
&#10;<template>
  <ExpensiveComponent :key=&quot;componentKey&quot; />
  <button @click=&quot;forceRecreate&quot;>Reset</button>
</template>" />

## لماذا نادرًا ما تحتاج هذا

إذا شعرت بالحاجة إلى إجبار إعادة تقديم، فالحالة التفاعلية على الأرجح غير مضبوطة بشكل صحيح. الأوليات [ref](https://vuejs.org/api/reactivity-core.html#ref) و [reactive](https://vuejs.org/api/reactivity-core.html#reactive) يجب أن تتعامل مع معظم الحالات تلقائيًا. الأسباب الشائعة:

**تغيير مصفوفة أو كائن دون تتبع Vue له:**

```ts
// سيء: Vue لا يمكنه رؤية هذا
items[0] = newItem

// جيد: Vue يتتبع هذا
items.value[0] = newItem // مع ref
items[0] = newItem // مع reactive (Proxy يلتقطه)
```

**قراءة قيمة غير تفاعلية في القالب:**

```ts
// سيء: متغير عادي، لا تفاعل
let count = 0

// جيد: ref تفاعلي
const count = ref(0)
```

**توقع تحديث computed عندما لا تتغير تبعياته:**

```ts
// هذا يعيد التقييم فقط عندما تتغير items.value
const total = computed(() => items.value.reduce((sum, i) => sum + i.price, 0))
```

أصلح التفاعل، و Vue يحدث DOM تلقائيًا. هذا هو الهدف من النظام بأكمله.

## $forceUpdate (Options API)

في Options API، `this.$forceUpdate()` يشغل إعادة تقديم المكون دون تدميره. الحالة المحلية والمكونات الفرعية محفوظة:

```ts
// Options API فقط
export default {
  methods: {
    refresh() {
      this.$forceUpdate()
    }
  }
}
```

لا يوجد مكافئ لـ `$forceUpdate` في Composition API لأن الافتراض هو أنه إذا كانت حالتك التفاعلية صحيحة، فلن تحتاجها أبدًا. إذا كنت في `<script setup>` وتظن أنك تحتاج force update، تحقق من إعداد التفاعل الخاص بك.

## متى تكون إعادة التقديم القائمة على key مشروعة

| السيناريو                                                               | لماذا تعمل key                                                      |
| ----------------------------------------------------------------------- | ------------------------------------------------------------------- |
| التبديل بين كيانات على نفس المسار (`/users/1` → `/users/2`)            | تعيد تعيين الحالة المحلية (قيم النموذج، موضع التمرير) للكيان الجديد |
| مكون طرف ثالث بحالة داخلية لا يمكنك التحكم بها                          | تفرض تهيئة جديدة                                                    |
| بعد تغيير اللغة/السمة التي تتطلب إعادة تهيئة كاملة                      | بعض مكتبات i18n تحتاج المكونات لإعادة التثبيت                       |
| إعادة تعيين نموذج إلى حالته الأولية                                     | أبسط من إعادة تعيين كل حقل يدويًا                                   |

## تغيير key مقابل تحديث تفاعلي

|                  | تغيير key                        | تحديث تفاعلي                 |
| ---------------- | -------------------------------- | ---------------------------- |
| خطافات دورة الحياة | كلها تُشغّل مرة أخرى (`onMounted`, إلخ.) | لا شيء يُشغّل              |
| الحالة المحلية   | تُعاد تعيينها إلى القيم الأولية   | محفوظة                       |
| المكونات الفرعية | تُدمر وتُعاد إنشاؤها             | تُصحّح في مكانها             |
| DOM              | يُستبدل بالكامل                  | يُصحّح بشكل طفيف             |
| الأداء           | مكلف (تفكيك كامل + إعداد)        | رخيص (تحديثات مستهدفة)       |

استخدم التحديثات التفاعلية افتراضيًا. احتفظ بإعادة التقديم القائمة على key للحالات التي تحتاج فيها حقًا مثيل مكون جديد.

انظر أيضًا: [كيف يعمل نظام التفاعل في Vue 3؟](/ar/q/reactivity-system) · [هل إعادة تعيين خاصية على كائن تفاعلي يكسر التفاعل؟](/ar/q/reactive-property-reassignment)

## المراجع

- [ref() - وثائق Vue](https://vuejs.org/api/reactivity-core.html#ref)
- [السمات الخاصة: key - وثائق Vue](https://vuejs.org/api/built-in-special-attributes.html#key)
- [أساسيات التفاعل - دليل Vue](https://vuejs.org/guide/essentials/reactivity-fundamentals.html)
