---
order: 133
title: 'ما هو Flux/تدفق البيانات أحادي الاتجاه وكيف يطبقه Vue؟'
difficulty: 'intermediate'
tags:
  [
    'architecture',
    'state-management',
    'pinia',
    'vuex',
    'v-model',
    'provide-inject'
  ]
summary: 'تتدفق البيانات في اتجاه واحد: الإجراءات تغير الحالة، الحالة تحدث العرض، العروض ترسل الإجراءات. يطبق Vue هذا باستخدام props للأسفل/الأحداث للأعلى ومخازن Pinia.'
---

Flux هو نمط معماري حيث تتدفق البيانات في اتجاه واحد: الإجراءات تشغل تغييرات الحالة، تغييرات الحالة تشغل تحديثات العرض، والعروض ترسل إجراءات جديدة. لا يوجد ربط ثنائي الاتجاه بين العرض والمخزن. يطبق Vue هذا المبدأ على مستويين: داخل المكونات (props للأسفل، أحداث للأعلى) وعلى نطاق التطبيق (مخازن Pinia تتبع نفس دورة الإجراء-الحالة-العرض).

## دورة Flux

```
إجراء → مخزن (حالة) → عرض → إجراء → ...
```

1. شيء يحدث (مستخدم ينقر، API يستجيب)
2. يتم إرسال إجراء
3. المخزن يعالج الإجراء ويحدث الحالة
4. العرض يعيد التقديم بناء على الحالة الجديدة
5. العرض يمكنه إرسال إجراءات جديدة، معيدا تشغيل الدورة

القيد الرئيسي: العرض لا يعدل الحالة مباشرة أبدا. يمر دائما عبر إجراء.

<img src="/diagrams/en/flux.svg" alt="مخطط انسيابي يظهر دورة تدفق البيانات أحادي الاتجاه في Flux: إجراء → مخزن → عرض" style="max-width: 100%;" />

## لماذا الاتجاه الواحد مهم

في تدفق البيانات ثنائي الاتجاه، يمكن لأي مكون تغيير أي بيانات، وهذه التغييرات تنتشر في اتجاهات غير متوقعة. مع 5 مكونات تشارك الحالة، يمكن أن يأتي الخلل من أي منها. التنقيح يعني فحص كل مسار تغيير محتمل.

تدفق البيانات أحادي الاتجاه يعطيك مسارا واحدا للتتبع: تم إرسال الإجراء، تغيرت الحالة، تم تحديث العرض. إذا كانت الحالة خاطئة، تنظر إلى الإجراء الذي غيرها.

## تدفق البيانات على مستوى المكون في Vue

يفرض Vue تدفقا أحادي الاتجاه بين المكونات الأب والطفل من خلال التصميم:

```vue
<!-- المكون الأب: يملك الحالة، يمررها للأسفل -->
<script setup>
const count = ref(0)
function increment() {
  count.value++
}
</script>

<template>
  <!-- Props تذهب للأسفل -->
  <Counter :count="count" @increment="increment" />
</template>
```

<PlaygroundLink code="<script setup>
const count = ref(0)
function increment() {
  count.value++
}
</script>
&#10;<template>
&#10;  <Counter :count=&quot;count&quot; @increment=&quot;increment&quot; />
</template>" />

```vue
<!-- Counter.vue: يستقبل props، يصدر أحداثا للأعلى -->
<script setup>
defineProps<{ count: number }>()
const emit = defineEmits<{ increment: [] }>()
</script>

<template>
  <button @click="emit('increment')">{{ count }}</button>
</template>
```

<PlaygroundLink code="<script setup>
defineProps<{ count: number }>()
const emit = defineEmits<{ increment: [] }>()
</script>
&#10;<template>
  <button @click=&quot;emit('increment')&quot;>{{ count }}</button>
</template>" />

الطفل لا يمكنه تغيير `count` مباشرة. يصدر حدثا (إجراء)، المكون الأب يعالجه (يحدث الحالة)، والقيمة الجديدة تتدفق للأسفل كـ prop (تحديث العرض). هذا هو Flux على مستوى المكون.

## Pinia: Flux على نطاق التطبيق

تتبع Pinia نفس النمط مع المخازن:

```ts
// stores/counter.ts
export const useCounterStore = defineStore('counter', () => {
  // الحالة
  const count = ref(0)

  // الإجراءات (تغلف تغييرات الحالة)
  function increment() {
    count.value++
  }

  function reset() {
    count.value = 0
  }

  // Getters (حالة مشتقة)
  const doubled = computed(() => count.value * 2)

  return { count, doubled, increment, reset }
})
```

```vue
<!-- أي مكون -->
<script setup>
const counter = useCounterStore()
</script>

<template>
  <p>{{ counter.count }} (مضاعف: {{ counter.doubled }})</p>
  <button @click="counter.increment()">+1</button>
  <button @click="counter.reset()">إعادة تعيين</button>
</template>
```

<PlaygroundLink code="<script setup>
const counter = useCounterStore()
</script>
&#10;<template>
  <p>{{ counter.count }} (doubled: {{ counter.doubled }})</p>
  <button @click=&quot;counter.increment()&quot;>+1</button>
  <button @click=&quot;counter.reset()&quot;>Reset</button>
</template>" />

العرض يستدعي الإجراءات (`increment`, `reset`). الإجراءات تعدل الحالة (`count`). تغييرات الحالة تشغل تحديثات العرض. الدورة واضحة وقابلة للتتبع.

## Vuex جعل Flux صريحا

Vuex (مكتبة إدارة الحالة السابقة لـ Vue) اتبعت Flux بشكل أكثر صرامة مع مفاهيم منفصلة لكل خطوة:

```js
const store = createStore({
  state: { count: 0 },

  // Mutations: تغييرات حالة متزامنة (الطريقة الوحيدة لتغيير الحالة)
  mutations: {
    INCREMENT(state) {
      state.count++
    }
  },

  // Actions: يمكن أن تكون غير متزامنة، ترتكب mutations
  actions: {
    async incrementAsync({ commit }) {
      await delay(1000)
      commit('INCREMENT')
    }
  },

  getters: {
    doubled: (state) => state.count * 2
  }
})

// العرض يرسل action → action يرتكب mutation → الحالة تتحدّث → العرض يعيد التقديم
store.dispatch('incrementAsync')
```

الفصل بين mutation/action فرض مسار تدقيق صارم: كل تغيير حالة مر عبر mutation مسمى، مرئي في DevTools. تخلت Pinia عن mutations لأن الطبقة الإضافية لم تكن تستحق التكرار، لكن مبدأ الاتجاه الواحد بقي.

## كيف يتتبع Vue DevTools التدفق

تتكامل كل من Pinia و Vuex مع Vue DevTools لعرض دورة Flux:

1. **الخط الزمني**: كل إجراء يظهر كحدث بطابع زمني
2. **لقطة الحالة**: يمكنك فحص حالة المخزن قبل وبعد كل إجراء
3. **السفر عبر الزمن**: في Vuex، يمكنك العودة إلى أي لقطة حالة سابقة

قوة التنقيح هذه تعمل فقط لأن البيانات تتدفق في اتجاه واحد. إذا كانت المكونات يمكنها تغيير حالة المخزن من أي مكان، سيكون الخط الزمني بلا معنى.

## Flux مقابل الربط ثنائي الاتجاه

`v-model` في Vue يبدو كربط ثنائي الاتجاه، لكنه سكر لغوي فوق النمط أحادي الاتجاه:

```vue
<!-- هذا -->
<input v-model="name" />

<!-- يعادل هذا -->
<input :value="name" @input="name = $event.target.value" />
```

<PlaygroundLink code="<input v-model=&quot;name&quot; />
&#10;<input :value=&quot;name&quot; @input=&quot;name = $event.target.value&quot; />" />

البيانات لا تزال تتدفق في اتجاه واحد: الحالة إلى العرض (`:value`)، والأحداث تعود للأعلى (`@input`). توجيه `v-model` يكتب كلا الجانبين نيابة عنك.

## مقارنة

|                    | أحادي الاتجاه (Flux)          | ثنائي الاتجاه                       |
| ------------------ | ----------------------------- | ----------------------------------- |
| تدفق البيانات      | إجراء → حالة → عرض            | عرض ↔ حالة (كلا الاتجاهين)          |
| التنقيح            | تتبع سلسلة الإجراءات          | فحص كل مصدر تغيير محتمل             |
| قابلية التوقع      | عالية (مسار واحد للتتبع)      | منخفضة (التغييرات تأتي من أي مكان)  |
| التكرار            | أكثر (إجراءات، مخازن)         | أقل (تغيير مباشر)                   |
| تطبيق Vue          | Props/emit، Pinia، Vuex       | v-model (سكر فوق أحادي الاتجاه)    |
| الأنسب لـ          | حالة مشتركة، تطبيقات معقدة    | حالة نموذج محلية                    |

انظر أيضًا: [كيف يعمل Pinia؟](/ar/q/how-pinia-works) · [كيف يعمل Vuex؟](/ar/q/how-vuex-works) · [كيف يعمل provide/inject؟](/ar/q/provide-inject)

## المراجع

- [إدارة الحالة](https://vuejs.org/guide/scaling-up/state-management.html) - وثائق Vue.js
- [Pinia](https://pinia.vuejs.org/) - وثائق Pinia
