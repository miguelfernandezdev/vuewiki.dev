---
order: 33
title: 'كيف تعمل مراجع القالب (template refs)؟'
difficulty: 'intermediate'
tags: ['components', 'composition-api']
summary: "أضف ref=\"الاسم\" في القالب وأعلن ref() مطابقة في السكريبت. بعد التثبيت، يحمل عنصر DOM أو نسخة المكون الفرعي."
---

مراجع القالب تمنحك وصولاً مباشراً إلى عنصر DOM أو نسخة مكون فرعي. تضيف سمة `ref` في القالب وتقرأ القيمة المقابلة في السكريبت بعد تثبيت المكون. اطلع على دليل [مراجع القالب](https://vuejs.org/guide/essentials/template-refs.html) للتفاصيل الكاملة.

## النمط القديم (قبل Vue 3.5)

اسم المتغير في السكريبت يجب أن يطابق سمة `ref` تماماً. إذا لم يتطابقا، يكون المرجع `null` بصمت دون تحذير.

```vue
<script setup>
import { ref, onMounted } from 'vue'

const inputEl = (ref < HTMLInputElement) | (null > null)

onMounted(() => {
  inputEl.value?.focus()
})
</script>

<template>
  <!-- name MUST be "inputEl" to match the variable -->
  <input ref="inputEl" />
</template>
```

<PlaygroundLink code="<script setup>
import { ref, onMounted } from 'vue'
&#10;const inputEl = (ref < HTMLInputElement) | (null > null)
&#10;onMounted(() => {
  inputEl.value?.focus()
})
</script>
&#10;<template>
&#10;  <input ref=&quot;inputEl&quot; />
</template>" />

الجزء الهش: أعد تسمية المتغير أثناء إعادة الهيكلة وينكسر الاتصال بصمت.

## useTemplateRef (Vue 3.5+)

[`useTemplateRef`](https://vuejs.org/guide/essentials/template-refs.html) يفصل اسم المتغير عن سمة ref. الوسيطة النصية هي نقطة الاتصال، ويمكن تسمية المتغير بأي شيء.

```vue
<script setup>
import { useTemplateRef, onMounted } from 'vue'

const searchInput = useTemplateRef('search-box')

onMounted(() => {
  searchInput.value?.focus()
})
</script>

<template>
  <input ref="search-box" type="search" />
</template>
```

<PlaygroundLink code="<script setup>
import { useTemplateRef, onMounted } from 'vue'
&#10;const searchInput = useTemplateRef('search-box')
&#10;onMounted(() => {
  searchInput.value?.focus()
})
</script>
&#10;<template>
  <input ref=&quot;search-box&quot; type=&quot;search&quot; />
</template>" />

الفوائد: إكمال تلقائي في IDE لأسماء المراجع، استنتاج TypeScript أفضل، والأخطاء المطبعية تسبب أخطاء مرئية بدلاً من أصفار صامتة.

## المراجع مع v-for

عند استخدامها داخل `v-for`، يتم ملء المرجع تلقائياً بمصفوفة من العناصر.

> **تحذير:** مصفوفة المرجع لا **تضمن** نفس الترتيب كمصفوفة المصدر. إذا كنت بحاجة إلى مطابقة العناصر مع عناصر المصدر حسب الفهرس، استخدم استراتيجية مختلفة مثل Map بمفتاح معرف العنصر أو مرجع دالة.

### useTemplateRef (Vue 3.5+، موصى به)

```vue
<script setup>
import { useTemplateRef, onMounted } from 'vue'

const itemRefs = useTemplateRef<HTMLLIElement[]>('items')

onMounted(() => {
  itemRefs.value?.forEach(el => {
    console.log(el.textContent)
  })
})
</script>

<template>
  <ul>
    <li v-for="item in items" ref="items" :key="item.id">
      {{ item.text }}
    </li>
  </ul>
</template>
```

<PlaygroundLink code="<script setup>
import { useTemplateRef, onMounted } from 'vue'
&#10;const itemRefs = useTemplateRef<HTMLLIElement[]>('items')
&#10;onMounted(() => {
  itemRefs.value?.forEach(el => {
    console.log(el.textContent)
  })
})
</script>
&#10;<template>
  <ul>
    <li v-for=&quot;item in items&quot; ref=&quot;items&quot; :key=&quot;item.id&quot;>
      {{ item.text }}
    </li>
  </ul>
</template>" />

### نمط ref() (قبل Vue 3.5)

```vue
<script setup>
import { ref, onMounted } from 'vue'

const itemRefs = ref<HTMLLIElement[]>([])

onMounted(() => {
  itemRefs.value.forEach(el => {
    console.log(el.textContent)
  })
})
</script>

<template>
  <ul>
    <li v-for="item in items" ref="itemRefs" :key="item.id">
      {{ item.text }}
    </li>
  </ul>
</template>
```

<PlaygroundLink code="<script setup>
import { ref, onMounted } from 'vue'
&#10;const itemRefs = ref<HTMLLIElement[]>([])
&#10;onMounted(() => {
  itemRefs.value.forEach(el => {
    console.log(el.textContent)
  })
})
</script>
&#10;<template>
  <ul>
    <li v-for=&quot;item in items&quot; ref=&quot;itemRefs&quot; :key=&quot;item.id&quot;>
      {{ item.text }}
    </li>
  </ul>
</template>" />

## المراجع على المكونات

مرجع قالب على مكون فرعي يعطيك نسخة المكون العامة، وليس عنصر DOM. مع `<script setup>`، المكون الفرعي لا يعرض شيئاً افتراضياً. تحتاج `defineExpose` لجعل الخصائص قابلة للوصول.

```vue
<!-- ChildForm.vue -->
<script setup>
import { ref } from 'vue'

const formData = ref({ name: '' })

function validate() {
  return formData.value.name.length > 0
}

defineExpose({ validate })
</script>
```

<PlaygroundLink code="<script setup>
import { ref } from 'vue'
&#10;const formData = ref({ name: '' })
&#10;function validate() {
  return formData.value.name.length > 0
}
&#10;defineExpose({ validate })
</script>" />

```vue
<!-- Parent.vue -->
<script setup>
import { useTemplateRef } from 'vue'

const formRef = useTemplateRef('child-form')

function submit() {
  if (formRef.value?.validate()) {
    // proceed
  }
}
</script>

<template>
  <ChildForm ref="child-form" />
  <button @click="submit">Submit</button>
</template>
```

<PlaygroundLink code="<script setup>
import { useTemplateRef } from 'vue'
&#10;const formRef = useTemplateRef('child-form')
&#10;function submit() {
  if (formRef.value?.validate()) {
    // proceed
  }
}
</script>
&#10;<template>
  <ChildForm ref=&quot;child-form&quot; />
  <button @click=&quot;submit&quot;>Submit</button>
</template>" />

## متى تستخدم مراجع القالب

| الموقف | استخدم مرجعاً؟ |
| ---------------------------------------- | ---------------------------------- |
| تركيز إدخال، تمرير إلى عنصر | نعم |
| دمج مكتبة غير Vue (رسم بياني، خريطة) | نعم |
| قراءة أبعاد العنصر | نعم |
| تغيير نص أو تبديل كلاسات | لا، استخدم بيانات تفاعلية وروابط |
| الاستماع إلى الأحداث | لا، استخدم `@event` |

انظر أيضاً: [ما هو defineExpose ومتى تحتاجه؟](/ar/q/define-expose) · [هل يمكنك استخدام await مباشرة في script setup؟](/ar/q/await-in-script-setup)

## المراجع

- [Template Refs](https://vuejs.org/guide/essentials/template-refs.html) - توثيق Vue.js
- [useTemplateRef](https://vuejs.org/api/composition-api-helpers.html#usetemplateref) - توثيق Vue.js
- [defineExpose](https://vuejs.org/api/sfc-script-setup.html#defineexpose) - توثيق Vue.js
