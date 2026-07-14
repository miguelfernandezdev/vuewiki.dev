---
order: 44
title: 'لماذا قد يكون نشر جميع props إلى مكون ابن فكرة سيئة؟'
difficulty: 'intermediate'
tags: ['components']
summary: "نشر جميع props يخفي API المكون، ويسبب إعادة تصيير غير ضرورية، ويمكن أن يسرب بيانات حساسة. مرر فقط ما يحتاجه الابن صراحة."
---

نشر جميع props باستخدام `v-bind="$attrs"` أو تمرير كائن كامل كـ props يرسل كل ما لديه الأب إلى الابن، بما في ذلك السمات التي لا يحتاجها الابن. هذا يسبب إعادة تصيير غير ضرورية، ويخفي API المكون الفعلي، ويمكن أن يسرب بيانات حساسة أو يخلق تصادمات في التسمية. مرر فقط ما يحتاجه الابن صراحة.

## المشكلة

```vue
<!-- Parent -->
<script setup>
const user = ref({
  id: 1,
  name: 'Alice',
  email: 'alice@example.com',
  role: 'admin',
  internalNotes: 'High priority account',
  passwordHash: '...'
})
</script>

<template>
  <!-- سيء: يمرر كل شيء، بما في ذلك بيانات لا يجب أن يراها الابن -->
  <UserCard v-bind="user" />
</template>
```

<PlaygroundLink code="<script setup>
const user = ref({
  id: 1,
  name: 'Alice',
  email: 'alice@example.com',
  role: 'admin',
  internalNotes: 'High priority account',
  passwordHash: '...'
})
</script>
&#10;<template>
&#10;  <UserCard v-bind=&quot;user&quot; />
</template>" />

```vue
<!-- UserCard.vue -->
<script setup>
defineProps<{ name: string; email: string }>()
// يستخدم name و email فقط، لكنه يستقبل id, role, internalNotes, passwordHash أيضًا
</script>
```

<PlaygroundLink code="<script setup>
defineProps<{ name: string; email: string }>()
// Only uses name and email, but receives id, role, internalNotes, passwordHash too
</script>" />

الابن يعلن `name` و `email` كـ props. الباقي (`id` و `role` و `internalNotes` و `passwordHash`) يتساقط كسمات HTML على العنصر الجذر. افتح DevTools وسترى `<div passwordhash="..." internalnotes="...">` في DOM.

## خمسة أسباب لتجنب ذلك

### 1. تسريب البيانات إلى DOM

الـ props غير المعلنة تصبح سمات متساقطة. تنتهي كسمات HTML على العنصر الجذر للابن، مرئية لأي شخص يفحص الصفحة:

```html
<!-- DOM المُصيَّر -->
<div
  class="user-card"
  id="1"
  role="admin"
  internalnotes="High priority account"
  passwordhash="..."
>
  Alice
</div>
```

`role` خطير بشكل خاص لأنها سمة HTML صالحة (دور ARIA)، لذا ستكتب بصمت فوق دلالات إمكانية الوصول.

### 2. إعادة تصيير غير ضرورية

كل خاصية في النشر هي prop. عندما تتغير أي خاصية، Vue يعيد تصيير الابن، حتى لو كان الابن لا يستخدم تلك الخاصية:

```vue
<template>
  <!-- كلما تغير user.lastLoginAt، UserCard يعيد التصيير -->
  <UserCard v-bind="user" />

  <!-- يعيد التصيير فقط عندما يتغير name أو email -->
  <UserCard :name="user.name" :email="user.email" />
</template>
```

<PlaygroundLink code="<template>
&#10;  <UserCard v-bind=&quot;user&quot; />
&#10;  <UserCard :name=&quot;user.name&quot; :email=&quot;user.email&quot; />
</template>" />

### 3. API المكون المخفي

الـ props الصريحة توثق واجهة المكون. مع النشر، لا يمكنك معرفة من القالب ما البيانات التي يحتاجها الابن:

```vue
<!-- ما الذي يحتاجه ProfileHeader فعليًا؟ لا فكرة. -->
<ProfileHeader v-bind="user" />

<!-- واضح: يحتاج name و avatar و role -->
<ProfileHeader :name="user.name" :avatar="user.avatar" :role="user.role" />
```

<PlaygroundLink code="<ProfileHeader v-bind=&quot;user&quot; />
&#10;<ProfileHeader :name=&quot;user.name&quot; :avatar=&quot;user.avatar&quot; :role=&quot;user.role&quot; />" />

### 4. تصادمات التسمية

النشر قد يتضمن خصائص تتعارض مع سمات الابن الخاصة:

```vue
<script setup>
defineProps<{ class: string; style: string }>()
// إذا نشر الأب كائنًا به class أو style، يندمجان/يتجاوزان
</script>
```

<PlaygroundLink code="<script setup>
defineProps<{ class: string; style: string }>()
// If the parent spreads an object with class or style, they merge/override
</script>" />

وبشكل أكثر دقة، إذا كان كائن الأب يحتوي على خاصية `key`، فإنها تتداخل مع مصالحة `v-for` في Vue.

### 5. TypeScript يفقد التتبع

عندما تنشر كائنًا عامًا، لا يمكن لـ TypeScript التحقق من أن الابن يستقبل الأنواع الصحيحة:

```vue
<!-- لا يمكن لـ TypeScript التحقق من هذا -->
<UserCard v-bind="someObject" />

<!-- TypeScript يتحقق من كل prop -->
<UserCard :name="someObject.name" :email="someObject.email" />
```

<PlaygroundLink code="<UserCard v-bind=&quot;someObject&quot; />
&#10;<UserCard :name=&quot;someObject.name&quot; :email=&quot;someObject.email&quot; />" />

## متى يكون v-bind="$attrs" مناسبًا

تمرير السمات بشكل متعمد في مكونات الغلاف هو حالة الاستخدام الصالحة:

```vue
<!-- BaseInput.vue: غلاف رقيق يمرر جميع السمات إلى الإدخال الحقيقي -->
<script setup>
defineOptions({ inheritAttrs: false })
defineProps<{ label: string }>()
</script>

<template>
  <label>
    {{ label }}
    <input v-bind="$attrs" />
  </label>
</template>
```

<PlaygroundLink code="<script setup>
defineOptions({ inheritAttrs: false })
defineProps<{ label: string }>()
</script>
&#10;<template>
  <label>
    {{ label }}
    <input v-bind=&quot;$attrs&quot; />
  </label>
</template>" />

```vue
<!-- Parent -->
<BaseInput label="Email" type="email" placeholder="you@example.com" required />
```

<PlaygroundLink code="<BaseInput label=&quot;Email&quot; type=&quot;email&quot; placeholder=&quot;you@example.com&quot; required />" />

هنا الغلاف موجود تحديدًا لتمرير السمات. `type` و `placeholder` و `required` من الأب تصل إلى `<input>` كما هو مقصود. هذا مختلف عن نشر كائن بيانات بشكل أعمى.

## الإصلاح: مرر فقط ما هو مطلوب

```vue
<!-- سيء -->
<UserCard v-bind="user" />

<!-- جيد -->
<UserCard :name="user.name" :email="user.email" />
```

<PlaygroundLink code="<UserCard v-bind=&quot;user&quot; />
&#10;<UserCard :name=&quot;user.name&quot; :email=&quot;user.email&quot; />" />

إذا كانت العديد من المكونات تحتاج نفس المجموعة الفرعية من بيانات المستخدم، أنشئ computed أو نوعًا لها:

```vue
<script setup>
interface UserSummary {
  name: string
  email: string
}

const userSummary = computed<UserSummary>(() => ({
  name: user.value.name,
  email: user.value.email
}))
</script>

<template>
  <UserCard v-bind="userSummary" />
</template>
```

<PlaygroundLink code="<script setup>
interface UserSummary {
  name: string
  email: string
}
&#10;const userSummary = computed<UserSummary>(() => ({
  name: user.value.name,
  email: user.value.email
}))
</script>
&#10;<template>
  <UserCard v-bind=&quot;userSummary&quot; />
</template>" />

الآن النشر متعمد وله نوع. الكائن يحتوي بالضبط على ما يتوقعه `UserCard`، لا أكثر.

انظر أيضًا: [ما هي السمات المتساقطة؟](/ar/q/fallthrough-attrs) · [كيف تعلن عن props مع TypeScript؟](/ar/q/props-with-typescript)

## المراجع

- [السمات المتساقطة](https://vuejs.org/guide/components/attrs.html) - وثائق Vue.js
- [v-bind](https://vuejs.org/api/built-in-directives.html#v-bind) - وثائق Vue.js
