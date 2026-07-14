---
order: 8
title: 'ما الفرق بين v-if و v-show؟'
difficulty: 'beginner'
tags: ['directives']
summary: 'v-if يُضيف/يزيل عناصر من DOM (تكلفة تبديل أعلى، تكلفة عرض صفرية عند الإخفاء). v-show يبدّل عرض CSS (تبديل رخيص، يُعرض دائماً).'
---

كلاهما يخفي ويظهر العناصر بناءً على شرط، لكنهما يفعلان ذلك بطرق مختلفة تماماً، وهذا الاختلاف له آثار أداء حقيقية.

## v-if: يُضيف ويزيل من DOM

[`v-if`](https://vuejs.org/guide/essentials/conditional.html#v-if) يزيل العنصر بالكامل (وأطفاله، مكوناته، مستمعي الأحداث) من DOM عندما يكون الشرط `false`. عندما يصبح `true`، ينشئ Vue كل شيء من الصفر: يشغّل `setup`، يُثبت المكون، يُشغّل `onMounted`.

```vue
<template>
  <div v-if="showPanel">
    <!-- This entire component is destroyed when showPanel is false -->
    <ExpensiveChart :data="chartData" />
  </div>
</template>
```

<PlaygroundLink code="<template>
  <div v-if=&quot;showPanel&quot;>
&#10;    <ExpensiveChart :data=&quot;chartData&quot; />
  </div>
</template>" />

هذا يعني أن تبديل `v-if` مكلف: يجب على Vue تفكيك وإعادة بناء الشجرة الفرعية DOM في كل مرة. لكن إذا كان الشرط `false` عند العرض الأولي، لا يُنشأ شيء على الإطلاق. تكلفة صفرية.

## v-show: يخفي باستخدام CSS

[`v-show`](https://vuejs.org/guide/essentials/conditional.html#v-show) يعرض العنصر دائماً ويبقيه في DOM. فقط يبدّل `display: none` عليه. المكون يبقى مُثبتاً، حالته محفوظة، ولا تُشتعل خطافات دورة الحياة عند التبديل.

```vue
<template>
  <div v-show="showPanel">
    <!-- Always in the DOM, just hidden via CSS when showPanel is false -->
    <ExpensiveChart :data="chartData" />
  </div>
</template>
```

<PlaygroundLink code="<template>
  <div v-show=&quot;showPanel&quot;>
&#10;    <ExpensiveChart :data=&quot;chartData&quot; />
  </div>
</template>" />

التبديل رخيص (تغيير خاصية CSS واحدة)، لكن العرض الأولي يدفع التكلفة الكاملة حتى لو كان العنصر يبدأ مخفياً.

## متى تستخدم أياً منهما

| السيناريو | الاستخدام | السبب |
| ------------------------------------------------------------- | ------------------------------------------------- | ---------------------------------------------------------- |
| المستخدم يبدّل شيئاً بشكل متكرر (تبويبات، قوائم منسدلة، تلميحات) | `v-show` | تجنب التثبيت/إلغاء التثبيت المتكرر |
| الشرط نادراً ما يتغير (أعلام الميزات، الأذونات) | `v-if` | لا تدفع تكلفة عرض لشيء قد لا يراه المستخدم أبداً |
| شجرة مكونات كبيرة مكلفة في التثبيت | `v-show` إذا يُبدّل كثيراً، `v-if` إذا نادراً ما يُرى | وازن بين التكلفة الأولية وتكلفة التبديل |
| تحتاج `v-else` أو سلاسل `v-else-if` | `v-if` | `v-show` لا يدعم سلاسل else |
| تحتاج لف عناصر متعددة بـ `<template>` | `v-if` | `v-show` لا يعمل على `<template>` |

**الافتراضي هو `v-if`** إلا إذا لديك سبب محدد لإبقاء العنصر في DOM. معظم الشروط في التطبيقات الحقيقية لا تُبدّل بشكل متكرر كافٍ ليكون `v-show` مهماً.

انظر أيضاً: [ما هو العرض الشرطي في Vue؟](/ar/q/conditional-rendering) · [لماذا لا يجب استخدام v-if مع v-for؟](/ar/q/v-if-with-v-for)

## المراجع

- [Conditional Rendering](https://vuejs.org/guide/essentials/conditional.html) - توثيق Vue.js
- [v-if](https://vuejs.org/api/built-in-directives.html#v-if) - توثيق Vue.js
- [v-show](https://vuejs.org/api/built-in-directives.html#v-show) - توثيق Vue.js
