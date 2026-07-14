---
order: 21
title: 'كيف تعمل الأنماط المحصورة ووحدات CSS والفئات الديناميكية في Vue؟'
difficulty: 'beginner'
tags: ['components', 'styling', 'teleport']
summary: 'الأنماط المحصورة تضيف سمات data-v للعزل. وحدات CSS تُجزئ أسماء الفئات للتفرد. :class و :style يربطان الفئات/الأنماط ديناميكيًا.'
---

مكونات Vue أحادية الملف تقدم ثلاث طرق لتصميم المكونات، كل منها يحل مشكلة مختلفة.

## الأنماط المحصورة

إضافة `scoped` إلى كتلة `<style>` يحد من CSS للمكون الحالي. Vue يضيف سمة `data-v-xxxxx` فريدة لكل عنصر في القالب ويلحقها بكل محدد.

```vue
<style scoped>
.title {
  color: blue;
}
/* Compiles to: .title[data-v-abc123] { color: blue; } */
</style>
```

<PlaygroundLink code="<style scoped>
.title {
  color: blue;
}
/* Compiles to: .title[data-v-abc123] { color: blue; } */
</style>" />

الأنماط لن تتسرب إلى المكونات الأب أو الشقيقة. المكونات الفرعية الداخلية أيضًا غير متأثرة (باستثناء العنصر الجذر للمكون الفرعي).

## وحدات CSS

وحدات CSS تُجزئ أسماء الفئات في وقت البناء. تربطها عبر `$style` بدلاً من كتابة أسماء فئات عادية.

```vue
<template>
  <h1 :class="$style.title">Hello</h1>
</template>

<style module>
.title {
  color: blue;
}
/* Compiles to: .title_abc1 { color: blue; } */
</style>
```

<PlaygroundLink code="<template>
  <h1 :class=&quot;$style.title&quot;>Hello</h1>
</template>
&#10;<style module>
.title {
  color: blue;
}
/* Compiles to: .title_abc1 { color: blue; } */
</style>" />

الميزة على الأنماط المحصورة: الأسماء المجزأة تعمل في أي مكان في DOM، لذا فهي آمنة للمحتوى المنقول والعناصر الديناميكية والتكاملات الخارجية.

## الفئات الديناميكية

Vue يقدم عدة صيغ لربط الفئات ديناميكيًا.

```vue
<template>
  <!-- Object syntax: key is class name, value is condition -->
  <div :class="{ active: isActive, disabled: isDisabled }">...</div>

  <!-- Array syntax: combine multiple sources -->
  <div :class="[baseClass, { active: isActive }]">...</div>

  <!-- With CSS Modules -->
  <div :class="[$style.card, { [$style.active]: isActive }]">...</div>
</template>

<script setup>
import { ref } from 'vue'

const isActive = ref(true)
const isDisabled = ref(false)
const baseClass = ref('card')
</script>
```

<PlaygroundLink code="<template>
&#10;  <div :class=&quot;{ active: isActive, disabled: isDisabled }&quot;>...</div>
&#10;  <div :class=&quot;[baseClass, { active: isActive }]&quot;>...</div>
&#10;  <div :class=&quot;[$style.card, { [$style.active]: isActive }]&quot;>...</div>
</template>
&#10;<script setup>
import { ref } from 'vue'
&#10;const isActive = ref(true)
const isDisabled = ref(false)
const baseClass = ref('card')
</script>" />

## الأنماط المضمنة الديناميكية

```vue
<template>
  <!-- Object syntax -->
  <div :style="{ color: textColor, fontSize: size + 'px' }">...</div>

  <!-- Array syntax: merges multiple style objects -->
  <div :style="[baseStyles, overrideStyles]">...</div>
</template>
```

<PlaygroundLink code="<template>
&#10;  <div :style=&quot;{ color: textColor, fontSize: size + 'px' }&quot;>...</div>
&#10;  <div :style=&quot;[baseStyles, overrideStyles]&quot;>...</div>
</template>" />

Vue يضيف تلقائيًا بادئات البائع لخصائص CSS الخاصة بالمتصفح في وقت التشغيل، لذا لا تحتاج لكتابة `-webkit-` أو `-moz-` بنفسك.

## متى تستخدم ماذا

| الاحتياج                               | استخدم                                       |
| ---------------------------------- | ----------------------------------------- |
| عزل مكون بسيط         | `<style scoped>`                          |
| محتوى منقول أو ديناميكي      | `<style module>`                          |
| تبديل فئة بناءً على حالة      | `:class="{ active: isActive }"`           |
| دمج فئات ثابتة وديناميكية | `:class="['base', { active: isActive }]"` |
| تجاوزات مضمنة لمرة واحدة           | `:style="{ color: x }"`                   |

انظر أيضًا: [لماذا لا تطبق CSS المحصورة على عناصر المكونات الفرعية؟](/ar/q/scoped-css-child-components) · [كيف تتفاعل الأنماط المحصورة مع Teleport؟](/ar/q/teleport-scoped-styles)

## المراجع

- [Scoped CSS](https://vuejs.org/api/sfc-css-features.html#scoped-css) - Vue.js docs
- [CSS Modules](https://vuejs.org/api/sfc-css-features.html#css-modules) - Vue.js docs
- [v-bind() in CSS](https://vuejs.org/api/sfc-css-features.html#v-bind-in-css) - Vue.js docs
