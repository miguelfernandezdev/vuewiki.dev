---
order: 56
title: 'ما هو defineExpose ومتى تحتاجه؟'
difficulty: 'intermediate'
tags: ['composition-api', 'components']
summary: 'مكونات script setup مغلقة افتراضيًا. defineExpose يعرض الخصائص والطرق بشكل صريح لمراجع القوالب في المكون الأب.'
---

المكونات التي تستخدم [`<script setup>`](https://vuejs.org/api/sfc-script-setup.html) مغلقة افتراضيًا. المكون الأب الذي يلتقط مرجع قالب (template ref) لمكون فرعي يحصل على كائن فارغ ما لم يعرض المكون الفرعي الخصائص بشكل صريح باستخدام [`defineExpose`](https://vuejs.org/api/sfc-script-setup.html#defineexpose). هذا تغيير متعمد عن [Options API](https://vuejs.org/guide/introduction.html#options-api)، حيث كان `this.$refs.child` يعطي وصولًا كاملاً للمثيل بأكمله.

## المشكلة

```vue
<!-- Counter.vue -->
<script setup>
import { ref } from 'vue'

const count = ref(0)
function reset() {
  count.value = 0
}
</script>

<template>
  <span>{{ count }}</span>
</template>
```

<PlaygroundLink code="<script setup>
import { ref } from 'vue'
&#10;const count = ref(0)
function reset() {
  count.value = 0
}
</script>
&#10;<template>
  <span>{{ count }}</span>
</template>" />

```vue
<!-- Parent.vue -->
<script setup>
import { useTemplateRef, onMounted } from 'vue'
const counterRef = useTemplateRef('counter')

onMounted(() => {
  console.log(counterRef.value.count) // undefined
  counterRef.value.reset() // TypeError: ليست دالة
})
</script>

<template>
  <Counter ref="counter" />
</template>
```

<PlaygroundLink code="<script setup>
import { useTemplateRef, onMounted } from 'vue'
const counterRef = useTemplateRef('counter')
&#10;onMounted(() => {
  console.log(counterRef.value.count) // undefined
  counterRef.value.reset() // TypeError: not a function
})
</script>
&#10;<template>
  <Counter ref=&quot;counter&quot; />
</template>" />

المكون الأب يرى `{}` لأنه لم يتم عرض أي شيء.

## الحل

```vue
<!-- Counter.vue -->
<script setup>
import { ref } from 'vue'

const count = ref(0)
const internalState = ref('خاص')

function reset() {
  count.value = 0
}

defineExpose({ count, reset })
// internalState يبقى خاصًا
</script>
```

<PlaygroundLink code="<script setup>
import { ref } from 'vue'
&#10;const count = ref(0)
const internalState = ref('private')
&#10;function reset() {
  count.value = 0
}
&#10;defineExpose({ count, reset })
// internalState stays private
</script>" />

الآن يمكن للمكون الأب الوصول إلى `count` و `reset()`، لكن ليس `internalState`. أنت تتحكم في الواجهة العامة بشكل صريح.

## حالة الاستخدام الشائعة: تغليف العناصر الأصلية

غالبًا ما تعرض مغلفات الإدخال طرقًا أمرية مثل `focus` و `blur`:

```vue
<!-- BaseInput.vue -->
<script setup>
import { ref } from 'vue'

const inputEl = (ref < HTMLInputElement) | (null > null)

defineExpose({
  focus: () => inputEl.value?.focus(),
  blur: () => inputEl.value?.blur()
})
</script>

<template>
  <input ref="inputEl" v-bind="$attrs" />
</template>
```

<PlaygroundLink code="<script setup>
import { ref } from 'vue'
&#10;const inputEl = (ref < HTMLInputElement) | (null > null)
&#10;defineExpose({
  focus: () => inputEl.value?.focus(),
  blur: () => inputEl.value?.blur()
})
</script>
&#10;<template>
  <input ref=&quot;inputEl&quot; v-bind=&quot;$attrs&quot; />
</template>" />

```vue
<!-- Parent.vue -->
<script setup>
import { useTemplateRef } from 'vue'

const input = useTemplateRef('search')

function openSearch() {
  input.value?.focus()
}
</script>

<template>
  <BaseInput ref="search" placeholder="بحث..." />
  <button @click="openSearch">بحث</button>
</template>
```

<PlaygroundLink code="<script setup>
import { useTemplateRef } from 'vue'
&#10;const input = useTemplateRef('search')
&#10;function openSearch() {
  input.value?.focus()
}
</script>
&#10;<template>
  <BaseInput ref=&quot;search&quot; placeholder=&quot;Search...&quot; />
  <button @click=&quot;openSearch&quot;>Search</button>
</template>" />

## متى تستخدم defineExpose

| الحالة                                                         | هل تستخدم defineExpose؟                    |
| -------------------------------------------------------------- | ------------------------------------------ |
| المكون الأب يحتاج استدعاء طرق أمرية (focus, reset, validate)    | نعم                                        |
| المكون الأب يحتاج قراءة حالة الطفل للتنسيق                     | نعم، لكن فكر إذا كانت props/emit أفضل       |
| تدفق بيانات عادي بين الأب والطفل                               | لا، استخدم props و emit                     |
| مكتبة نماذج تحتاج استدعاء validate() على إدخالات الطفل          | نعم                                        |

مراجع المكونات تخلق اقترانًا محكمًا. فضّل props و emit لتدفق البيانات، واحتفظ بـ `defineExpose` للإجراءات الأمرية التي لا تناسب النمط التصريحي.

انظر أيضًا: [كيف تعمل مراجع القوالب؟](/ar/q/template-refs) · [ما هي جميع الماكروات المترجمة في Vue؟](/ar/q/compiler-macros)

## المراجع

- [defineExpose](https://vuejs.org/api/sfc-script-setup.html#defineexpose) - وثائق Vue.js
- [مراجع القوالب](https://vuejs.org/guide/essentials/template-refs.html) - وثائق Vue.js
- [script setup](https://vuejs.org/api/sfc-script-setup.html) - وثائق Vue.js
