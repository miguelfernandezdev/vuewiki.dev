---
order: 11
title: 'لماذا لا يعمل v-show على عناصر template؟'
difficulty: 'beginner'
tags: ['directives', 'errors']
summary: 'v-show يبدّل خاصية display في CSS، لكن عناصر <template> لا تُعرض في DOM. لا يوجد عنصر حقيقي لتعيين display:none عليه. استخدم v-if بدلاً من ذلك.'
---

لأن `v-show` يعمل عن طريق تبديل خاصية CSS `display`، وعناصر `<template>` لا تُعرض في DOM. لا يوجد عنصر حقيقي لتعيين `display: none` عليه.

```vue
<!-- v-show على <template> لا يفعل شيئًا بصمت -->
<template v-show="isVisible">
  <h1>العنوان</h1>
  <p>المحتوى</p>
</template>
<!-- هذه العناصر ستكون مرئية دائمًا -->
```

<PlaygroundLink code="<template v-show=&quot;isVisible&quot;>
  <h1>Title</h1>
  <p>Content</p>
</template>" />

قيد آخر: `v-show` لا يدعم `v-else`.

```vue
<!-- v-else لا يعمل مع v-show -->
<div v-show="isLoggedIn">مرحبًا!</div>
<div v-else>الرجاء تسجيل الدخول</div>
<!-- معطل -->
```

<PlaygroundLink code="<div v-show=&quot;isLoggedIn&quot;>Welcome!</div>
<div v-else>Please log in</div>" />

## كيفية الإصلاح

**لتبديل عناصر متعددة:** استخدم `v-if` على `<template>` (هو يدعمه)، أو لفها في عنصر حقيقي مع `v-show`.

```vue
<!-- v-if يعمل على <template> -->
<template v-if="isVisible">
  <h1>العنوان</h1>
  <p>المحتوى</p>
</template>

<!-- أو لفها في عنصر حقيقي -->
<div v-show="isVisible">
  <h1>العنوان</h1>
  <p>المحتوى</p>
</div>
```

<PlaygroundLink code="<template v-if=&quot;isVisible&quot;>
  <h1>Title</h1>
  <p>Content</p>
</template>
&#10;<div v-show=&quot;isVisible&quot;>
  <h1>Title</h1>
  <p>Content</p>
</div>" />

**لسلوك "else" مع v-show:** استخدم شرطًا منفيًا.

```vue
<div v-show="isLoggedIn">مرحبًا!</div>
<div v-show="!isLoggedIn">الرجاء تسجيل الدخول</div>
```

<PlaygroundLink code="<div v-show=&quot;isLoggedIn&quot;>Welcome!</div>
<div v-show=&quot;!isLoggedIn&quot;>Please log in</div>" />

## مرجع سريع

| الاحتياج                                   | الاستخدام                              |
| ------------------------------------------ | ------------------------------------ |
| تبديل عناصر متعددة بدون غلاف                | `<template v-if>`                    |
| تبديل متكرر، عنصر واحد                      | `v-show` على العنصر                 |
| تبديل متكرر، بحاجة "else"                   | اثنان `v-show` بشرط منفي            |
| فروع v-else / v-else-if                     | `v-if` / `v-else`                    |

انظر أيضًا: [لماذا لا يمكنك استخدام v-if و v-for على نفس العنصر؟](/ar/q/v-if-with-v-for) · [ما هي معدّلات الأحداث؟](/ar/q/event-modifier-order) · [ما هما v-once و v-memo؟](/ar/q/v-once-v-memo)

## المراجع

- [v-show](https://vuejs.org/api/built-in-directives.html#v-show) - وثائق Vue.js
- [v-if vs v-show](https://vuejs.org/guide/essentials/conditional.html#v-if-vs-v-show) - وثائق Vue.js
- [العرض الشرطي](https://vuejs.org/guide/essentials/conditional.html) - وثائق Vue.js
