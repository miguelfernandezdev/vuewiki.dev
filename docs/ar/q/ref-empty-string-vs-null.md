---
order: 67
title: 'لماذا يجب تهيئة ref البحث كـ "" بدلاً من null؟'
difficulty: 'beginner'
tags: ['reactivity', 'errors', 'vueuse', 'v-model']
summary: "v-model على المدخلات ينتج دائمًا سلسلة نصية. ابدأ بـ '' بدلاً من null لتجنب Ref<string | null> وفحوصات null غير الضرورية في كل مكان."
---

عند ربط [ref](https://vuejs.org/api/reactivity-core.html#ref) بمدخل باستخدام [v-model](https://vuejs.org/guide/components/v-model.html)، ينتج المدخل دائمًا سلسلة نصية. إذا قمت بتهيئة ref كـ `null`، فالنوع سيكون `Ref<string | null>`، وكل مستهلك يحتاج فحص null. إذا قمت بالتهيئة كـ `''` (سلسلة نصية فارغة)، فالنوع سيكون `Ref<string>`، والذي يطابق ما ينتجه المدخل. لا فحوصات null، لا تضييق نوع، لا حالات حافة.

## المشكلة مع null

```vue
<script setup>
const search = (ref < string) | (null > null)
</script>

<template>
  <input v-model="search" placeholder="Search..." />
</template>
```

<PlaygroundLink code="<script setup>
const search = (ref < string) | (null > null)
</script>
&#10;<template>
  <input v-model=&quot;search&quot; placeholder=&quot;Search...&quot; />
</template>" />

بمجرد أن يكتب المستخدم أي شيء، يصبح `search` سلسلة نصية. لكن قبل أن يتفاعل المستخدم، إنه `null`. كل computed أو مراقب يستخدمه يحتاج للتعامل مع كليهما:

```ts
// يجب التعامل مع null في كل مكان
const filtered = computed(() => {
  if (search.value === null) return items.value
  return items.value.filter((i) => i.name.includes(search.value!))
  //                                                        ^ تأكيد عدم null مطلوب
})

// أو مع الربط الاختياري
const hasQuery = computed(() => (search.value?.length ?? 0) > 0)
```

## الإصلاح: ابدأ بسلسلة فارغة

```vue
<script setup>
const search = ref('')
</script>

<template>
  <input v-model="search" placeholder="Search..." />
</template>
```

<PlaygroundLink code="<script setup>
const search = ref('')
</script>
&#10;<template>
  <input v-model=&quot;search&quot; placeholder=&quot;Search...&quot; />
</template>" />

```ts
// نظيف — لا فحوصات null
const filtered = computed(() => {
  if (!search.value) return items.value
  return items.value.filter((i) => i.name.includes(search.value))
})

const hasQuery = computed(() => search.value.length > 0)
```

السلسلة الفارغة هي falsy، لذا `if (!search.value)` يمسك كلاً من "فارغ" و"بدون إدخال" دون الحاجة لـ `=== null`.

## TypeScript يصبح أنظف

```ts
// مع null: النوع هو string | null
const search = ref<string | null>(null)
search.value.toLowerCase() // خطأ TS: قد يكون null
search.value!.toLowerCase() // يعمل لكنه غير آمن

// مع سلسلة فارغة: النوع هو string
const search = ref('')
search.value.toLowerCase() // يعمل، لا تأكيد مطلوب
```

كل استدعاء `.length` و `.includes()` و `.toLowerCase()` و `.trim()` و `.startsWith()` يعمل بدون حراس null.

## نفس الشيء ينطبق على مدخلات النموذج الأخرى

```ts
// فضل القيم الافتراضية الفارغة التي تطابق نوع إخراج المدخل
const name = ref('') // إدخال نص → سلسلة نصية
const bio = ref('') // textarea → سلسلة نصية
const quantity = ref(0) // إدخال رقم → رقم
const isActive = ref(false) // checkbox → قيمة منطقية
const selected = ref('') // select → سلسلة نصية
const tags = ref<string[]>([]) // اختيار متعدد → مصفوفة
```

كل قيمة افتراضية تطابق النوع الذي ينتجه عنصر التحكم في النموذج. لا حاجة لـ `null`.

## متى يكون null مناسبًا

استخدم `null` عندما تكون "لا قيمة" مختلفة دلاليًا عن "فارغ":

```ts
// المستخدم لم يتم تحميله بعد (null) مقابل المستخدم غير موجود (undefined)
const user = ref<User | null>(null)

// منتقي التاريخ: لم يتم تحديد تاريخ بعد
const selectedDate = ref<Date | null>(null)

// استجابة API لم تصل بعد
const { data } = useFetch<Product[]>('/api/products')
// data هو Ref<Product[] | null> — null يعني "لم يتم التحميل بعد"
```

لهذه الحالات، `null` يخبر "لا نملك هذه البيانات بعد"، وهو مختلف عن القيمة الافتراضية الفارغة. لكن لمدخلات النموذج التي تنتج دائمًا قيمة، ابدأ بالنسخة الفارغة من ذلك النوع.

انظر أيضًا: [لماذا نسيان .value مع ref يسبب أخطاء؟](/ar/q/ref-value-gotcha) · [ما الفرق بين ref و reactive؟](/ar/q/ref-vs-reactive)

## المراجع

- [ref() - وثائق Vue](https://vuejs.org/api/reactivity-core.html#ref)
- [v-model - دليل Vue](https://vuejs.org/guide/components/v-model.html)
- [ربط مدخلات النموذج - دليل Vue](https://vuejs.org/guide/essentials/forms.html)
