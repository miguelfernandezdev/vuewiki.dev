---
order: 10
title: 'لماذا لا يمكن استخدام v-if و v-for على نفس العنصر؟'
difficulty: 'beginner'
tags: ['directives', 'errors']
summary: 'في Vue 3، v-if يُنفّذ قبل v-for، لذا متغير الحلقة غير متاح. لف بـ <template v-for> وضع v-if على العنصر الداخلي، أو استخدم computed.'
---

لأن الأسبقية بينهما تغيرت من Vue 2 إلى Vue 3، ووضعهما معاً يخلق كوداً غامضاً بغض النظر عن الإصدار.

في **Vue 2**، `v-for` يُنفّذ أولاً. في **Vue 3**، `v-if` يُنفّذ أولاً. هذا يعني أن نفس الكود يتصرف بشكل مختلف:

```vue
<!-- Vue 2: iterates all users, then filters by isActive (works but wasteful) -->
<!-- Vue 3: checks user.isActive BEFORE the loop, but user doesn't exist yet → error -->
<li v-for="user in users" v-if="user.isActive" :key="user.id">
  {{ user.name }}
</li>
```

<PlaygroundLink code="<li v-for=&quot;user in users&quot; v-if=&quot;user.isActive&quot; :key=&quot;user.id&quot;>
  {{ user.name }}
</li>" />

## الطريقة الصحيحة لتصفية قائمة

استخدم خاصية `computed`:

```vue
<script setup lang="ts">
const activeUsers = computed(() => props.users.filter((user) => user.isActive))
</script>

<template>
  <li v-for="user in activeUsers" :key="user.id">
    {{ user.name }}
  </li>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const activeUsers = computed(() => props.users.filter((user) => user.isActive))
</script>
&#10;<template>
  <li v-for=&quot;user in activeUsers&quot; :key=&quot;user.id&quot;>
    {{ user.name }}
  </li>
</template>" />

هذا أفضل من كل النواحي: مخبأ، قابل للاختبار، قابل لإعادة الاستخدام، وبدون غموض.

## الطريقة الصحيحة لإخفاء قائمة كاملة

لف بـ `<template v-if>`:

```vue
<template v-if="shouldShowList">
  <li v-for="user in users" :key="user.id">
    {{ user.name }}
  </li>
</template>
```

<PlaygroundLink code="<template v-if=&quot;shouldShowList&quot;>
  <li v-for=&quot;user in users&quot; :key=&quot;user.id&quot;>
    {{ user.name }}
  </li>
</template>" />

## شرط لكل عنصر داخل الحلقة

استخدم `<template v-for>` مع `v-if` على عنصر فرعي:

```vue
<template v-for="user in users" :key="user.id">
  <li v-if="user.isActive">
    {{ user.name }}
  </li>
</template>
```

<PlaygroundLink code="<template v-for=&quot;user in users&quot; :key=&quot;user.id&quot;>
  <li v-if=&quot;user.isActive&quot;>
    {{ user.name }}
  </li>
</template>" />

قاعدة ESLint `vue/no-use-v-if-with-v-for` تكتشف هذا تلقائياً.

انظر أيضاً: [ما هي معدّلات الأحداث؟](/ar/q/event-modifier-order) · [لماذا لا يعمل v-show على عناصر template؟](/ar/q/v-show-template-limitation) · [ما هما v-once و v-memo؟](/ar/q/v-once-v-memo)

## المراجع

- [v-if with v-for](https://vuejs.org/guide/essentials/list.html#v-for-with-v-if) - توثيق Vue.js
- [Style Guide - Priority A](https://vuejs.org/style-guide/rules-essential.html#avoid-v-if-with-v-for) - توثيق Vue.js
- [List Rendering](https://vuejs.org/guide/essentials/list.html) - توثيق Vue.js
