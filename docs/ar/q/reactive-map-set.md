---
order: 89
title: 'كيف تعمل Maps و Sets التفاعلية في Vue 3؟'
difficulty: 'advanced'
tags: ['reactivity', 'watchers']
summary: 'reactive() تدعم Map و Set و WeakMap و WeakSet أصليًا. Vue يعترض طرق المجموعات (get, set, add, delete) للتتبع التلقائي.'
---

Vue 3 [reactive()](https://vuejs.org/api/reactivity-core.html#reactive) تدعم `Map` و `Set` و `WeakMap` و `WeakSet` مباشرة. الـ [Proxy](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy) يعترض طرق المجموعات مثل `get` و `set` و `add` و `delete` و `has` و `forEach`، متتبعًا القراءات ومشغلاً التحديثات عند الكتابة. تستخدم API JavaScript القياسية، و Vue يتعامل مع التفاعلية بشفافية. يمكنك استخدام إما `reactive()` أو `ref()`؛ كلاهما يعمل. مع `reactive()` تتفاعل مع المجموعة مباشرة؛ مع `ref()` تصل إليها عبر `.value`.

## الاستخدام الأساسي

```vue
<script setup>
const tags = reactive(new Set<string>())
const scores = reactive(new Map<string, number>())

function addTag(tag: string) {
  tags.add(tag)
}

function setScore(name: string, score: number) {
  scores.set(name, score)
}
</script>

<template>
  <div>
    <button @click="addTag('vue')">Add tag</button>
    <span v-for="tag in tags" :key="tag">{{ tag }}</span>
  </div>

  <div>
    <button @click="setScore('Alice', 95)">Set score</button>
    <div v-for="[name, score] in scores" :key="name">
      {{ name }}: {{ score }}
    </div>
  </div>
</template>
```

<PlaygroundLink code="<script setup>
const tags = reactive(new Set<string>())
const scores = reactive(new Map<string, number>())
&#10;function addTag(tag: string) {
  tags.add(tag)
}
&#10;function setScore(name: string, score: number) {
  scores.set(name, score)
}
</script>
&#10;<template>
  <div>
    <button @click=&quot;addTag('vue')&quot;>Add tag</button>
    <span v-for=&quot;tag in tags&quot; :key=&quot;tag&quot;>{{ tag }}</span>
  </div>
&#10;  <div>
    <button @click=&quot;setScore('Alice', 95)&quot;>Set score</button>
    <div v-for=&quot;[name, score] in scores&quot; :key=&quot;name&quot;>
      {{ name }}: {{ score }}
    </div>
  </div>
</template>" />

`v-for` تعمل مباشرة على `Map` و `Set` لأن Vue تتكرر عليها تمامًا مثل المصفوفات. بالنسبة لـ `Map`، كل إدخال يتم تفكيكه كـ `[key, value]`.

## أي الطرق يتم تتبعها

Vue يعترض هذه العمليات:

| العملية                        | متتبعة (قراءة)    | تشغل تحديثًا (كتابة) |
| ------------------------------ | ----------------- | -------------------- |
| `map.get(key)`                 | نعم               | لا                   |
| `map.set(key, value)`          | لا                | نعم                  |
| `map.has(key)`                 | نعم               | لا                   |
| `map.delete(key)`              | لا                | نعم                  |
| `map.size`                     | نعم               | لا                   |
| `map.forEach(fn)`              | نعم (جميع الإدخالات) | لا                |
| `set.add(value)`               | لا                | نعم                  |
| `set.has(value)`               | نعم               | لا                   |
| `set.delete(value)`            | لا                | نعم                  |
| `map.clear()`                  | لا                | نعم                  |
| التكرار (`for...of`, spread)   | نعم (جميع الإدخالات) | لا                 |

هذا يعني أن الخصائص المحسوبة والمراقبين الذين يقرؤون من Map أو Set تفاعلية سيعاد تشغيلهم عند تعديل المجموعة.

## reactive() مقابل ref() مع المجموعات

كلاهما يعمل. `reactive()` تغلف Map/Set مباشرة، لذا تستدعي الطرق بدون `.value`. `ref()` تغلفها، لذا تصل إلى المجموعة عبر `.value`، و Vue تجعل القيمة الداخلية تفاعلية تلقائيًا.

```ts
// reactive(): تفاعل مع Map مباشرة
const map = reactive(new Map())
map.set('key', 'val') // تفاعلي ✅

// ref(): الوصول عبر .value
const map = ref(new Map())
map.value.set('key', 'val') // تفاعلي أيضًا ✅
```

`reactive()` أكثر عملية عندما تقوم فقط بتعديل الإدخالات. `ref()` أفضل عندما قد تحتاج لاستبدال المجموعة بأكملها (مثل تبديلها ببيانات جديدة من API):

```ts
const scores = shallowRef(new Map<string, number>())

async function refresh() {
  const data = await $fetch('/api/scores')
  const newMap = new Map(data.map((d) => [d.name, d.score]))
  scores.value = newMap // يشغل تحديثًا
}
```

## الخصائص المحسوبة على Maps

```vue
<script setup>
const permissions = reactive(
  new Map() < string,
  boolean >
    [
      ['read', true],
      ['write', false],
      ['admin', false]
    ]
)

const activePermissions = computed(() =>
  [...permissions.entries()]
    .filter(([, enabled]) => enabled)
    .map(([name]) => name)
)
</script>

<template>
  <p>Active: {{ activePermissions.join(', ') }}</p>
  <button @click="permissions.set('write', true)">Grant write</button>
</template>
```

<PlaygroundLink code="<script setup>
const permissions = reactive(
  new Map() < string,
  boolean >
    [
      ['read', true],
      ['write', false],
      ['admin', false]
    ]
)
&#10;const activePermissions = computed(() =>
  [...permissions.entries()]
    .filter(([, enabled]) => enabled)
    .map(([name]) => name)
)
</script>
&#10;<template>
  <p>Active: {{ activePermissions.join(', ') }}</p>
  <button @click=&quot;permissions.set('write', true)&quot;>Grant write</button>
</template>" />

`computed` يعاد تقييمه عندما يتغير أي إدخال في Map لأن نشر الـ Map يستدعي المُكرر الخاص بها، والذي يتتبعه Vue.

## متى تستخدم Map/Set بدلاً من الكائنات والمصفوفات العادية

| استخدم Map عندما                                                | استخدم كائنًا عاديًا عندما    |
| --------------------------------------------------------------- | ----------------------------- |
| المفاتيح ليست سلاسل نصية (كائنات، أرقام، رموز)                   | المفاتيح سلاسل نصية فقط       |
| تحتاج ضمان ترتيب الإدراج في التكرار                              | الترتيب لا يهم                |
| تضيف/تزيل المفاتيح بشكل متكرر (Maps محسنة لهذا)                  | الشكل ثابت                    |
| تحتاج `.size` بدون `Object.keys().length`                       | الأداء ليس مصدر قلق           |

| استخدم Set عندما                                    | استخدم مصفوفة عندما                |
| --------------------------------------------------- | ---------------------------------- |
| تحتاج التفرد مفروضًا تلقائيًا                       | التكرار مسموح به                   |
| تتحقق من العضوية كثيرًا (`has()` هو O(1))           | تبحث حسب الفهرس                    |
| تحتاج عمليات الاتحاد/التقاطع/الفرق                   | تحتاج `map`/`filter`/`reduce`     |

## القيود

1. **القيم تفاعلية بعمق عند الوصول إليها عبر Map**: `map.get('key')` يعيد proxy تفاعليًا، لذا التعديلات المتداخلة مثل `map.get('key').nested = 'new'` يتم تتبعها. ومع ذلك، الكائن الأصلي الذي مررته إلى `set()` لا يصبح تفاعليًا. فقط النسخة التي يعيدها `get()` هي التفاعلية.

2. **WeakMap/WeakSet محدودة**: تعمل مع `reactive()` لكن لا يمكنك التكرار عليها أو التحقق من `.size`، مما يحد من فائدتها في القوالب. هي مفيدة بشكل أساسي لحفظ السجلات الداخلية في composables.

3. **مراقبة مفاتيح محددة**: `watch` على Map تفاعلية يراقب المجموعة بأكملها. لمراقبة مفتاح محدد، استخدم دالة getter:

```ts
const config = reactive(new Map<string, string>())

watch(
  () => config.get('theme'),
  (newTheme) => {
    document.documentElement.className = newTheme ?? ''
  }
)
```

انظر أيضًا: [لماذا لا تعمل reactive() مع القيم البدائية؟](/ar/q/reactive-with-primitives) · [ما هو خطر هوية وكيل التفاعلية؟](/ar/q/proxy-identity-hazard)

## المراجع

- [reactive() - وثائق Vue](https://vuejs.org/api/reactivity-core.html#reactive)
- [shallowRef() - وثائق Vue](https://vuejs.org/api/reactivity-advanced.html#shallowref)
- [أساسيات التفاعلية - دليل Vue](https://vuejs.org/guide/essentials/reactivity-fundamentals.html)
