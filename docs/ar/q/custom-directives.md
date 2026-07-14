---
order: 16
title: 'كيف تنشئ توجيهات مخصصة في Vue؟'
difficulty: 'intermediate'
tags: ['directives', 'v-model']
summary: 'التوجيهات المخصصة تعطي وصولاً منخفض المستوى إلى DOM عبر خطافات (mounted, updated, unmounted). استخدمها للتركيز التلقائي أو المراقبين أو التكاملات الخارجية.'
---

[التوجيهات المخصصة](https://vuejs.org/guide/reusability/custom-directives.html) تعطيك وصولاً منخفض المستوى إلى عناصر DOM عندما لا تكون التوجيهات المدمجة (`v-if`، `v-show`، `v-model`) كافية. إنها مثالية لأشياء مثل التركيز التلقائي أو مراقبي التقاطع أو تكامل مكتبات الطرف الثالث.

## الصيغة الأساسية

التوجيه هو كائن مع خطافات دورة حياة تستقبل العنصر وكائن الربط.

```vue
<script setup>
const vFocus = {
  mounted(el: HTMLElement) {
    el.focus()
  }
}
</script>

<template>
  <input v-focus />
</template>
```

<PlaygroundLink code="<script setup>
const vFocus = {
  mounted(el: HTMLElement) {
    el.focus()
  }
}
</script>
&#10;<template>
  <input v-focus />
</template>" />

في `<script setup>`، أي متغير يبدأ بـ `v` متبوعًا بحرف كبير متاح تلقائياً كتوجيه في القالب.

## اختصار الدالة

إذا كنت تحتاج منطقًا فقط في `mounted` و `updated` (الحالة الأكثر شيوعًا)، استخدم دالة عادية:

```vue
<script setup>
const vFocus = (el: HTMLElement) => el.focus()
</script>

<template>
  <input v-focus />
</template>
```

<PlaygroundLink code="<script setup>
const vFocus = (el: HTMLElement) => el.focus()
</script>
&#10;<template>
  <input v-focus />
</template>" />

## خطافات التوجيه

```ts
const vExample = {
  created(el, binding) {}, // before element's attrs/events are applied
  beforeMount(el, binding) {}, // before inserted into DOM
  mounted(el, binding) {}, // element inserted into DOM
  beforeUpdate(el, binding) {}, // before parent component updates
  updated(el, binding) {}, // after parent component updated
  beforeUnmount(el, binding) {},
  unmounted(el, binding) {} // element removed from DOM
}
```

كائن `binding` يحتوي على:

| الخاصية    | الوصف                                                |
| ----------- | ---------------------------------------------------------- |
| `value`     | القيمة الحالية الممررة إلى التوجيه                  |
| `oldValue`  | القيمة السابقة (فقط في `updated`)                     |
| `arg`       | الوسيط بعد النقطتين (`v-dir:arg`)                 |
| `modifiers` | كائن من المعدّلات (`v-dir.mod` يعطي `{ mod: true }`) |

## استخدام الوسائط والمعدّلات والقيم

```vue
<script setup>
const vHighlight = {
  mounted(el: HTMLElement, binding) {
    const color = binding.value || 'yellow'
    const isBold = binding.modifiers.bold

    el.style.backgroundColor = color
    if (isBold) el.style.fontWeight = 'bold'
  },
  updated(el: HTMLElement, binding) {
    el.style.backgroundColor = binding.value || 'yellow'
  }
}
</script>

<template>
  <p v-highlight="'lightblue'">Highlighted</p>
  <p v-highlight.bold="'pink'">Bold and highlighted</p>
</template>
```

<PlaygroundLink code="<script setup>
const vHighlight = {
  mounted(el: HTMLElement, binding) {
    const color = binding.value || 'yellow'
    const isBold = binding.modifiers.bold
&#10;    el.style.backgroundColor = color
    if (isBold) el.style.fontWeight = 'bold'
  },
  updated(el: HTMLElement, binding) {
    el.style.backgroundColor = binding.value || 'yellow'
  }
}
</script>
&#10;<template>
  <p v-highlight=&quot;'lightblue'&quot;>Highlighted</p>
  <p v-highlight.bold=&quot;'pink'&quot;>Bold and highlighted</p>
</template>" />

## التنظيف في إلغاء التثبيت

أي تأثيرات جانبية (مستمعون، مراقبون، مؤقتات) يجب تنظيفها لتجنب تسرب الذاكرة.

```ts
const vResize = {
  mounted(el: HTMLElement) {
    const observer = new ResizeObserver((entries) => {
      console.log(entries[0].contentRect)
    })
    observer.observe(el)
    el._resizeObserver = observer
  },
  unmounted(el: HTMLElement) {
    el._resizeObserver?.disconnect()
  }
}
```

## التسجيل العام

للتوجيهات المستخدمة في جميع أنحاء التطبيق، سجلها على نسخة التطبيق:

```ts
// main.ts
const app = createApp(App)

app.directive('focus', {
  mounted(el) {
    el.focus()
  }
})
```

## متى تستخدم التوجيهات مقابل composables مقابل المكونات

| الاحتياج                                                | استخدم        |
| --------------------------------------------------- | ---------- |
| معالجة DOM مباشرة (تركيز، تمرير، سمات) | توجيه  |
| منطق حالتي قابل لإعادة الاستخدام (جلب، إلغاء ارتداد، مؤقتات)   | Composable |
| واجهة مستخدم قابلة لإعادة الاستخدام مع قالب/هيكل                 | مكون  |

التوجيهات يجب أن تبقى بسيطة. إذا وجدت نفسك تدير حالة معقدة أو تصدر أحداثًا داخل توجيه، فعلى الأرجح تريد composable أو مكون بدلاً من ذلك.

انظر أيضًا: [ما هو composable؟](/ar/q/what-is-a-composable)

## المراجع

- [Custom Directives](https://vuejs.org/guide/reusability/custom-directives.html) - Vue.js docs
