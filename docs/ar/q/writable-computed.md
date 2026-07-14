---
order: 86
title: 'كيف تعمل خصائص computed القابلة للكتابة؟'
difficulty: 'advanced'
tags: ['reactivity', 'pinia', 'v-model']
summary: 'computed مع setter: القراءة تستمد القيمة، الكتابة تحدّث المصدر الأساسي. الاستخدام الشائع: ربط computed ثنائي الاتجاه لتحويلات النماذج.'
---

خاصية [computed](https://vuejs.org/api/reactivity-core.html#computed) العادية للقراءة فقط: تستمد قيمة من تبعيات تفاعلية. writable computed يضيف setter، بحيث يمكنك التعيين له ويقوم setter بتحديث بيانات المصدر الأساسية.

## مثال أساسي

```ts
import { ref, computed } from 'vue'

const firstName = ref('آنا')
const lastName = ref('غارسيا')

const fullName = computed({
  get: () => `${firstName.value} ${lastName.value}`,
  set: (value: string) => {
    const [first, ...rest] = value.split(' ')
    firstName.value = first
    lastName.value = rest.join(' ')
  }
})

console.log(fullName.value) // "آنا غارسيا"

fullName.value = 'لويس فرنانديز'
console.log(firstName.value) // "لويس"
console.log(lastName.value) // "فرنانديز"
```

getter يستمد القيمة. setter يفكك القيمة المعينة إلى المراجع المصدرية.

## مع v-model

خصائص computed القابلة للكتابة مفيدة لربط `v-model` بقيمة مشتقة:

```vue
<script setup>
import { ref, computed } from 'vue'

const price = ref(100)
const taxRate = ref(0.21)

const priceWithTax = computed({
  get: () => price.value * (1 + taxRate.value),
  set: (total: number) => {
    price.value = total / (1 + taxRate.value)
  }
})
</script>

<template>
  <label>
    السعر (مع الضريبة):
    <input v-model.number="priceWithTax" type="number" />
  </label>
  <p>السعر الأساسي: {{ price.toFixed(2) }}</p>
</template>
```

<PlaygroundLink code="<script setup>
import { ref, computed } from 'vue'
&#10;const price = ref(100)
const taxRate = ref(0.21)
&#10;const priceWithTax = computed({
  get: () => price.value * (1 + taxRate.value),
  set: (total: number) => {
    price.value = total / (1 + taxRate.value)
  }
})
</script>
&#10;<template>
  <label>
    Price (with tax):
    <input v-model.number=&quot;priceWithTax&quot; type=&quot;number&quot; />
  </label>
  <p>Base price: {{ price.toFixed(2) }}</p>
</template>" />

المستخدم يعدل المجموع، و setter يحسب السعر الأساسي.

## نمط التنسيق

التحويل بين تنسيق العرض وتنسيق التخزين:

```ts
const dateRaw = ref('2024-03-15')

const dateFormatted = computed({
  get: () => {
    const [y, m, d] = dateRaw.value.split('-')
    return `${d}/${m}/${y}`
  },
  set: (display: string) => {
    const [d, m, y] = display.split('/')
    dateRaw.value = `${y}-${m}-${d}`
  }
})

// dateFormatted.value → "15/03/2024"
// dateFormatted.value = "20/06/2024" → dateRaw يصبح "2024-06-20"
```

## وكيل لحالة المخزن

عندما تحتاج `v-model` على قيمة من مخزن Pinia:

```ts
import { computed } from 'vue'
import { useSettingsStore } from '@/stores/settings'

const store = useSettingsStore()

const theme = computed({
  get: () => store.theme,
  set: (value: string) => store.setTheme(value)
})
```

```vue
<template>
  <select v-model="theme">
    <option value="light">فاتح</option>
    <option value="dark">داكن</option>
  </select>
</template>
```

<PlaygroundLink code="<template>
  <select v-model=&quot;theme&quot;>
    <option value=&quot;light&quot;>Light</option>
    <option value=&quot;dark&quot;>Dark</option>
  </select>
</template>" />

## القواعد

- يجب على setter تحديث المصادر التي يقرأ منها getter. إذا لم يفعل، ستكون قيمة computed قديمة.
- لا تقم بعمليات غير متزامنة أو تأثيرات جانبية في getters. Setters يمكنها تشغيل تأثيرات جانبية (مثل إجراءات المخزن) لأنها تُستدعى صراحة.
- إذا وجدت نفسك تكتب منطقًا معقدًا في setter، فكر فيما إذا كانت دالة أو مراقب ستكون أوضح.

## متى تستخدم computed القابل للكتابة

| السيناريو                             | computed قابل للكتابة؟         |
| ------------------------------------ | -------------------------- |
| v-model على قيمة مشتقة/منسقة | نعم                        |
| ربط ثنائي الاتجاه بخاصية مخزن  | نعم                        |
| تحويل الوحدات (كم/ميل، مئوي/فهرنهايت)      | نعم                        |
| تحويل معقد متعدد الخطوات    | على الأرجح لا، استخدم دالة |
| عمليات غير متزامنة عند التعيين              | لا، استخدم مراقب          |

انظر أيضًا: [ما الفرق بين computed و watch؟](/ar/q/computed-vs-watch) · [كيف يعمل v-model في Vue مع المكونات؟](/ar/q/v-model-custom-components)

## المراجع

- [computed() - وثائق Vue](https://vuejs.org/api/reactivity-core.html#computed)
- [v-model - دليل Vue](https://vuejs.org/guide/components/v-model.html)
- [الخصائص المحسوبة - دليل Vue](https://vuejs.org/guide/essentials/computed.html)
