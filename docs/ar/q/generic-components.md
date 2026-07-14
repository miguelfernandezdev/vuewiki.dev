---
order: 111
title: 'كيف تعمل المكونات العامة (generic) مع TypeScript؟'
difficulty: 'advanced'
tags: ['typescript', 'components', 'v-model', 'slots']
summary: 'الخاصية generic على <script setup> (Vue 3.3+) تعلن معاملات نوع تتدفق عبر props و emits و slots لسلامة أنواع كاملة.'
---

المكونات العامة تسمح لك بكتابة مكون واحد يعمل مع أنواع بيانات مختلفة مع الحفاظ على سلامة الأنواع الكاملة. الخاصية `generic` على `<script setup>` (Vue 3.3+) تعلن معاملات نوع تتدفق عبر props و emits و slots.

## مثال أساسي

```vue
<!-- GenericList.vue -->
<script setup lang="ts" generic="T">
defineProps<{
  items: T[]
  selected?: T
}>()

defineEmits<{
  select: [item: T]
}>()
</script>

<template>
  <ul>
    <li
      v-for="(item, index) in items"
      :key="index"
      @click="$emit('select', item)"
    >
      <slot :item="item" />
    </li>
  </ul>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot; generic=&quot;T&quot;>
defineProps<{
  items: T[]
  selected?: T
}>()
&#10;defineEmits<{
  select: [item: T]
}>()
</script>
&#10;<template>
  <ul>
    <li
      v-for=&quot;(item, index) in items&quot;
      :key=&quot;index&quot;
      @click=&quot;$emit('select', item)&quot;
    >
      <slot :item=&quot;item&quot; />
    </li>
  </ul>
</template>" />

```vue
<!-- Parent.vue -->
<script setup lang="ts">
import { ref } from 'vue'

interface User {
  id: number
  name: string
}

const users = ref<User[]>([
  { id: 1, name: 'آنا' },
  { id: 2, name: 'لويس' }
])

function onSelect(user: User) {
  // user معنون كـ User، وليس unknown
  console.log(user.name)
}
</script>

<template>
  <GenericList :items="users" @select="onSelect">
    <template #default="{ item }">
      <!-- item معنون كـ User -->
      {{ item.name }}
    </template>
  </GenericList>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
import { ref } from 'vue'
&#10;interface User {
  id: number
  name: string
}
&#10;const users = ref<User[]>([
  { id: 1, name: 'Ana' },
  { id: 2, name: 'Luis' }
])
&#10;function onSelect(user: User) {
  // user is typed as User, not unknown
  console.log(user.name)
}
</script>
&#10;<template>
  <GenericList :items=&quot;users&quot; @select=&quot;onSelect&quot;>
    <template #default=&quot;{ item }&quot;>
&#10;      {{ item.name }}
    </template>
  </GenericList>
</template>" />

TypeScript يستنتج `T = User` من خاصية `items`. حدث `select` وخانة `item` كلاهما معنون كـ `User` تلقائيًا.

## معاملات نوع متعددة

```vue
<script setup lang="ts" generic="T, U extends string">
defineProps<{
  data: T[]
  labelKey: U
}>()
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot; generic=&quot;T, U extends string&quot;>
defineProps<{
  data: T[]
  labelKey: U
}>()
</script>" />

## القيود

يمكنك تقييد الأنواع العامة باستخدام `extends`:

```vue
<script setup lang="ts" generic="T extends { id: number }">
defineProps<{
  items: T[]
}>()
</script>

<template>
  <div v-for="item in items" :key="item.id">
    <!-- TypeScript يعلم أن item.id موجود -->
    <slot :item="item" />
  </div>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot; generic=&quot;T extends { id: number }&quot;>
defineProps<{
  items: T[]
}>()
</script>
&#10;<template>
  <div v-for=&quot;item in items&quot; :key=&quot;item.id&quot;>
&#10;    <slot :item=&quot;item&quot; />
  </div>
</template>" />

## استيراد الأنواع في تصريحات generic

```vue
<script setup lang="ts" generic="T extends BaseItem">
import type { BaseItem } from '@/types'

defineProps<{
  items: T[]
}>()
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot; generic=&quot;T extends BaseItem&quot;>
import type { BaseItem } from '@/types'
&#10;defineProps<{
  items: T[]
}>()
</script>" />

## قبل Vue 3.3

بدون الخاصية `generic`، كان عليك استخدام `defineComponent` مع دالة تقديم أو JSX للحصول على أنواع عامة، والذي كان أكثر تكرارًا بشكل ملحوظ:

```tsx
import { defineComponent } from 'vue'

function createGenericList<T>() {
  return defineComponent({
    props: { items: Array as () => T[] },
    setup(props) {
      return () => (
        <ul>
          {props.items?.map((item) => (
            <li>{String(item)}</li>
          ))}
        </ul>
      )
    }
  })
}
```

الخاصية `generic` تجعل هذا النمط متاحًا مع قوالب SFC العادية.

## متى تستخدم المكونات العامة

| السيناريو                                        | عام؟                  |
| ------------------------------------------------ | --------------------- |
| قائمة/جدول/محدد يعمل مع أي نوع بيانات             | نعم                    |
| غلاف حقل نموذج مع v-model معنون                  | نعم                    |
| مكون يعمل دائمًا مع نوع معروف                     | لا، استخدم أنواع ملموسة |
| مكونات واجهة مستخدم بسيطة (أزرار، بطاقات، نوافذ منبثقة) | لا                    |

انظر أيضًا: [كيف تعلن عن props باستخدام TypeScript؟](/ar/q/props-with-typescript) · [كيف تكتب أنواع الخانات باستخدام defineSlots؟](/ar/q/define-slots-typing) · [ما هي قيود أنواع defineProps؟](/ar/q/defineprops-type-limitations)

## المراجع

- [المكونات العامة](https://vuejs.org/api/sfc-script-setup.html#generics) - وثائق Vue.js
- [كتابة أنواع Props للمكونات](https://vuejs.org/guide/typescript/composition-api.html#typing-component-props) - وثائق Vue.js
