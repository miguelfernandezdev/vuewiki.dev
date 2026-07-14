---
order: 39
title: 'ما الفرق بين المدخلات المتحكم بها وغير المتحكم بها؟'
difficulty: 'intermediate'
tags: ['components', 'forms', 'v-model']
summary: 'المدخلات المتحكم بها تستخدم v-model (الحالة تقود القيمة). المدخلات غير المتحكم بها تترك DOM يملك القيمة وتُقرأ عبر مراجع القالب عند الحاجة.'
---

المدخل المتحكم به قيمته مدفوعة بحالة تفاعلية. كل ضغطة مفتاح تُحدّث الحالة، والحالة تملي ما يعرضه الإدخال. المدخل غير المتحكم به يدير قيمته داخليًا عبر DOM. تقرؤها عند الحاجة (عند الإرسال، عند فقدان التركيز) بدلاً من تتبع كل تغيير.

## متحكم به (v-model)

```vue
<script setup>
import { ref } from 'vue'

const name = ref('')
</script>

<template>
  <input v-model="name" />
  <p>Current value: {{ name }}</p>
</template>
```

<PlaygroundLink code="<script setup>
import { ref } from 'vue'
&#10;const name = ref('')
</script>
&#10;<template>
  <input v-model=&quot;name&quot; />
  <p>Current value: {{ name }}</p>
</template>" />

كل حرف يكتبه المستخدم يتدفق عبر: حدث إدخال → تحديث `name` → إعادة عرض Vue → الإدخال يظهر القيمة الجديدة. لديك دائمًا القيمة الحالية في `name`.

## غير متحكم به (مرجع قالب)

```vue
<script setup>
import { useTemplateRef } from 'vue'

const inputEl = useTemplateRef('name-input')

function handleSubmit() {
  const value = inputEl.value?.value
  console.log('Submitted:', value)
}
</script>

<template>
  <input ref="name-input" />
  <button @click="handleSubmit">Submit</button>
</template>
```

<PlaygroundLink code="<script setup>
import { useTemplateRef } from 'vue'
&#10;const inputEl = useTemplateRef('name-input')
&#10;function handleSubmit() {
  const value = inputEl.value?.value
  console.log('Submitted:', value)
}
</script>
&#10;<template>
  <input ref=&quot;name-input&quot; />
  <button @click=&quot;handleSubmit&quot;>Submit</button>
</template>" />

DOM يملك القيمة. تقرؤها فقط عندما تحتاجها.

## متى تستخدم أيًا منهما

| الموقف                                      | النهج     | لماذا                                                       |
| ---------------------------------------------- | ------------ | --------------------------------------------------------- |
| تحقق في الوقت الفعلي                           | متحكم به   | تحتاج القيمة في كل ضغطة مفتاح                     |
| عرض مشتق (عدد الأحرف، معاينة)     | متحكم به   | الخصائص المحسوبة تعتمد على القيمة                   |
| منطق شرطي (تعطيل الزر حتى يصالح صحيحًا) | متحكم به   | القالب يحتاج وصول تفاعلي                            |
| نموذج بسيط يُرسل عند النقر على زر          | أي منهما يعمل | غير متحكم به أبسط إذا كنت لا تحتاج تحديثات حية    |
| مدخلات الملفات                                    | غير متحكم به | `<input type="file">` للقراءة فقط، v-model لا ينطبق |
| مكتبات DOM تابعة لجهات خارجية                      | غير متحكم به | المكتبة تدير حالة DOM الخاصة بها                     |

## القيم الافتراضية

المدخلات المتحكم بها تضبط القيمة الأولية عبر ref:

```ts
const email = ref('user@example.com')
```

المدخلات غير المتحكم بها تستخدم سمة HTML `value`:

```vue
<input ref="email-input" value="user@example.com" />
```

<PlaygroundLink code="<input ref=&quot;email-input&quot; value=&quot;user@example.com&quot; />" />

## النمط الهجين: v-model البطيء

`v-model.lazy` يزامن بعد أحداث `change` بدلاً من أحداث `input`، مما يعطي أرضية وسطى. حدث `change` يُشتعل عندما يفقد الإدخال التركيز بعد تغيير قيمته:

```vue
<template>
  <!-- Updates only when the user leaves the field after changing it -->
  <input v-model.lazy="search" />
</template>
```

<PlaygroundLink code="<template>
&#10;  <input v-model.lazy=&quot;search&quot; />
</template>" />

هذا يتجنب إعادة العرض عند كل ضغطة مفتاح مع الاحتفاظ بالقيمة في حالة تفاعلية.

## في Vue مقابل React

في React، هذا التمييز أكبر لأن المدخلات غير المتحكم بها تحتاج `useRef` والمدخلات المتحكم بها تسبب إعادة عرض لشجرة المكون بأكملها. في Vue، نظام التفاعل دقيق، لذا المدخلات المتحكم بها تُحدث فقط أجزاء DOM التي تعتمد على القيمة. الفرق في الأداء بين المتحكم به وغير المتحكم به لا يُذكر في Vue. استخدم `v-model` افتراضيًا ما لم يكن لديك سبب محدد لعدم ذلك.

انظر أيضًا: [كيف يعمل v-model على المكونات المخصصة؟](/ar/q/v-model-custom-components) · [كيف تعمل مراجع القالب؟](/ar/q/template-refs) · [كيف تتعامل مع النماذج المعقدة؟](/ar/q/complex-forms)

## المراجع

- [Form Input Bindings](https://vuejs.org/guide/essentials/forms.html) - Vue.js docs
- [Template Refs](https://vuejs.org/guide/essentials/template-refs.html) - Vue.js docs
- [v-model](https://vuejs.org/api/built-in-directives.html#v-model) - Vue.js docs
