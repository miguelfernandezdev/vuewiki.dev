---
order: 74
title: 'ما هو nextTick ومتى تحتاجه؟'
difficulty: 'intermediate'
tags: ['reactivity', 'watchers']
summary: 'nextTick ينتظر حتى ينتهي Vue من تحديث DOM بعد تغيير الحالة. استخدمه عندما تحتاج لقراءة DOM فورًا بعد تغيير الحالة التفاعلية.'
---

[nextTick](https://vuejs.org/api/general.html#nexttick) أداة تتيح لك الانتظار حتى ينتهي Vue من تحديث DOM بعد تغيير الحالة. Vue يجمع تحديثات DOM بشكل غير متزامن لتحسين الأداء، لذلك إذا قرأت من DOM مباشرة بعد تغيير الحالة التفاعلية، سترى قيمًا قديمة.

## المشكلة

```ts
import { ref } from 'vue'

const message = ref('مرحبًا')
const messageEl = ref<HTMLElement | null>(null)

function update() {
  message.value = 'تم التحديث!'

  // DOM لا يزال يظهر "مرحبًا" هنا
  console.log(messageEl.value?.textContent) // "مرحبًا"
}
```

Vue غير `message` في الذاكرة، لكن DOM لم يُعد عرضه بعد. التحديث يحدث في الميكروتاسك التالي.

## الحل

```ts
import { ref, nextTick } from 'vue'

const message = ref('مرحبًا')
const messageEl = ref<HTMLElement | null>(null)

async function update() {
  message.value = 'تم التحديث!'

  await nextTick()

  // DOM الآن محدث
  console.log(messageEl.value?.textContent) // "تم التحديث!"
}
```

`nextTick` يقبل أيضًا دالة استدعاء:

```ts
function update() {
  message.value = 'تم التحديث!'

  nextTick(() => {
    console.log(messageEl.value?.textContent) // "تم التحديث!"
  })
}
```

## حالات الاستخدام الشائعة

**التمرير إلى محتوى جديد بعد إضافة عناصر:**

```ts
const items = ref<string[]>([])
const listEl = ref<HTMLElement | null>(null)

async function addItem(text: string) {
  items.value.push(text)

  await nextTick()
  listEl.value?.lastElementChild?.scrollIntoView({ behavior: 'smooth' })
}
```

**التركيز على حقل إدخال بعد ظهوره:**

```ts
const showInput = ref(false)
const inputEl = ref<HTMLInputElement | null>(null)

async function openSearch() {
  showInput.value = true

  await nextTick()
  inputEl.value?.focus()
}
```

**قياس أبعاد العنصر بعد تغيير المحتوى:**

```ts
const content = ref('')
const containerEl = ref<HTMLElement | null>(null)

async function loadContent(text: string) {
  content.value = text

  await nextTick()
  const height = containerEl.value?.offsetHeight
  console.log('الارتفاع الجديد:', height)
}
```

## متى لا تحتاج nextTick

إذا كان يمكنك حل المشكلة باستخدام البيانات التفاعلية بدلاً من قراءة DOM، لا تحتاج `nextTick`. الـ Watchers والخصائص المحسوبة تشتغل بعد تغييرات الحالة، لذا ترى دائمًا أحدث القيم.

```ts
// لا حاجة لـ nextTick: computed يتفاعل مع الحالة، وليس DOM
const isEmpty = computed(() => items.value.length === 0)

// لا حاجة لـ nextTick: watch يشتعل بعد استقرار الحالة
watch(items, (newItems) => {
  console.log('العناصر تغيرت:', newItems.length)
})
```

احتفظ بـ `nextTick` عندما تحتاج حقًا للتفاعل مع DOM (التمرير، التركيز، القياس).

انظر أيضًا: [كيف يجمع Vue تحديثات DOM؟](/ar/q/dom-update-batching) · [متى يجب استخدام خطاف updated؟](/ar/q/perf-updated-hook)

## المراجع

- [nextTick() - توثيق Vue](https://vuejs.org/api/general.html#nexttick)
- [watch() - توثيق Vue](https://vuejs.org/api/reactivity-core.html#watch)
- [التفاعل في العمق - دليل Vue](https://vuejs.org/guide/extras/reactivity-in-depth.html)
