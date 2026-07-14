---
order: 31
title: 'لماذا لا تُطبق الأنماط النطاقية على المحتوى المنقول؟'
difficulty: 'intermediate'
tags: ['components', 'errors', 'suspense', 'teleport']
summary: "العناصر المنقولة تترك الشجرة الفرعية DOM للمكون، لذا سمات data-v النطاقية لا تتطابق. استخدم :global() أو كتلة أنماط غير نطاقية."
---

لأن الأنماط النطاقية تعمل بإضافة سمة `data-v-xxxxx` للعناصر في الشجرة الفرعية DOM للمكون. عندما ينقل `<Teleport>` العناصر إلى جزء مختلف من DOM (مثل `body`)، تترك تلك العناصر الشجرة الفرعية للمكون، لذا تتوقف محددات السمات النطاقية عن العمل.

```vue
<template>
  <Teleport to="body">
    <div class="modal">
      <p class="modal-text">This text won't be styled</p>
    </div>
  </Teleport>
</template>

<style scoped>
/* .modal[data-v-abc123] — but .modal is now under <body>, not here */
.modal {
  background: white;
}

.modal-text {
  color: blue; /* won't apply */
}
</style>
```

<PlaygroundLink code="<template>
  <Teleport to=&quot;body&quot;>
    <div class=&quot;modal&quot;>
      <p class=&quot;modal-text&quot;>This text won't be styled</p>
    </div>
  </Teleport>
</template>
&#10;<style scoped>
/* .modal[data-v-abc123] — but .modal is now under <body>, not here */
.modal {
  background: white;
}
&#10;.modal-text {
  color: blue; /* won't apply */
}
</style>" />

## كيفية الإصلاح

**الخيار 1 (موصى به):** استخدم كتلة أنماط غير نطاقية منفصلة بأسماء كلاس مسبوقة.

```vue
<style scoped>
/* Normal component styles stay scoped */
.trigger-button {
  color: blue;
}
</style>

<style>
/* Teleported content uses non-scoped styles */
.my-modal {
  background: white;
  padding: 20px;
}
.my-modal-text {
  color: blue;
}
</style>
```

<PlaygroundLink code="<style scoped>
/* Normal component styles stay scoped */
.trigger-button {
  color: blue;
}
</style>
&#10;<style>
/* Teleported content uses non-scoped styles */
.my-modal {
  background: white;
  padding: 20px;
}
.my-modal-text {
  color: blue;
}
</style>" />

**الخيار 2:** استخدم CSS Modules. أسماء الكلاسات تُهشم في وقت البناء، لذا النطاق لا يعتمد على موقع DOM.

```vue
<template>
  <Teleport to="body">
    <div :class="$style.modal">
      <p :class="$style.text">Styled correctly</p>
    </div>
  </Teleport>
</template>

<style module>
.modal {
  background: white;
  padding: 20px;
}
.text {
  color: blue;
}
</style>
```

<PlaygroundLink code="<template>
  <Teleport to=&quot;body&quot;>
    <div :class=&quot;$style.modal&quot;>
      <p :class=&quot;$style.text&quot;>Styled correctly</p>
    </div>
  </Teleport>
</template>
&#10;<style module>
.modal {
  background: white;
  padding: 20px;
}
.text {
  color: blue;
}
</style>" />

**الخيار 3:** استخدم `:deep()` من كتلة نطاقية.

```vue
<style scoped>
:deep(.modal) {
  background: white;
}
:deep(.modal-text) {
  color: blue;
}
</style>
```

<PlaygroundLink code="<style scoped>
:deep(.modal) {
  background: white;
}
:deep(.modal-text) {
  color: blue;
}
</style>" />

هذا يعمل لكنه يهزم الغرض من النطاق. CSS Modules أو كتلة غير نطاقية مخصصة هي حلول أنظف للمحتوى المنقول.

انظر أيضاً: [ما هي Teleport و Fragments و Suspense؟](/ar/q/teleport-fragments-suspense) · [كيف تعمل الأنماط النطاقية؟](/ar/q/css-scoped-modules-dynamic) · [لماذا لا تُنسق CSS النطاقية المكونات الفرعية؟](/ar/q/scoped-css-child-components)

## المراجع

- [Teleport](https://vuejs.org/guide/built-ins/teleport.html) - توثيق Vue.js
- [Scoped CSS](https://vuejs.org/api/sfc-css-features.html#scoped-css) - توثيق Vue.js
