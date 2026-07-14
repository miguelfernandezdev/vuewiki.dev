---
order: 98
title: 'كيف يعمل Pinia داخليًا؟ (stores, state, getters, actions)'
difficulty: 'intermediate'
tags: ['state-management', 'pinia', 'vuex']
summary: 'كل store في Pinia هو كائن تفاعلي مع حالة (refs)، ومستخلصات (computed)، وإجراءات (functions). الـ stores معزولة، وآمنة من حيث الأنواع، وتدعم أدوات المطورين.'
---

Pinia هي مكتبة إدارة الحالة الرسمية لـ Vue. كل store هو وحدة تفاعلية معزولة تحتوي على حالة (state)، ومستخلصات (getters - قيم محسوبة)، وإجراءات (actions - دوال). في العمق، الـ store هو كائن `reactive` مُحسّن بتكامل مع أدوات المطورين، ودعم للإضافات، وأمان SSR.

<img src="/diagrams/en/how-pinia-works.svg" alt="مخطط معماري يوضح هيكل Pinia store: defineStore ينشئ state و getters و actions التي تصل إليها المكونات مباشرة" style="max-width: 100%;" />

## تعريف store

يوجد تركيبان نحويان. كلاهما ينتج نفس النتيجة.

### تركيب Options

```ts
// stores/counter.ts
import { defineStore } from 'pinia'

export const useCounterStore = defineStore('counter', {
  state: () => ({
    count: 0,
    lastChanged: null as Date | null
  }),
  getters: {
    doubled: (state) => state.count * 2,
    isPositive(): boolean {
      return this.count > 0 // 'this' هو نسخة الـ store
    }
  },
  actions: {
    increment() {
      this.count++
      this.lastChanged = new Date()
    },
    async fetchCount() {
      const { count } = await fetch('/api/count').then((r) => r.json())
      this.count = count
    }
  }
})
```

### تركيب Setup (بأسلوب Composition API)

```ts
// stores/counter.ts
import { defineStore } from 'pinia'

export const useCounterStore = defineStore('counter', () => {
  const count = ref(0)
  const lastChanged = ref<Date | null>(null)

  const doubled = computed(() => count.value * 2)
  const isPositive = computed(() => count.value > 0)

  function increment() {
    count.value++
    lastChanged.value = new Date()
  }

  async function fetchCount() {
    const { count: c } = await fetch('/api/count').then((r) => r.json())
    count.value = c
  }

  return { count, lastChanged, doubled, isPositive, increment, fetchCount }
})
```

`ref` يصبح حالة، `computed` يصبح getters، والدوال العادية تصبح actions.

## استخدام store

```vue
<script setup>
const counter = useCounterStore()
</script>

<template>
  <p>{{ counter.count }} (مضاعف: {{ counter.doubled }})</p>
  <button @click="counter.increment()">+1</button>
</template>
```

<PlaygroundLink code="<script setup>
const counter = useCounterStore()
</script>
&#10;<template>
  <p>{{ counter.count }} (doubled: {{ counter.doubled }})</p>
  <button @click=&quot;counter.increment()&quot;>+1</button>
</template>" />

نسخة الـ store تفاعلية. الوصول إلى الخصائص مباشرة، لا حاجة لـ `.value` في القالب.

## التفكيك مع storeToRefs

تفكيك store يكسر التفاعلية. استخدم `storeToRefs` للحفاظ على اتصال refs:

```vue
<script setup>
import { storeToRefs } from 'pinia'

const counter = useCounterStore()
const { count, doubled } = storeToRefs(counter) // refs تفاعلية
const { increment } = counter // actions لا تحتاج storeToRefs
</script>
```

<PlaygroundLink code="<script setup>
import { storeToRefs } from 'pinia'
&#10;const counter = useCounterStore()
const { count, doubled } = storeToRefs(counter) // reactive refs
const { increment } = counter // actions don't need storeToRefs
</script>" />

## تعديل الحالة

```ts
const store = useCounterStore()

// تعديل مباشر
store.count++

// تعديل خصائص متعددة مرة واحدة
store.$patch({
  count: 10,
  lastChanged: new Date()
})

// تعديل باستخدام دالة (أفضل للمصفوفات)
store.$patch((state) => {
  state.count += 5
  state.lastChanged = new Date()
})

// إعادة تعيين الحالة بالكامل (فقط في Option stores — Setup stores تحتاج تنفيذ مخصص)
store.$reset()
```

## الاشتراك في التغييرات

```ts
const store = useCounterStore()

store.$subscribe((mutation, state) => {
  console.log(mutation.type) // 'direct' | 'patch object' | 'patch function'
  console.log(mutation.storeId) // 'counter'
  localStorage.setItem('counter', JSON.stringify(state))
})

store.$onAction(({ name, args, after, onError }) => {
  console.log(`الإجراء ${name} استُدعي مع`, args)

  after((result) => {
    console.log(`الإجراء ${name} انتهى بـ`, result)
  })

  onError((error) => {
    console.error(`الإجراء ${name} فشل`, error)
  })
})
```

## Stores تستخدم stores أخرى

يمكن للـ stores استدعاء بعضها البعض داخل getters أو actions:

```ts
export const useCartStore = defineStore('cart', () => {
  const items = ref<CartItem[]>([])
  const authStore = useAuthStore()

  const total = computed(() =>
    items.value.reduce((sum, i) => sum + i.price * i.qty, 0)
  )

  async function checkout() {
    if (!authStore.isLoggedIn) throw new Error('غير مسجل الدخول')
    await fetch('/api/checkout', {
      method: 'POST',
      body: JSON.stringify({ items: items.value })
    })
    items.value = []
  }

  return { items, total, checkout }
})
```

## ما يفعله Pinia تحت الغطاء

1. `defineStore` يسجل مصنع store بمفتاح ID (`'counter'`)
2. في المرة الأولى التي تستدعي فيها `useCounterStore()`، ينشئ Pinia كائن `reactive` بحالتك، ويغلف getters كـ `computed`، ويربط actions بنسخة الـ store
3. الاستدعاءات اللاحقة تعيد نفس النسخة (لكل جذر Pinia، مما يعني لكل طلب في SSR)
4. `$patch`، `$subscribe`، و `$onAction` تُضاف تلقائيًا لكل نسخة store
5. إضافة Vue Devtools تتصل بهذه لعرض تغييرات الحالة، الخط الزمني للإجراءات، وتصحيح السفر عبر الزمن

انظر أيضًا: [ما هو Pinia وكيف يختلف عن Vuex؟](/ar/q/pinia-vs-vuex) · [ما هي إضافات Pinia؟](/ar/q/pinia-plugins) · [كيف تختبر Pinia store؟](/ar/q/test-pinia-store)

## المراجع

- [Defining a Store](https://pinia.vuejs.org/core-concepts/) - توثيق Pinia
- [Getters](https://pinia.vuejs.org/core-concepts/getters.html) - توثيق Pinia
- [Actions](https://pinia.vuejs.org/core-concepts/actions.html) - توثيق Pinia
