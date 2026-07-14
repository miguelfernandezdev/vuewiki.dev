---
order: 22
title: 'ما الفرق بين props و state في Vue؟'
difficulty: 'beginner'
tags: ['components', 'reactivity', 'v-model']
summary: 'Props هي بيانات للقراءة فقط تُمرر من المكون الأب. State (ref/reactive) هي بيانات يملكها المكون ويمكنه تعديلها.'
---

Props هي بيانات تُمرر **لأسفل** من المكون الأب. State (البيانات التفاعلية المحلية) هي بيانات **يملكها** المكون ويديرها بنفسه. الفرق الرئيسي: props للقراءة فقط، state للقراءة والكتابة. يتم تعريف state باستخدام [ref](https://vuejs.org/api/reactivity-core.html#ref) أو [reactive](https://vuejs.org/api/reactivity-core.html#reactive).

```vue
<!-- Parent.vue -->
<template>
  <UserCard :name="userName" :role="userRole" />
</template>

<script setup>
import { ref } from 'vue'
const userName = ref('Ana')
const userRole = ref('Developer')
</script>
```

<PlaygroundLink code="<template>
  <UserCard :name=&quot;userName&quot; :role=&quot;userRole&quot; />
</template>
&#10;<script setup>
import { ref } from 'vue'
const userName = ref('Ana')
const userRole = ref('Developer')
</script>" />

```vue
<!-- UserCard.vue -->
<script setup>
// Props: مستلمة من الأب، للقراءة فقط
const props = defineProps<{
  name: string
  role: string
}>()

// State: مملوك لهذا المكون، للقراءة والكتابة
const isExpanded = ref(false)
</script>

<template>
  <div>
    <h2>{{ name }} ({{ role }})</h2>
    <button @click="isExpanded = !isExpanded">
      {{ isExpanded ? 'Collapse' : 'Expand' }}
    </button>
    <p v-if="isExpanded">Profile details here...</p>
  </div>
</template>
```

<PlaygroundLink code="<script setup>
// Props: received from parent, read-only
const props = defineProps<{
  name: string
  role: string
}>()
&#10;// State: owned by this component, read-write
const isExpanded = ref(false)
</script>
&#10;<template>
  <div>
    <h2>{{ name }} ({{ role }})</h2>
    <button @click=&quot;isExpanded = !isExpanded&quot;>
      {{ isExpanded ? 'Collapse' : 'Expand' }}
    </button>
    <p v-if=&quot;isExpanded&quot;>Profile details here...</p>
  </div>
</template>" />

## جنبًا إلى جنب

|                    | Props                              | State                              |
| ------------------ | ---------------------------------- | ---------------------------------- |
| من يتحكم فيه       | المكون الأب                        | المكون نفسه                        |
| قابل للتعديل       | لا (للقراءة فقط)                   | نعم                                |
| يُعرف باستخدام     | `defineProps`                      | `ref()` / `reactive()`             |
| تدفق البيانات      | من الأب إلى الابن (اتجاه واحد)     | داخلي                              |
| يؤدي إلى إعادة التصيير | نعم، عندما يغير الأب القيمة    | نعم، عندما يغيره المكون            |

## لماذا props للقراءة فقط

يفرض Vue تدفق بيانات باتجاه واحد. إذا كان بإمكان المكون الابن تعديل props الخاصة به، ستتغير حالة الأب دون علمه، مما يجعل تدفق البيانات غير قابل للتوقع والأخطاء صعبة التتبع.

```ts
// هذا يثير تحذيرًا في وقت التشغيل
props.name = 'New name' // [Vue warn]: Attempting to mutate prop "name"
```

عندما تحتاج الابن إلى تغيير قيمة يملكها الأب، قم بإصدار حدث:

```vue
<!-- Child -->
<script setup>
const props = defineProps<{ count: number }>()
const emit = defineEmits<{ update: [value: number] }>()
</script>

<template>
  <button @click="emit('update', count + 1)">+1</button>
</template>

<!-- Parent -->
<Counter :count="total" @update="total = $event" />
```

<PlaygroundLink code="<script setup>
const props = defineProps<{ count: number }>()
const emit = defineEmits<{ update: [value: number] }>()
</script>
&#10;<template>
  <button @click=&quot;emit('update', count + 1)&quot;>+1</button>
</template>
&#10;<Counter :count=&quot;total&quot; @update=&quot;total = $event&quot; />" />

## متى تستخدم أيًا منهما

| السيناريو                                              | الاستخدام                      |
| ----------------------------------------------------- | ------------------------------ |
| إعدادات تمرر من الأب (تسمية، لون، حجم)                 | Props                          |
| تبديل واجهة مستخدم محلي للمكون (مفتوح/مغلق، تمرير)     | State                          |
| قيمة إدخال نموذج مشتركة مع الأب                        | Props + emit (أو `v-model`)   |
| بيانات تجلب داخل المكون                                | State                          |
| بيانات تجلبها الأب، يعرضها الابن                       | Props                          |

انظر أيضًا: [هل يمكن تهيئة state بقيمة prop؟](/ar/q/initialize-state-from-prop) · [ما هو نظام التفاعلية في Vue؟](/ar/q/reactivity-system)

## المراجع

- [ref() - وثائق Vue](https://vuejs.org/api/reactivity-core.html#ref)
- [Props - دليل Vue](https://vuejs.org/guide/components/props.html)
- [أحداث المكونات - دليل Vue](https://vuejs.org/guide/components/events.html)
