---
order: 13
title: 'كيف يعمل عرض القوائم مع v-for؟'
difficulty: 'beginner'
tags: ['directives']
summary: 'v-for يتكرر عبر المصفوفات، الكائنات، الأرقام، والنصوص. قدم دائمًا :key فريدًا حتى يتمكن Vue من تتبع وإعادة استخدام عناصر DOM بكفاءة.'
---

[`v-for`](https://vuejs.org/guide/essentials/list.html) يتكرر عبر المصفوفات، الكائنات، الأرقام، والنصوص لعرض قائمة من العناصر. يعمل مثل حلقة `for...of` في JavaScript، لكن داخل القالب.

## المصفوفات

```vue
<template>
  <ul>
    <li v-for="item in items" :key="item.id">
      {{ item.name }}
    </li>
  </ul>
</template>

<script setup>
import { ref } from 'vue'

const items = ref([
  { id: 1, name: 'تفاحة' },
  { id: 2, name: 'موزة' },
  { id: 3, name: 'كرز' }
])
</script>
```

<PlaygroundLink code="<template>
  <ul>
    <li v-for=&quot;item in items&quot; :key=&quot;item.id&quot;>
      {{ item.name }}
    </li>
  </ul>
</template>
&#10;<script setup>
import { ref } from 'vue'
&#10;const items = ref([
  { id: 1, name: 'Apple' },
  { id: 2, name: 'Banana' },
  { id: 3, name: 'Cherry' }
])
</script>" />

الوسيط الثاني يعطيك الفهرس:

```vue
<li v-for="(item, index) in items" :key="item.id">
  {{ index }}. {{ item.name }}
</li>
```

<PlaygroundLink code="<li v-for=&quot;(item, index) in items&quot; :key=&quot;item.id&quot;>
  {{ index }}. {{ item.name }}
</li>" />

## الكائنات

```vue
<template>
  <div v-for="(value, key, index) in user" :key="key">
    {{ index }}. {{ key }}: {{ value }}
  </div>
</template>

<script setup>
const user = { name: 'آنا', role: 'مطور', level: 'كبير' }
</script>
```

<PlaygroundLink code="<template>
  <div v-for=&quot;(value, key, index) in user&quot; :key=&quot;key&quot;>
    {{ index }}. {{ key }}: {{ value }}
  </div>
</template>
&#10;<script setup>
const user = { name: 'Ana', role: 'Dev', level: 'Senior' }
</script>" />

## النطاقات

```vue
<!-- يعرض 1 إلى 5 -->
<span v-for="n in 5" :key="n">{{ n }}</span>
```

<PlaygroundLink code="<span v-for=&quot;n in 5&quot; :key=&quot;n&quot;>{{ n }}</span>" />

## لماذا :key مهم

بدون `:key`، Vue يعيد استخدام عناصر DOM حسب الموضع. هذا ينكسر عند إعادة ترتيب العناصر أو إزالتها أو إدراجها في المنتصف، لأن حالة المكون وحالة DOM تصبح غير متزامنة.

```vue
<!-- خطأ: الفهرس كمفتاح له نفس مشكلة عدم وجود مفتاح عند إعادة الترتيب -->
<li v-for="(item, index) in items" :key="index">...</li>

<!-- صحيح: معرف فريد ومستقر -->
<li v-for="item in items" :key="item.id">...</li>
```

<PlaygroundLink code="<li v-for=&quot;(item, index) in items&quot; :key=&quot;index&quot;>...</li>
&#10;<li v-for=&quot;item in items&quot; :key=&quot;item.id&quot;>...</li>" />

## v-for على template

عندما تحتاج لعرض عناصر متعددة لكل تكرار بدون غلاف:

```vue
<template>
  <ul>
    <template v-for="item in items" :key="item.id">
      <li>{{ item.name }}</li>
      <li class="divider" role="presentation"></li>
    </template>
  </ul>
</template>
```

<PlaygroundLink code="<template>
  <ul>
    <template v-for=&quot;item in items&quot; :key=&quot;item.id&quot;>
      <li>{{ item.name }}</li>
      <li class=&quot;divider&quot; role=&quot;presentation&quot;></li>
    </template>
  </ul>
</template>" />

## v-for مع المكونات

```vue
<template>
  <UserCard
    v-for="user in users"
    :key="user.id"
    :user="user"
    @remove="removeUser(user.id)"
  />
</template>
```

<PlaygroundLink code="<template>
  <UserCard
    v-for=&quot;user in users&quot;
    :key=&quot;user.id&quot;
    :user=&quot;user&quot;
    @remove=&quot;removeUser(user.id)&quot;
  />
</template>" />

الـ Props لا تُحقن تلقائيًا من التكرار. يجب ربطها بشكل صريح.

## تغيير المصفوفات مقابل استبدالها

Vue يكتشف استدعاءات دوال التغيير (`push`، `pop`، `shift`، `unshift`، `splice`، `sort`، `reverse`) على المصفوفات التفاعلية ويحدث DOM. للدوال غير المغيرة (`filter`، `map`، `concat`)، عيّن النتيجة مرة أخرى إلى ref:

```ts
// تغيير: Vue يكتشف هذا
items.value.push({ id: 4, name: 'تمر' })

// استبدال: عيّن المصفوفة الجديدة
items.value = items.value.filter((i) => i.name !== 'موزة')
```

انظر أيضًا: [ما هو الغرض من :key في v-for؟](/ar/q/v-for-key)

## المراجع

- [عرض القوائم](https://vuejs.org/guide/essentials/list.html) - توثيق Vue.js
- [v-for](https://vuejs.org/api/built-in-directives.html#v-for) - توثيق Vue.js
