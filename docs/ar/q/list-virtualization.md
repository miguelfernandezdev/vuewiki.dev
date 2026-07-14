---
order: 124
title: 'كيف تجعل قائمة من آلاف العناصر افتراضية (virtualize)؟'
difficulty: 'advanced'
tags: ['performance', 'slots']
summary: 'اعرض فقط العناصر المرئية في نطاق الرؤية باستخدام مكتبة مثل vue-virtual-scroller. قائمة من 10,000 عنصر تستخدم ~20 عقدة DOM بدلاً من 10,000.'
---

التقديم الافتراضي للقوائم يعرض فقط العناصر المرئية في نطاق الرؤية بدلاً من إنشاء عقد DOM لكل عنصر. قائمة من 10,000 عنصر مع التقديم الافتراضي لا تزال تستخدم حوالي 20 عقدة DOM، نفس قائمة من 100 عنصر.

## المشكلة

```vue
<template>
  <!-- 10,000 مكون UserCard مركبة دفعة واحدة -->
  <div class="list">
    <UserCard v-for="user in users" :key="user.id" :user="user" />
  </div>
</template>
```

<PlaygroundLink code="<template>
&#10;  <div class=&quot;list&quot;>
    <UserCard v-for=&quot;user in users&quot; :key=&quot;user.id&quot; :user=&quot;user&quot; />
  </div>
</template>" />

كل عقدة DOM تستهلك ذاكرة، وتركيب 10,000 مكون يوقف الخيط الرئيسي. المتصفح يتعطل أو ينهار.

## الحل: vue-virtual-scroller

الخيار الأكثر شيوعًا. `RecycleScroller` يعيد تدوير عقد DOM أثناء تمرير المستخدم.

```vue
<template>
  <RecycleScroller
    class="list"
    :items="users"
    :item-size="80"
    key-field="id"
    v-slot="{ item }"
  >
    <UserCard :user="item" />
  </RecycleScroller>
</template>

<script setup>
import { RecycleScroller } from 'vue-virtual-scroller'
import 'vue-virtual-scroller/dist/vue-virtual-scroller.css'
</script>

<style scoped>
.list {
  height: 600px; /* الحاوية يجب أن يكون لها ارتفاع ثابت */
}
</style>
```

<PlaygroundLink code="<template>
  <RecycleScroller
    class=&quot;list&quot;
    :items=&quot;users&quot;
    :item-size=&quot;80&quot;
    key-field=&quot;id&quot;
    v-slot=&quot;{ item }&quot;
  >
    <UserCard :user=&quot;item&quot; />
  </RecycleScroller>
</template>
&#10;<script setup>
import { RecycleScroller } from 'vue-virtual-scroller'
import 'vue-virtual-scroller/dist/vue-virtual-scroller.css'
</script>
&#10;<style scoped>
.list {
  height: 600px; /* container must have a fixed height */
}
</style>" />

للعناصر متغيرة الارتفاع، استخدم `DynamicScroller`:

```vue
<template>
  <DynamicScroller :items="messages" :min-item-size="54" key-field="id">
    <template #default="{ item, index, active }">
      <DynamicScrollerItem :item="item" :active="active" :data-index="index">
        <ChatMessage :message="item" />
      </DynamicScrollerItem>
    </template>
  </DynamicScroller>
</template>
```

<PlaygroundLink code="<template>
  <DynamicScroller :items=&quot;messages&quot; :min-item-size=&quot;54&quot; key-field=&quot;id&quot;>
    <template #default=&quot;{ item, index, active }&quot;>
      <DynamicScrollerItem :item=&quot;item&quot; :active=&quot;active&quot; :data-index=&quot;index&quot;>
        <ChatMessage :message=&quot;item&quot; />
      </DynamicScrollerItem>
    </template>
  </DynamicScroller>
</template>" />

## بديل: @tanstack/vue-virtual

أداة تقديم افتراضي بدون واجهة رسومية تمنحك تحكمًا كاملاً في العرض. لا أنماط مدمجة أو مكون حاوية.

```vue
<template>
  <div ref="parentRef" class="list-container">
    <div
      :style="{
        height: `${virtualizer.getTotalSize()}px`,
        position: 'relative'
      }"
    >
      <div
        v-for="row in virtualizer.getVirtualItems()"
        :key="row.key"
        :style="{
          position: 'absolute',
          top: 0,
          left: 0,
          width: '100%',
          height: `${row.size}px`,
          transform: `translateY(${row.start}px)`
        }"
      >
        <UserCard :user="users[row.index]" />
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useVirtualizer } from '@tanstack/vue-virtual'

const users = ref([
  /* آلاف العناصر */
])
const parentRef = ref(null)

const virtualizer = useVirtualizer({
  count: users.value.length,
  getScrollElement: () => parentRef.value,
  estimateSize: () => 80,
  overscan: 5
})
</script>

<style scoped>
.list-container {
  height: 600px;
  overflow: auto;
}
</style>
```

<PlaygroundLink code="<template>
  <div ref=&quot;parentRef&quot; class=&quot;list-container&quot;>
    <div
      :style=&quot;{
        height: `${virtualizer.getTotalSize()}px`,
        position: 'relative'
      }&quot;
    >
      <div
        v-for=&quot;row in virtualizer.getVirtualItems()&quot;
        :key=&quot;row.key&quot;
        :style=&quot;{
          position: 'absolute',
          top: 0,
          left: 0,
          width: '100%',
          height: `${row.size}px`,
          transform: `translateY(${row.start}px)`
        }&quot;
      >
        <UserCard :user=&quot;users[row.index]&quot; />
      </div>
    </div>
  </div>
</template>
&#10;<script setup>
import { ref } from 'vue'
import { useVirtualizer } from '@tanstack/vue-virtual'
&#10;const users = ref([
  /* thousands of items */
])
const parentRef = ref(null)
&#10;const virtualizer = useVirtualizer({
  count: users.value.length,
  getScrollElement: () => parentRef.value,
  estimateSize: () => 80,
  overscan: 5
})
</script>
&#10;<style scoped>
.list-container {
  height: 600px;
  overflow: auto;
}
</style>" />

## مقارنة المكتبات

| المكتبة                   | النهج                            | الأفضل لـ                     |
| ------------------------- | ----------------------------------- | ---------------------------- |
| `vue-virtual-scroller`    | قائم على المكونات، شامل | إعداد سريع، معظم حالات الاستخدام |
| `@tanstack/vue-virtual`   | Composable بدون واجهة                 | تخطيطات مخصصة، تحكم كامل |
| `vue-virtual-scroll-grid` | تقديم افتراضي ثنائي الأبعاد                   | تخطيطات شبكية/معرض         |

## متى لا تستخدم التقديم الافتراضي

- قوائم أقل من 50-100 عنصر بمحتوى بسيط (الكلفة الإضافية لا تستحق)
- تخطيطات الطباعة حيث يجب عرض كل المحتوى
- محتوى مهم لتحسين محركات البحث يجب أن يكون في HTML الأولي
- سيناريوهات الوصول حيث يجب أن تصل قارئات الشاشة إلى جميع العناصر دفعة واحدة

انظر أيضًا: [كيف تحسن أداء تطبيق Vue؟](/ar/q/performance-optimization) · [كيف تعمل تحسينات استقرار props؟](/ar/q/perf-props-stability) · [كيف تشخص صفحة بطيئة؟](/ar/q/diagnose-slow-page)

## المراجع

- [الأداء](https://vuejs.org/guide/best-practices/performance.html#virtualize-large-lists) - توثيق Vue.js
- [vue-virtual-scroller](https://github.com/Akryum/vue-virtual-scroller) - GitHub
- [@tanstack/virtual](https://tanstack.com/virtual/latest) - توثيق TanStack
