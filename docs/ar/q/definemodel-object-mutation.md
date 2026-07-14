---
order: 32
title: 'لماذا لا يؤدي تغيير كائن عبر defineModel إلى تحديث المكون الأب؟'
difficulty: 'intermediate'
tags: ['components', 'errors', 'v-model']
summary: 'تغيير الخصائص داخل الكائن لا يغير المرجع، لذا defineModel لن يُصدر حدثًا. استبدل الكائن بالكامل باستخدام spread لتشغيل التحديث.'
---

لأن `defineModel()` يُصدر `update:modelValue` فقط عندما تعيد تعيين `model.value` نفسه. تغيير خاصية داخل الكائن (`model.value.name = 'x'`) يغير الكائن في مكانه دون تغيير المرجع، لذا Vue لا يُطلق حدث `update:modelValue` أبدًا. المراقبون (watchers) في المكون الأب على ربط v-model لن يكتشفوا التغيير، رغم أن قالب المكون الأب لا يزال يعكس التغيير لأن كلا الجانبين يشاركان نفس الكائن التفاعلي.

```vue
<script setup>
const model = defineModel<{ name: string; age: number }>()

function updateName(newName: string) {
  model.value.name = newName // المكون الأب لا يعلم أبدًا
}
</script>
```

<PlaygroundLink code="<script setup>
const model = defineModel<{ name: string; age: number }>()
&#10;function updateName(newName: string) {
  model.value.name = newName // parent never knows
}
</script>" />

## كيفية الإصلاح

**استبدل الكائن بالكامل** حتى يتغير المرجع ويُطلق الحدث.

```ts
function updateName(newName: string) {
  model.value = { ...model.value, name: newName }
}
```

للمصفوفات، نفس الفكرة:

```ts
function addItem(item: string) {
  model.value = { ...model.value, items: [...model.value.items, item] }
}
```

## التداخل العميق يصبح مطوّلاً

```ts
// تحديث متداخل بعمق
model.value = {
  ...model.value,
  user: {
    ...model.value.user,
    address: { ...model.value.user.address, city: 'مدريد' }
  }
}

// structuredClone أنظف للكائنات المعقدة
function updateCity(city: string) {
  const updated = structuredClone(model.value)
  updated.user.address.city = city
  model.value = updated
}
```

## تجنب الانبعاثات المزدوجة غير الضرورية

عند تحديث عدة حقول، اجمعها في تعيين واحد. تعيينان متتاليان باستخدام spread يقرآن `model.value` الصحيح (تعيينات ref متزامنة)، لكن كل منهما ينشئ مرجع كائن جديد، مما يُصدر `update:modelValue` مرتين. هذا مكلف وقد يسبب إعادة تقديم غير ضرورية للمكون الأب.

```ts
// يعمل، لكنه يُصدر update:modelValue مرتين
model.value = { ...model.value, a: '1' }
model.value = { ...model.value, b: '2' }

// أفضل: تعيين واحد، انبعاث واحد
model.value = { ...model.value, a: '1', b: '2' }
```

انظر أيضًا: [كيف يعمل v-model على المكونات المخصصة؟](/ar/q/v-model-custom-components) · [كيف تعمل روابط v-model المتعددة؟](/ar/q/multiple-v-model) · [لماذا يتسبب تغيير props في تحذيرات؟](/ar/q/mutating-props-warning)

## المراجع

- [defineModel()](https://vuejs.org/api/sfc-script-setup.html#definemodel) - وثائق Vue.js
- [v-model في المكونات](https://vuejs.org/guide/components/v-model.html) - وثائق Vue.js
