---
order: 9
title: 'ما هو الغرض من :key في v-for؟'
difficulty: 'beginner'
tags: ['directives']
summary: ':key يعطي كل عنصر قائمة هوية ثابتة حتى يتمكن Vue من إعادة استخدام وإعادة ترتيب عناصر DOM بشكل صحيح بدلاً من التصحيح حسب الموضع.'
---

عندما يعرض Vue قائمة باستخدام [`v-for`](https://vuejs.org/guide/essentials/list.html)، يحتاج إلى طريقة لمعرفة أي عنصر DOM يتوافق مع أي عنصر في المصفوفة. سمة `:key` هي ذلك المعرف. بدونها (أو بمفتاح سيء)، يتخذ Vue اختصارات يمكن أن تسبب أخطاء حقيقية.

## ما الخطأ الذي يحدث بدون مفتاح مناسب

بدون مفتاح فريد، يعيد Vue استخدام عناصر DOM حسب الموضع. إذا أزلت العنصر الثاني من قائمة، لا يزيل Vue عنصر `<li>` الثاني. بدلاً من ذلك، يُحدث نصوص العناصر 2، 3، 4... ويزيل العنصر الأخير. هذا فعال للنصوص البسيطة، لكنه ينكسر عندما يكون للعناصر حالتها الخاصة.

```vue
<script setup lang="ts">
import { ref } from 'vue'

const items = ref([
  { id: 1, name: 'Apple' },
  { id: 2, name: 'Banana' },
  { id: 3, name: 'Cherry' }
])

function removeFirst() {
  items.value.shift()
}
</script>

<template>
  <!-- key=index: after removing Apple, the input that had Apple's
       typed text now sits next to Banana — state is mismatched -->
  <div v-for="(item, index) in items" :key="index">
    <span>{{ item.name }}</span>
    <input placeholder="Type something" />
  </div>

  <!-- key=item.id: Vue correctly removes Apple's entire DOM node,
       Banana and Cherry keep their inputs and state -->
  <div v-for="item in items" :key="item.id">
    <span>{{ item.name }}</span>
    <input placeholder="Type something" />
  </div>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
import { ref } from 'vue'
&#10;const items = ref([
  { id: 1, name: 'Apple' },
  { id: 2, name: 'Banana' },
  { id: 3, name: 'Cherry' }
])
&#10;function removeFirst() {
  items.value.shift()
}
</script>
&#10;<template>
&#10;  <div v-for=&quot;(item, index) in items&quot; :key=&quot;index&quot;>
    <span>{{ item.name }}</span>
    <input placeholder=&quot;Type something&quot; />
  </div>
&#10;  <div v-for=&quot;item in items&quot; :key=&quot;item.id&quot;>
    <span>{{ item.name }}</span>
    <input placeholder=&quot;Type something&quot; />
  </div>
</template>" />

اكتب شيئاً في كل إدخال، ثم أزل العنصر الأول. مع `key=index`، تتخلخل الإدخالات. مع `key=item.id`، تُزال عقدة DOM الصحيحة ويبقى كل شيء في مكانه.

## القواعد

1. **استخدم دائماً `:key`** على عناصر `v-for`.
2. **استخدم معرفاً فريداً ومستقراً**: `id` من بياناتك، مفتاح أساسي من قاعدة البيانات، slug. شيء يبقى ثابتاً عبر عمليات إعادة العرض.
3. **لا تستخدم فهرس المصفوفة أبداً كمفتاح** إذا كان من الممكن إعادة ترتيب العناصر أو إدراجها أو إزالتها. يتغير الفهرس عندما تتغير المصفوفة، مما يهزم الغرض.
4. **المفاتيح يجب أن تكون بدائية**: سلاسل أو أرقام. الكائنات لا تعمل.

```vue
<!-- Good: stable ID from the data -->
<li v-for="user in users" :key="user.id">{{ user.name }}</li>

<!-- Good: stable unique string -->
<li v-for="tab in tabs" :key="tab.slug">{{ tab.label }}</li>

<!-- Bad: index shifts when array changes -->
<li v-for="(item, i) in items" :key="i">{{ item.name }}</li>
```

<PlaygroundLink code="<li v-for=&quot;user in users&quot; :key=&quot;user.id&quot;>{{ user.name }}</li>
&#10;<li v-for=&quot;tab in tabs&quot; :key=&quot;tab.slug&quot;>{{ tab.label }}</li>
&#10;<li v-for=&quot;(item, i) in items&quot; :key=&quot;i&quot;>{{ item.name }}</li>" />

## متى يكون الفهرس مقبولاً

إذا كانت القائمة **ثابتة** (لا يُعاد ترتيبها أبداً، لا إضافات أو حذف) والعناصر ليس لها حالة داخلية (لا إدخالات، لا مكونات فرعية)، فإن `key=index` لن يسبب أخطاء. لكن استخدام معرف حقيقي هو عادة آمنة لا تكلف شيئاً.

انظر أيضاً: [كيف يعرض v-for القوائم؟](/ar/q/list-rendering-v-for) · [ما الفرق بين v-if و v-show؟](/ar/q/v-if-vs-v-show)

## المراجع

- [Maintaining State with key](https://vuejs.org/guide/essentials/list.html#maintaining-state-with-key) - توثيق Vue.js
- [v-for](https://vuejs.org/api/built-in-directives.html#v-for) - توثيق Vue.js
- [List Rendering](https://vuejs.org/guide/essentials/list.html) - توثيق Vue.js
