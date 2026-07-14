---
order: 14
title: 'ما هو العرض الشرطي في Vue؟'
difficulty: 'beginner'
tags: ['directives']
summary: 'v-if يضيف/يزيل العناصر من DOM. v-show يبدّل عرض CSS. استخدم v-if للتبديل النادر، v-show للتبديل المتكرر.'
---

العرض الشرطي يتحكم في ظهور العناصر في DOM بناءً على حالة تفاعلية. Vue يوفر آليتين: [`v-if`](https://vuejs.org/api/built-in-directives.html#v-if) (يضيف/يزيل العناصر) و [`v-show`](https://vuejs.org/api/built-in-directives.html#v-show) (يبدّل عرض CSS).

## v-if و v-else-if و v-else

هذه التوجيهات تضيف أو تزيل العناصر من DOM بالكامل.

```vue
<template>
  <div v-if="status === 'loading'">Loading...</div>
  <div v-else-if="status === 'error'">Something went wrong</div>
  <div v-else>{{ data }}</div>
</template>

<script setup>
import { ref } from 'vue'

const status = ref('loading')
const data = ref(null)
</script>
```

<PlaygroundLink code="<template>
  <div v-if=&quot;status === 'loading'&quot;>Loading...</div>
  <div v-else-if=&quot;status === 'error'&quot;>Something went wrong</div>
  <div v-else>{{ data }}</div>
</template>
&#10;<script setup>
import { ref } from 'vue'
&#10;const status = ref('loading')
const data = ref(null)
</script>" />

يجب أن تكون العناصر أشقاء. لا يمكنك وضع عناصر أخرى بين `v-if` و `v-else`:

```vue
<!-- Wrong: the <hr> breaks the chain -->
<div v-if="ok">Yes</div>
<hr />
<div v-else>No</div>

<!-- Right: siblings, no gap -->
<div v-if="ok">Yes</div>
<div v-else>No</div>
```

<PlaygroundLink code="<div v-if=&quot;ok&quot;>Yes</div>
<hr />
<div v-else>No</div>
&#10;<div v-if=&quot;ok&quot;>Yes</div>
<div v-else>No</div>" />

## v-if على template

لعرض عناصر متعددة شرطيًا بدون إضافة غلاف إلى DOM:

```vue
<template v-if="loggedIn">
  <h1>Welcome back</h1>
  <p>Your dashboard is ready</p>
</template>
```

<PlaygroundLink code="<template v-if=&quot;loggedIn&quot;>
  <h1>Welcome back</h1>
  <p>Your dashboard is ready</p>
</template>" />

## v-show

`v-show` يبقي العنصر في DOM ويبدّل `display: none`.

```vue
<div v-show="isVisible">Always in the DOM, just hidden</div>
```

<PlaygroundLink code="<div v-show=&quot;isVisible&quot;>Always in the DOM, just hidden</div>" />

## v-if مقابل v-show

|                          | `v-if`                                           | `v-show`                |
| ------------------------ | ------------------------------------------------ | ----------------------- |
| سلوك DOM             | يضيف/يزيل العناصر                            | يبدّل `display: none` |
| تكلفة العرض الأولي      | أرخص إذا كان الشرط خطأ (لم يُعرض شيء) | يُعرض دائمًا         |
| تكلفة التبديل              | مكلف (تدمير + إعادة إنشاء)                   | رخيص (CSS فقط)        |
| يدعم `<template>`    | نعم                                              | لا                      |
| يدعم `v-else`        | نعم                                              | لا                      |
| يشغّل خطافات دورة الحياة | نعم، في كل تبديل                             | فقط في العرض الأول    |

**قاعدة عامة:** استخدم `v-show` للأشياء التي يبدّلها المستخدم بشكل متكرر (علامات تبويب، قوائم منسدلة، تلميحات). استخدم `v-if` للشروط التي نادرًا ما تتغير أو عندما تريد تجنب تكلفة العرض مقدمًا.

## خطأ شائع: v-if مع v-for

لا تضع `v-if` و `v-for` على نفس العنصر أبدًا. في Vue 3، `v-if` له أولوية أعلى، لذا يُشغل قبل `v-for` ولا يمكنه الوصول إلى متغير التكرار.

```vue
<!-- Wrong: v-if can't see "item" -->
<li v-for="item in items" v-if="item.active" :key="item.id">
  {{ item.name }}
</li>

<!-- Right: filter with computed -->
<li v-for="item in activeItems" :key="item.id">
  {{ item.name }}
</li>
```

<PlaygroundLink code="<li v-for=&quot;item in items&quot; v-if=&quot;item.active&quot; :key=&quot;item.id&quot;>
  {{ item.name }}
</li>
&#10;<li v-for=&quot;item in activeItems&quot; :key=&quot;item.id&quot;>
  {{ item.name }}
</li>" />

```ts
const activeItems = computed(() => items.value.filter((i) => i.active))
```

انظر أيضًا: [ما الفرق بين v-if و v-show؟](/ar/q/v-if-vs-v-show) · [لماذا لا يجب استخدام v-if مع v-for؟](/ar/q/v-if-with-v-for)

## المراجع

- [Conditional Rendering](https://vuejs.org/guide/essentials/conditional.html) - Vue.js docs
- [v-if](https://vuejs.org/api/built-in-directives.html#v-if) - Vue.js docs
- [v-show](https://vuejs.org/api/built-in-directives.html#v-show) - Vue.js docs
