---
order: 45
title: 'كيف تشرح v-model لمطور React؟'
difficulty: 'intermediate'
tags: ['components', 'directives', 'v-model']
summary: 'v-model = value + onChange في React في سطر واحد. إنها سكر نحوي: داخليًا تربط خاصية وتستمع لحدث التحديث.'
---

في React، حالة النموذج دائمًا أحادية الاتجاه: الحالة تتدفق للأسفل عبر `value` والتغييرات تتدفق للأعلى عبر `onChange`. سطران لكل حقل إدخال. في Vue، `v-model` يتعامل مع كلا الاتجاهين في تصريح واحد. إنها سكر نحوي: داخليًا تربط خاصية القيمة وتستمع لحدث التحديث، لكنك تكتب سطرًا واحدًا بدلاً من اثنين. المفاضلة هي بين الصراحة والراحة.

## مقارنة جنبًا إلى جنب

```jsx
// React: صريح، أحادي الاتجاه
function Form() {
  const [name, setName] = useState('')
  return <input value={name} onChange={(e) => setName(e.target.value)} />
}
```

```vue
<!-- Vue: تصريحي، ثنائي الاتجاه -->
<script setup>
const name = ref('')
</script>

<template>
  <input v-model="name" />
</template>
```

<PlaygroundLink code="<script setup>
const name = ref('')
</script>
&#10;<template>
  <input v-model=&quot;name&quot; />
</template>" />

كلاهما يحقق نفس النتيجة. React تتطلب منك ربط `value` و `onChange` بشكل صريح. `v-model` في Vue يربط كليهما نيابة عنك.

## إلى ماذا يتحول v-model

على العناصر الأصلية، `v-model` هو سكر لربط القيمة ومستمع حدث الإدخال:

```vue
<!-- هذا -->
<input v-model="name" />

<!-- يتحول إلى هذا -->
<input :value="name" @input="name = $event.target.value" />
```

<PlaygroundLink code="<input v-model=&quot;name&quot; />
&#10;<input :value=&quot;name&quot; @input=&quot;name = $event.target.value&quot; />" />

هذا بالضبط ما يفعله نمط الإدخال المتحكم به في React يدويًا. Vue فقط يولد كلا الجانبين من توجيه واحد.

## على المكونات المخصصة

لمطوري React، هنا يصبح الأمر مثيرًا للاهتمام. في React، تمرر `value` و `onChange` كخصائص:

```jsx
// React مدخل مخصص
function CustomInput({ value, onChange }) {
  return <input value={value} onChange={onChange} />
}

;<CustomInput value={name} onChange={(e) => setName(e.target.value)} />
```

في Vue 3، `v-model` على المكون يستخدم `modelValue` كخاصية و `update:modelValue` كحدث:

```vue
<!-- المكون الأب -->
<CustomInput v-model="name" />

<!-- وهو مكافئ لـ -->
<CustomInput :modelValue="name" @update:modelValue="name = $event" />
```

<PlaygroundLink code="<CustomInput v-model=&quot;name&quot; />
&#10;<CustomInput :modelValue=&quot;name&quot; @update:modelValue=&quot;name = $event&quot; />" />

```vue
<!-- CustomInput.vue -->
<script setup>
defineProps<{ modelValue: string }>()
const emit = defineEmits<{ 'update:modelValue': [value: string] }>()
</script>

<template>
  <input
    :value="modelValue"
    @input="emit('update:modelValue', $event.target.value)"
  />
</template>
```

<PlaygroundLink code="<script setup>
defineProps<{ modelValue: string }>()
const emit = defineEmits<{ 'update:modelValue': [value: string] }>()
</script>
&#10;<template>
  <input
    :value=&quot;modelValue&quot;
    @input=&quot;emit('update:modelValue', $event.target.value)&quot;
  />
</template>" />

أو مع ماكرو `defineModel` في Vue 3.4+، الذي يزيل الكود الزائد:

```vue
<!-- CustomInput.vue -->
<script setup>
const model = defineModel<string>()
</script>

<template>
  <input v-model="model" />
</template>
```

<PlaygroundLink code="<script setup>
const model = defineModel<string>()
</script>
&#10;<template>
  <input v-model=&quot;model&quot; />
</template>" />

## ارتباطات v-model المتعددة

React ليس لديها مكافئ مدمج لهذا. ستمرر أزواج value/onChange متعددة:

```jsx
// React: قيم متحكم بها متعددة
<UserForm
  name={name}
  onNameChange={setName}
  email={email}
  onEmailChange={setEmail}
/>
```

Vue 3 يدعم ارتباطات v-model المُسماة:

```vue
<!-- المكون الأب -->
<UserForm v-model:name="userName" v-model:email="userEmail" />
```

<PlaygroundLink code="<UserForm v-model:name=&quot;userName&quot; v-model:email=&quot;userEmail&quot; />" />

```vue
<!-- UserForm.vue -->
<script setup>
const name = defineModel < string > 'name'
const email = defineModel < string > 'email'
</script>

<template>
  <input v-model="name" placeholder="الاسم" />
  <input v-model="email" placeholder="البريد الإلكتروني" />
</template>
```

<PlaygroundLink code="<script setup>
const name = defineModel < string > 'name'
const email = defineModel < string > 'email'
</script>
&#10;<template>
  <input v-model=&quot;name&quot; placeholder=&quot;Name&quot; />
  <input v-model=&quot;email&quot; placeholder=&quot;Email&quot; />
</template>" />

كل `v-model` مُسمى يُرسم إلى زوج خاصية/حدث خاص به: `:name` + `@update:name`، `:email` + `@update:email`.

## المعدّلات

معدّلات `v-model` في Vue تدعم تحويل القيمة تلقائيًا:

```vue
<!-- .trim يزيل المسافات البيضاء -->
<input v-model.trim="name" />

<!-- .number يحول إلى رقم -->
<input v-model.number="age" type="number" />

<!-- .lazy يزامن على حدث change بدلاً من input — يتم التحديث عندما يغادر المستخدم الحقل، وليس عند كل ضغطة مفتاح -->
<input v-model.lazy="query" />
```

<PlaygroundLink code="<input v-model.trim=&quot;name&quot; />
&#10;<input v-model.number=&quot;age&quot; type=&quot;number&quot; />
&#10;<input v-model.lazy=&quot;query&quot; />" />

في React، ستتعامل مع هذه التحويلات يدويًا داخل معالج `onChange`.

## الفرق الفلسفي

|                   | Vue (v-model)                        | React (مدخلات متحكم بها)          |
| ----------------- | ------------------------------------ | ---------------------------------- |
| تدفق البيانات     | ثنائي الاتجاه (حسب الاتفاقية)        | أحادي الاتجاه (دائمًا)            |
| حجم الكود         | سطر واحد لكل ارتباط                  | خاصيتان لكل ارتباط                |
| التحكم            | ربط ضمني                            | ربط صريح                          |
| التصحيح           | أقل وضوحًا من أين تأتي التغييرات    | واضح دائمًا من يغير الحالة        |
| التحويلات المخصصة | معدّلات (`.trim`, `.number`)        | يدوي في onChange                   |
| الارتباطات المتعددة | `v-model:name`, `v-model:email`  | أزواج value/onChange متعددة |

نهج Vue أكثر إيجازًا. نهج React أكثر قابلية للتتبع. تحت الغطاء، كلاهما يفعل نفس الشيء: ربط قيمة والاستماع للتغييرات. Vue يولد الأسلاك في وقت الترجمة؛ React يطلب منك كتابتها بنفسك.

## ماذا تخبر مطور React

`v-model` ليس ربطًا ثنائي الاتجاه سحريًا. إنه اختصار في وقت الترجمة يولد نفس نمط `value` + `onChange` الذي تكتبه بالفعل في React. الفرق هو أن مترجم Vue يكتب الكود الزائد نيابة عنك. إذا كنت بحاجة لرؤية ما يحدث، وسّع السكر: `:modelValue` + `@update:modelValue` هو نفس نمط `value` + `onChange`.

انظر أيضًا: [كيف يعمل v-model على المكونات المخصصة؟](/ar/q/v-model-custom-components) · [ما الفرق بين Composition API و React Hooks؟](/ar/q/composition-api-vs-react-hooks)

## المراجع

- [مكون v-model](https://vuejs.org/guide/components/v-model.html) - وثائق Vue.js
- [ارتباطات إدخال النموذج](https://vuejs.org/guide/essentials/forms.html) - وثائق Vue.js
