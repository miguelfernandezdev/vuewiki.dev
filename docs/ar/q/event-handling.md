---
order: 12
title: 'كيف تعمل معالجة الأحداث في Vue؟'
difficulty: 'beginner'
tags: ['directives', 'components']
summary: 'v-on (أو @) يربط مستمعي أحداث DOM في القالب. Vue يقوم بإرفاقهم وإزالتهم تلقائيًا مع دورة حياة المكون.'
---

يستمع Vue لأحداث DOM باستخدام التوجيه [`v-on`](https://vuejs.org/api/built-in-directives.html#v-on)، والمختصر إلى `@`. تربط معالجًا مباشرة في القالب، ويتولى Vue إرفاق وإزالة المستمع مع دورة حياة المكون.

```vue
<template>
  <button @click="count++">تم النقر {{ count }} مرة</button>
</template>

<script setup>
import { ref } from 'vue'
const count = ref(0)
</script>
```

<PlaygroundLink code="<template>
  <button @click=&quot;count++&quot;>Clicked {{ count }} times</button>
</template>
&#10;<script setup>
import { ref } from 'vue'
const count = ref(0)
</script>" />

## المعالجات المضمنة مقابل طرق

```vue
<template>
  <!-- مضمن: تعبير يُقيّم مباشرة -->
  <button @click="count++">+1</button>

  <!-- طريقة: مرجع إلى دالة -->
  <button @click="increment">+1</button>

  <!-- طريقة مع معاملات -->
  <button @click="addAmount(5)">+5</button>

  <!-- الوصول إلى الحدث الأصلي alongside المعاملات المخصصة -->
  <button @click="log('تم النقر', $event)">تسجيل</button>
</template>

<script setup>
import { ref } from 'vue'
const count = ref(0)

function increment() {
  count.value++
}

function addAmount(n: number) {
  count.value += n
}

function log(msg: string, event: MouseEvent) {
  console.log(msg, event.target)
}
</script>
```

<PlaygroundLink code="<template>
&#10;  <button @click=&quot;count++&quot;>+1</button>
&#10;  <button @click=&quot;increment&quot;>+1</button>
&#10;  <button @click=&quot;addAmount(5)&quot;>+5</button>
&#10;  <button @click=&quot;log('clicked', $event)&quot;>Log</button>
</template>
&#10;<script setup>
import { ref } from 'vue'
const count = ref(0)
&#10;function increment() {
  count.value++
}
&#10;function addAmount(n: number) {
  count.value += n
}
&#10;function log(msg: string, event: MouseEvent) {
  console.log(msg, event.target)
}
</script>" />

## معدّلات الأحداث

تستبدل المعدّلات الأنماط الأمرية الشائعة مثل `event.preventDefault()` بصيغة قالب تصريحية.

```vue
<template>
  <!-- منع سلوك المتصفح الافتراضي -->
  <form @submit.prevent="onSubmit">...</form>

  <!-- إيقاف الانتشار إلى العناصر الأب -->
  <button @click.stop="doThis">انقر</button>

  <!-- التشغيل مرة واحدة فقط -->
  <button @click.once="initialize">تهيئة</button>

  <!-- ربط المعدّلات -->
  <a @click.stop.prevent="handleLink">رابط</a>

  <!-- التشغيل فقط إذا كان هدف الحدث هو العنصر نفسه، وليس طفلاً -->
  <div @click.self="onDivClick">
    <button>النقر هنا لن يشغّل onDivClick</button>
  </div>
</template>
```

<PlaygroundLink code="<template>
&#10;  <form @submit.prevent=&quot;onSubmit&quot;>...</form>
&#10;  <button @click.stop=&quot;doThis&quot;>Click</button>
&#10;  <button @click.once=&quot;initialize&quot;>Init</button>
&#10;  <a @click.stop.prevent=&quot;handleLink&quot;>Link</a>
&#10;  <div @click.self=&quot;onDivClick&quot;>
    <button>Clicking here won't trigger onDivClick</button>
  </div>
</template>" />

## معدّلات المفاتيح

```vue
<template>
  <!-- مفاتيح محددة -->
  <input @keyup.enter="submit" />
  <input @keyup.escape="cancel" />

  <!-- مفاتيح المعدّل النظامية -->
  <input @keyup.ctrl.enter="submitAndClose" />
  <div @click.ctrl="selectMultiple">اضغط Ctrl + انقر</div>

  <!-- .exact: التشغيل فقط عند الضغط على هذه المعدّلات بالضبط -->
  <button @click.ctrl.exact="onCtrlClick">Ctrl + Click فقط</button>
</template>
```

<PlaygroundLink code="<template>
&#10;  <input @keyup.enter=&quot;submit&quot; />
  <input @keyup.escape=&quot;cancel&quot; />
&#10;  <input @keyup.ctrl.enter=&quot;submitAndClose&quot; />
  <div @click.ctrl=&quot;selectMultiple&quot;>Hold Ctrl + click</div>
&#10;  <button @click.ctrl.exact=&quot;onCtrlClick&quot;>Ctrl + Click only</button>
</template>" />

## معدّلات أزرار الماوس

```vue
<template>
  <div @click.left="onLeftClick">نقر يسار</div>
  <div @click.right.prevent="onRightClick">نقر يمين (بدون قائمة سياق)</div>
  <div @click.middle="onMiddleClick">نقر وسط</div>
</template>
```

<PlaygroundLink code="<template>
  <div @click.left=&quot;onLeftClick&quot;>Left click</div>
  <div @click.right.prevent=&quot;onRightClick&quot;>Right click (no context menu)</div>
  <div @click.middle=&quot;onMiddleClick&quot;>Middle click</div>
</template>" />

## مرجع سريع

| المعدّل    | يستبدل                                                       |
| ---------- | ------------------------------------------------------------ |
| `.prevent` | `event.preventDefault()`                                     |
| `.stop`    | `event.stopPropagation()`                                    |
| `.once`    | إزالة المستمع بعد أول تشغيل                                  |
| `.self`    | التشغيل فقط إذا `event.target === element`                   |
| `.passive` | `addEventListener({ passive: true })` لأداء التمرير           |
| `.capture` | استخدام وضع الالتقاط بدلاً من الفقاعات                       |

انظر أيضًا: [ما هو الترتيب الصحيح لمعدّلات الأحداث؟](/ar/q/event-modifier-order) · [ما هو التقديم الشرطي في Vue؟](/ar/q/conditional-rendering)

## المراجع

- [معالجة الأحداث](https://vuejs.org/guide/essentials/event-handling.html) - وثائق Vue.js
- [v-on](https://vuejs.org/api/built-in-directives.html#v-on) - وثائق Vue.js
