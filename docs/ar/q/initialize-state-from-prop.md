---
order: 66
title: 'هل يمكنك تهيئة الحالة بقيمة prop؟ ماذا يحدث؟'
difficulty: 'beginner'
tags: ['reactivity', 'components', 'watchers', 'v-model']
summary: 'نعم. ref(props.value) ينشئ نسخة لمرة واحدة. الـ ref المحلي يصبح مستقلاً: تغييرات prop لن تحدثه، والتغييرات المحلية لن تؤثر على المكون الأب.'
---

نعم، يمكنك استخدام prop كقيمة أولية للحالة المحلية. الـ [ref](https://vuejs.org/api/reactivity-core.html#ref) المحلي يحصل على القيمة الحالية للـ prop في وقت الإنشاء ثم يصبح مستقلاً. تغييرات الـ prop لا تحدث الحالة المحلية، والتغييرات في الحالة المحلية لا تؤثر على المكون الأب. هذا مقصود: ينشئ نسخة باتجاه واحد.

## النمط الأساسي

```vue
<script setup>
const props = defineProps<{ initialCount: number }>()

const count = ref(props.initialCount)
</script>

<template>
  <button @click="count++">{{ count }}</button>
</template>
```

<PlaygroundLink code="<script setup>
const props = defineProps<{ initialCount: number }>()
&#10;const count = ref(props.initialCount)
</script>
&#10;<template>
  <button @click=&quot;count++&quot;>{{ count }}</button>
</template>" />

`count` يبدأ بأي قيمة لـ `initialCount` عندما يُركّب المكون. بعد ذلك، `count` يعيش حياته الخاصة. المكون الأب يمكنه تغيير `initialCount` إلى 999 ولن يتغير `count` المحلي.

## متى يكون هذا النهج صحيحًا

هذا النمط يعمل عندما يكون prop حقًا مجرد قيمة أولية، وليس ربطًا مباشرًا:

```vue
<!-- المكون الأب -->
<UserForm :initial-name="user.name" @save="updateUser" />
```

<PlaygroundLink code="<UserForm :initial-name=&quot;user.name&quot; @save=&quot;updateUser&quot; />" />

```vue
<!-- UserForm.vue -->
<script setup>
const props = defineProps<{ initialName: string }>()
const emit = defineEmits<{ save: [name: string] }>()

const name = ref(props.initialName)
</script>

<template>
  <input v-model="name" />
  <button @click="emit('save', name)">حفظ</button>
</template>
```

<PlaygroundLink code="<script setup>
const props = defineProps<{ initialName: string }>()
const emit = defineEmits<{ save: [name: string] }>()
&#10;const name = ref(props.initialName)
</script>
&#10;<template>
  <input v-model=&quot;name&quot; />
  <button @click=&quot;emit('save', name)&quot;>Save</button>
</template>" />

النموذج يحرر نسخة محلية. بيانات المكون الأب تتغير فقط عندما يحفظ المستخدم بشكل صريح.

## الخطأ: توقع بقائها متزامنة

```vue
<script setup>
const props = defineProps<{ count: number }>()

// هذا ref ينسخ القيمة مرة واحدة فقط
const localCount = ref(props.count)

// عندما يغير المكون الأب props.count، تبقى localCount كما هي
</script>
```

<PlaygroundLink code="<script setup>
const props = defineProps<{ count: number }>()
&#10;// This ref copies the value ONCE
const localCount = ref(props.count)
&#10;// When the parent changes props.count, localCount stays the same
</script>" />

إذا كنت بحاجة إلى أن تتابع القيمة المحلية الـ prop، استخدم [computed](https://vuejs.org/api/reactivity-core.html#computed) أو [watch](https://vuejs.org/api/reactivity-core.html#watch):

```vue
<script setup>
const props = defineProps<{ count: number }>()

// الخيار 1: قيمة مشتقة للقراءة فقط
const doubled = computed(() => props.count * 2)

// الخيار 2: نسخة محلية تُعاد تعيينها عند تغيير prop
const localCount = ref(props.count)
watch(() => props.count, (newVal) => {
  localCount.value = newVal
})
</script>
```

<PlaygroundLink code="<script setup>
const props = defineProps<{ count: number }>()
&#10;// Option 1: read-only derived value
const doubled = computed(() => props.count * 2)
&#10;// Option 2: local copy that resets when prop changes
const localCount = ref(props.count)
watch(() => props.count, (newVal) => {
  localCount.value = newVal
})
</script>" />

## لماذا لا تستخدم prop مباشرة؟

Vue يفرض تدفق البيانات أحادي الاتجاه. Props للقراءة فقط:

```vue
<script setup>
const props = defineProps<{ count: number }>()

// هذا يسبب تحذيرًا في بيئة التطوير
props.count++ // [Vue warn]: Set operation on key "count" of target is invalid
</script>
```

<PlaygroundLink code="<script setup>
const props = defineProps<{ count: number }>()
&#10;// This triggers a warning in development
props.count++ // [Vue warn]: Set operation on key &quot;count&quot; of target is invalid
</script>" />

تغيير prop مباشرة سيغير بيانات المكون الأب من الطفل، مما يجعل من المستحيل تتبع مصدر تغييرات الحالة. الأنماط الصحيحة الثلاثة هي:

1. **استخدم prop مباشرة** (للقراءة فقط): <code v-pre>{{ props.count }}</code>
2. **استخلص قيمة**: `computed(() => props.count * 2)`
3. **انسخ إلى حالة محلية**: `ref(props.count)` للنماذج القابلة للتحرير

## اصطلاح التسمية الشائع

أسبق prop بـ `initial` أو `default` للإشارة إلى أنها قيمة أولية وليست ربطًا مباشرًا:

```vue
<script setup>
const props = defineProps<{
  initialQuery: string
  defaultPageSize: number
}>()

const query = ref(props.initialQuery)
const pageSize = ref(props.defaultPageSize)
</script>
```

<PlaygroundLink code="<script setup>
const props = defineProps<{
  initialQuery: string
  defaultPageSize: number
}>()
&#10;const query = ref(props.initialQuery)
const pageSize = ref(props.defaultPageSize)
</script>" />

هذا يجعل الهدف واضحًا لأي شخص يقرأ قالب المكون الأب: `initial-query="vue"` يعني أن الطفل سيبدأ بـ "vue" لكن قد يختلف.

## Props الكائنات: فخ المرجع

عند نسخ prop كائن، `ref()`` الضحلة تنسخ المرجع، وليس البيانات:

```vue
<script setup>
const props = defineProps<{ initialFilters: { category: string; sort: string } }>()

// سيئ: localFilters.value و props.initialFilters يشيران إلى نفس الكائن
const localFilters = ref(props.initialFilters)
localFilters.value.category = 'new' // يغير كائن المكون الأب أيضًا

// جيد: استخدام spread لإنشاء نسخة حقيقية
const localFilters = ref({ ...props.initialFilters })
</script>
```

<PlaygroundLink code="<script setup>
const props = defineProps<{ initialFilters: { category: string; sort: string } }>()
&#10;// BAD: localFilters.value and props.initialFilters point to the same object
const localFilters = ref(props.initialFilters)
localFilters.value.category = 'new' // mutates the parent's object too
&#10;// GOOD: spread to create a real copy
const localFilters = ref({ ...props.initialFilters })
</script>" />

للكائنات المتداخلة، استخدم `structuredClone(props.initialFilters)` أو أداة نسخ عميق.

انظر أيضًا: [ما الفرق بين props و state في Vue؟](/ar/q/props-vs-state) · [لماذا أفقد التفاعلية عند تفكيك كائن تفاعلي؟](/ar/q/reactive-destructuring-gotcha)

## المراجع

- [ref() - توثيق Vue](https://vuejs.org/api/reactivity-core.html#ref)
- [watch() - توثيق Vue](https://vuejs.org/api/reactivity-core.html#watch)
- [Props - دليل Vue](https://vuejs.org/guide/components/props.html)
