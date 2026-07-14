---
order: 38
title: 'ما هي السمات المنقولة (fallthrough attributes)؟'
difficulty: 'intermediate'
tags: ['components', 'watchers']
summary: 'السمات غير المعلنة في defineProps أو defineEmits (class, style, id, aria-*, المستمعون) تُمرّر تلقائيًا إلى العنصر الجذر للمكون.'
---

السمات المنقولة هي props ومستمعو الأحداث الممررة إلى مكون والتي لم تُعلن في `defineProps` أو `defineEmits`. يقوم Vue تلقائيًا بتوجيهها إلى العنصر الجذر للمكون. يشمل ذلك `class`، `style`، `id`، `data-*`، `aria-*`، ومستمعي الأحداث.

```vue
<!-- المكون الأب -->
<BaseButton class="primary" data-testid="submit" @click="save">
  حفظ
</BaseButton>

<!-- BaseButton.vue (بدون class أو click معلن) -->
<template>
  <button><slot /></button>
</template>

<!-- HTML المُقدّم: السمات تُمرّر إلى عنصر <button> الجذر -->
<button class="primary" data-testid="submit">حفظ</button>
```

<PlaygroundLink code="<BaseButton class=&quot;primary&quot; data-testid=&quot;submit&quot; @click=&quot;save&quot;>
  Save
</BaseButton>
&#10;<template>
  <button><slot /></button>
</template>
&#10;<button class=&quot;primary&quot; data-testid=&quot;submit&quot;>Save</button>" />

## تعطيل التوجيه التلقائي

عندما يحتوي المكون على عناصر جذر متعددة، أو كنت تحتاج تطبيق السمات على عنصر غير جذري، عطّل الوراثة واربط `$attrs` يدويًا:

```vue
<script setup>
defineOptions({ inheritAttrs: false })
</script>

<template>
  <div class="wrapper">
    <!-- وجّه كل السمات إلى الإدخال الداخلي، وليس الغلاف -->
    <input v-bind="$attrs" />
    <span class="icon">🔍</span>
  </div>
</template>
```

<PlaygroundLink code="<script setup>
defineOptions({ inheritAttrs: false })
</script>
&#10;<template>
  <div class=&quot;wrapper&quot;>
&#10;    <input v-bind=&quot;$attrs&quot; />
    <span class=&quot;icon&quot;>🔍</span>
  </div>
</template>" />

## الوصول إلى السمات في script

استخدم `useAttrs()` لقراءة السمات المنقولة في `<script setup>`:

```vue
<script setup>
import { useAttrs } from 'vue'

defineOptions({ inheritAttrs: false })

const attrs = useAttrs()

function handleClick(event: MouseEvent) {
  console.log('منطق داخلي أولاً')
  // وجّه مستمع النقر الأصلي
  const onClick = attrs.onClick as ((e: MouseEvent) => void) | undefined
  onClick?.(event)
}
</script>

<template>
  <button @click="handleClick"><slot /></button>
</template>
```

<PlaygroundLink code="<script setup>
import { useAttrs } from 'vue'
&#10;defineOptions({ inheritAttrs: false })
&#10;const attrs = useAttrs()
&#10;function handleClick(event: MouseEvent) {
  console.log('internal logic first')
  // Forward the original click listener
  const onClick = attrs.onClick as ((e: MouseEvent) => void) | undefined
  onClick?.(event)
}
</script>
&#10;<template>
  <button @click=&quot;handleClick&quot;><slot /></button>
</template>" />

## تسمية السمات في $attrs

| القالب الأب           | المفتاح في `$attrs`        |
| --------------------- | -------------------------- |
| `class="foo"`         | `attrs.class`              |
| `data-id="123"`       | `attrs['data-id']`         |
| `aria-label="..."`    | `attrs['aria-label']`      |
| `@click="fn"`         | `attrs.onClick`            |
| `@custom-event="fn"`  | `attrs.onCustomEvent`      |

السمات بواصلة تحتاج تدوين الأقواس. مستمعو الأحداث يصبحون مفاتيح `onX`.

## useAttrs ليس تفاعليًا

`useAttrs()` يعيد دائمًا أحدث القيم، لكن المراقبين لا يتتبعونه:

```ts
const attrs = useAttrs()

// هذا المراقب لا يُشغل أبدًا عند تغيير السمات
watch(
  () => attrs.class,
  (val) => {
    /* كود ميت */
  }
)

// استخدم onBeforeUpdate بدلاً من ذلك
onBeforeUpdate(() => {
  console.log('السمات الحالية:', attrs)
})
```

إذا كنت تحتاج التفاعل مع سمة محددة تتغير، قم بترقيتها إلى prop باستخدام `defineProps`. الـ Props تفاعلية بالكامل.

## متى تهم السمات المنقولة

| السيناريو                                             | ماذا تفعل                                                       |
| ----------------------------------------------------- | --------------------------------------------------------------- |
| غلاف حول عنصر أصلي (input, button)                    | اترك السمات تمرر، أو اربط `$attrs` بالعنصر الصحيح               |
| مكون بجذور متعددة                                     | عيّن `inheritAttrs: false`، اربط `$attrs` بشكل صريح             |
| تحتاج اعتراض حدث قبل التوجيه                          | اقرأ `attrs.onClick`، استدعه بعد منطقك                          |
| تحتاج وصول تفاعلي إلى سمة محددة                       | رقّها إلى prop مُعلن                                            |

انظر أيضًا: [ما هو defineExpose؟](/ar/q/define-expose) · [ما هي الخانات (slots)؟](/ar/q/slots) · [ما هي المكونات الوظيفية؟](/ar/q/functional-components)

## المراجع

- [السمات المنقولة](https://vuejs.org/guide/components/attrs.html) - وثائق Vue.js
- [useAttrs()](https://vuejs.org/api/composition-api-helpers.html#useattrs) - وثائق Vue.js
- [inheritAttrs](https://vuejs.org/api/options-misc.html#inheritattrs) - وثائق Vue.js
