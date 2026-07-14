---
order: 30
title: 'لماذا لا يؤثر CSS النطاقي على عناصر المكونات الابنة؟'
difficulty: 'intermediate'
tags: ['components', 'errors', 'teleport']
summary: 'CSS النطاقي يضيف سمات data-v-xxxxx للعناصر. المكونات الابنة لا تحصل على تلك السمة، لذا المحددات لا تتطابق. استخدم :deep() لاستهداف العناصر الابنة.'
---

لأن CSS النطاقي في Vue يعمل بإضافة سمة فريدة `data-v-xxxxx` للعناصر في قالب المكون الحالي وإلحاقها بكل محدد CSS. العناصر التي تُصيَّر بواسطة المكونات الابنة لا تحصل على تلك السمة، لذا المحددات لا تتطابق.

```vue
<template>
  <div class="wrapper">
    <DatePicker />
  </div>
</template>

<style scoped>
/* هذا لن يعمل — .calendar-popup داخل قالب DatePicker */
.wrapper .calendar-popup {
  background: white;
}
</style>
```

<PlaygroundLink code="<template>
  <div class=&quot;wrapper&quot;>
    <DatePicker />
  </div>
</template>
&#10;<style scoped>
/* This won't work — .calendar-popup is inside DatePicker's template */
.wrapper .calendar-popup {
  background: white;
}
</style>" />

CSS المُنشأ يبدو كـ `.wrapper[data-v-abc123] .calendar-popup[data-v-abc123]`، لكن `.calendar-popup` ليس لديه `data-v-abc123`.

## كيفية الإصلاح

استخدم المحدد `:deep()` للاختراق داخل المكونات الابنة:

```vue
<style scoped>
.wrapper :deep(.calendar-popup) {
  background: white;
}

.wrapper :deep(.date-input) {
  border-color: blue;
}
</style>
```

<PlaygroundLink code="<style scoped>
.wrapper :deep(.calendar-popup) {
  background: white;
}
&#10;.wrapper :deep(.date-input) {
  border-color: blue;
}
</style>" />

قم دائمًا بنطاق `:deep()` لفئة أب للحد من وصوله:

```vue
<style scoped>
/* واسع جدًا — يؤثر على كل .btn في أي ابن */
:deep(.btn) {
  background: blue;
}

/* أفضل — فقط .btn داخل .wrapper */
.wrapper :deep(.btn) {
  background: blue;
}
</style>
```

<PlaygroundLink code="<style scoped>
/* Too broad — affects ALL .btn in any child */
:deep(.btn) {
  background: blue;
}
&#10;/* Better — only .btn inside .wrapper */
.wrapper :deep(.btn) {
  background: blue;
}
</style>" />

## استثناء: العنصر الجذر للابن

**العنصر الجذر** للمكون الابن يتأثر بـ CSS النطاقي للأب. Vue يفعل هذا عمدًا حتى يتمكن الآباء من التحكم في التخطيط (الهوامش، الموضع) للأبناء:

```vue
<style scoped>
/* هذا يعمل بدون :deep() — يستهدف العنصر الجذر للابن */
.date-picker {
  margin-bottom: 1rem;
}
</style>
```

<PlaygroundLink code="<style scoped>
/* This works without :deep() — targets child's root element */
.date-picker {
  margin-bottom: 1rem;
}
</style>" />

## الصيغة القديمة (لا تستخدم)

```css
.parent >>> .child {
} /* لا يعمل مع SCSS */
.parent /deep/ .child {
} /* مهمل */
.parent ::v-deep .child {
} /* صيغة Vue 3 القديمة */
```

في Vue 3، `:deep()` هي الصيغة الوحيدة المدعومة.

انظر أيضًا: [كيف تعمل الأنماط النطاقية و CSS Modules والفئات الديناميكية؟](/ar/q/css-scoped-modules-dynamic) · [كيف تتفاعل الأنماط النطاقية مع Teleport؟](/ar/q/teleport-scoped-styles)

## المراجع

- [CSS النطاقي](https://vuejs.org/api/sfc-css-features.html#scoped-css) - وثائق Vue.js
- [المحددات العميقة](https://vuejs.org/api/sfc-css-features.html#deep-selectors) - وثائق Vue.js
