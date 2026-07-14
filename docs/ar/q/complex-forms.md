---
order: 50
title: 'كيف تتعامل مع النماذج المعقدة في Vue؟'
difficulty: 'advanced'
tags: ['components', 'composables', 'v-model']
summary: 'استخدم كائنًا تفاعليًا لبيانات النموذج، وكائنًا موازيًا للأخطاء، واستخرج التحقق في composable. للنماذج الكبيرة، فكر في VeeValidate أو FormKit.'
---

"النموذج المعقد" يعني عادةً واحدًا أو أكثر من: حقول كثيرة، معالجات متعددة الخطوات، أقسام ديناميكية (إضافة/إزالة حقول)، كائنات متداخلة، تحقق عبر الحقول، أو تحقق غير متزامن (تحقق مما إذا كان اسم المستخدم محجوزًا). التحدي ليس في أي حقل فردي. إنه في الحفاظ على تنظيم التحقق والحالة وتتبع التعديل ومنطق الإرسال مع نمو النموذج.

## النمط الأساسي: حالة تفاعلية + تحقق composable

للنماذج التي تبنيها بنفسك (بدون مكتبة)، النمط هو: كائن `reactive` لبيانات النموذج، كائن موازي للأخطاء، ودوال تحقق مستخرجة في composable بحيث تبقى المكونات نظيفة.

```vue
<script setup lang="ts">
import { reactive, computed } from 'vue'

interface UserForm {
  name: string
  email: string
  role: 'admin' | 'user'
}

const form = reactive<UserForm>({
  name: '',
  email: '',
  role: 'user'
})

const errors = reactive<Partial<Record<keyof UserForm, string>>>({})

function validate(field: keyof UserForm) {
  switch (field) {
    case 'name':
      errors.name = form.name.trim() ? undefined : 'Name is required'
      break
    case 'email':
      errors.email = /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email)
        ? undefined
        : 'Invalid email'
      break
  }
}

const isValid = computed(
  () =>
    form.name.trim().length > 0 &&
    /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email) &&
    Object.values(errors).every((e) => !e)
)
</script>

<template>
  <form @submit.prevent="handleSubmit">
    <div>
      <input v-model="form.name" @blur="validate('name')" />
      <span v-if="errors.name">{{ errors.name }}</span>
    </div>

    <div>
      <input v-model="form.email" @blur="validate('email')" />
      <span v-if="errors.email">{{ errors.email }}</span>
    </div>

    <button :disabled="!isValid">Submit</button>
  </form>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
import { reactive, computed } from 'vue'
&#10;interface UserForm {
  name: string
  email: string
  role: 'admin' | 'user'
}
&#10;const form = reactive<UserForm>({
  name: '',
  email: '',
  role: 'user'
})
&#10;const errors = reactive<Partial<Record<keyof UserForm, string>>>({})
&#10;function validate(field: keyof UserForm) {
  switch (field) {
    case 'name':
      errors.name = form.name.trim() ? undefined : 'Name is required'
      break
    case 'email':
      errors.email = /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email)
        ? undefined
        : 'Invalid email'
      break
  }
}
&#10;const isValid = computed(
  () =>
    form.name.trim().length > 0 &amp;&amp;
    /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email) &amp;&amp;
    Object.values(errors).every((e) => !e)
)
</script>
&#10;<template>
  <form @submit.prevent=&quot;handleSubmit&quot;>
    <div>
      <input v-model=&quot;form.name&quot; @blur=&quot;validate('name')&quot; />
      <span v-if=&quot;errors.name&quot;>{{ errors.name }}</span>
    </div>
&#10;    <div>
      <input v-model=&quot;form.email&quot; @blur=&quot;validate('email')&quot; />
      <span v-if=&quot;errors.email&quot;>{{ errors.email }}</span>
    </div>
&#10;    <button :disabled=&quot;!isValid&quot;>Submit</button>
  </form>
</template>" />

هذا يعمل للنماذج البسيطة، لكن لاحظ المشاكل مع نموه: منطق التحقق مدمج في المكون، كل حقل يحتاج توصيلًا يدويًا، ولا يوجد تتبع للتعديل/اللمس.

## استخراج composable لمنطق النموذج القابل لإعادة الاستخدام

عندما تصبح النماذج معقدة، استخرج التحقق وتتبع الحالة إلى [composable](/ar/q/what-is-a-composable):

```ts
import { reactive, computed } from 'vue'

type Rules<T> = Partial<Record<keyof T, (value: any) => string | undefined>>

export function useForm<T extends Record<string, any>>(
  initialValues: T,
  rules: Rules<T>
) {
  const form = reactive({ ...initialValues }) as T
  const errors = reactive<Partial<Record<keyof T, string>>>({})
  const touched = reactive<Partial<Record<keyof T, boolean>>>({})

  function validate(field: keyof T) {
    const rule = rules[field]
    errors[field] = rule ? rule(form[field]) : undefined
  }

  function touch(field: keyof T) {
    touched[field] = true
    validate(field)
  }

  function validateAll() {
    for (const field of Object.keys(rules) as (keyof T)[]) {
      validate(field)
    }
    return Object.values(errors).every((e) => !e)
  }

  const isValid = computed(() =>
    Object.keys(rules).every((field) => !errors[field as keyof T])
  )

  return { form, errors, touched, touch, validate, validateAll, isValid }
}
```

الآن المكون نظيف:

```vue
<script setup lang="ts">
import { useForm } from '@/composables/useForm'

const { form, errors, touch, validateAll, isValid } = useForm(
  { name: '', email: '', role: 'user' as const },
  {
    name: (v) => (v.trim() ? undefined : 'Required'),
    email: (v) =>
      /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(v) ? undefined : 'Invalid email'
  }
)

async function handleSubmit() {
  if (!validateAll()) return
  await fetch('/api/users', { method: 'POST', body: JSON.stringify(form) })
}
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
import { useForm } from '@/composables/useForm'
&#10;const { form, errors, touch, validateAll, isValid } = useForm(
  { name: '', email: '', role: 'user' as const },
  {
    name: (v) => (v.trim() ? undefined : 'Required'),
    email: (v) =>
      /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(v) ? undefined : 'Invalid email'
  }
)
&#10;async function handleSubmit() {
  if (!validateAll()) return
  await fetch('/api/users', { method: 'POST', body: JSON.stringify(form) })
}
</script>" />

## متى تستخدم مكتبة نماذج

ابني composable الخاص بك عندما يكون النموذج خاصًا بتطبيقك ولا يحتاج إلى ميزات معقدة. استخدم مكتبة عندما تحتاج:

- **تحقق قائم على المخطط** (Zod، Yup، Valibot)، مشترك بين الواجهة الأمامية والخلفية
- **معالجات متعددة الخطوات** مع تحقق لكل خطوة
- **حقول مصفوفة ديناميكية** (إضافة/إزالة أقسام متكررة)
- **تحقق غير متزامن** مع إلغاء الارتداد (فحص توفر اسم المستخدم)
- **إمكانية الوصول** (سمات ARIA، إعلانات الأخطاء)

الخيارات الشائعة:

| المكتبة                                              | النهج                                                                        |
| ---------------------------------------------------- | ------------------------------------------------------------------------------- |
| [VeeValidate](https://vee-validate.logaretm.com/v4/) | composables واجهة برمجة التركيب (`useForm`، `useField`)، يعمل مع Zod/Yup/Valibot |
| [FormKit](https://formkit.com/)                      | قائم على المكونات، يعرض المدخلات نيابة عنك، تحقق مدمج وإمكانية وصول  |

كلاهما يتعامل مع الأجزاء المملة (تتبع التعديل، حالة الإرسال، مصفوفات الحقول، عرض الأخطاء) حتى تركز على منطق النموذج الفعلي.

انظر أيضًا: [ما هو composable؟](/ar/q/what-is-a-composable) · [ما هو v-model وكيف يعمل؟](/ar/q/v-model-custom-components) · [كيف تعلن عن الخصائص مع TypeScript؟](/ar/q/props-with-typescript)

## المراجع

- [Form Input Bindings](https://vuejs.org/guide/essentials/forms.html) - Vue.js docs
- [VeeValidate](https://vee-validate.logaretm.com/v4/) - VeeValidate docs
- [FormKit](https://formkit.com/) - FormKit docs
