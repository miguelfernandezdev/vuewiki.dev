---
order: 79
title: 'ما الفرق بين computed و watch؟'
difficulty: 'advanced'
tags: ['reactivity', 'composition-api', 'watchers']
summary: 'computed يستنتج قيمة مخبأة من بيانات تفاعلية (نقية، بدون تأثيرات جانبية). watch يشغل تأثيرات جانبية عندما تتغير مصادر محددة (استدعاءات API، معالجة DOM).'
---

كلاهما يتفاعل مع التغييرات في البيانات التفاعلية، لكنهما يخدمان أغراضًا مختلفة جوهريًا. الخطأ في هذا يؤدي إما إلى حالة مكررة (استخدام `watch` حيث كان `computed` كافيًا) أو تأثيرات جانبية غير متوقعة (استخدام `computed` لأشياء لا ينبغي أن تكون نقية).

## computed: استنتاج القيم

[`computed`](https://vuejs.org/api/reactivity-core.html#computed) يحسب قيمة من بيانات تفاعلية أخرى. إنه مُخبأ، و Vue يعيد حسابه فقط عندما تتغير تبعياته فعليًا. تقرأه كمتغير، لا تستدعيه كدالة أبدًا.

```vue
<script setup lang="ts">
import { ref, computed } from 'vue'

const firstName = ref('Ana')
const lastName = ref('García')

const fullName = computed(() => `${firstName.value} ${lastName.value}`)
// fullName.value === 'Ana García'
// Recalculates only when firstName or lastName changes
</script>

<template>
  <p>{{ fullName }}</p>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
import { ref, computed } from 'vue'
&#10;const firstName = ref('Ana')
const lastName = ref('García')
&#10;const fullName = computed(() => `${firstName.value} ${lastName.value}`)
// fullName.value === 'Ana García'
// Recalculates only when firstName or lastName changes
</script>
&#10;<template>
  <p>{{ fullName }}</p>
</template>" />

فكر في `computed` كصيغة في خلية جدول بيانات. الخلية C1 = A1 + B1. أنت لا "تشغّلها". إنها دائمًا لديها الإجابة الصحيحة.

## watch: التفاعل مع التغييرات

[`watch`](https://vuejs.org/api/reactivity-core.html#watch) يشغل كودًا **استجابةً** لتغيير. لا يُعيد قيمة. يؤدي تأثيرات جانبية مثل استدعاءات API أو معالجة DOM أو الكتابة إلى localStorage أو أحداث التحليلات.

```ts
import { ref, watch } from 'vue'

const searchQuery = ref('')

watch(searchQuery, async (newQuery, oldQuery) => {
  if (newQuery.length < 3) return
  const results = await fetch(`/api/search?q=${newQuery}`)
  // Update results, log analytics, etc.
})
```

تحصل على كل من القيمة الجديدة والقديمة، ويمكنك القيام بعمل غير متزامن داخله. `computed` لا يمكنه فعل أي من هذين الأمرين.

## قاعدة القرار

اسأل نفسك: **"هل أحسب قيمة، أم أفعل شيئًا؟"**

| السؤال                                                  | الإجابة | استخدم        |
| --------------------------------------------------------- | ------ | ---------- |
| هل أحتاج قيمة مشتقة في القالب؟                | نعم    | `computed` |
| هل أحتاج جلب بيانات عندما يتغير شيء؟           | نعم    | `watch`    |
| هل أحتاج القيمة السابقة؟                             | نعم    | `watch`    |
| هل أحتاج الكتابة إلى localStorage/cookies؟               | نعم    | `watch`    |
| هل يمكن التعبير عن النتيجة كدالة نقية للمدخلات؟ | نعم    | `computed` |

## الخطأ الشائع

استخدام `watch` + `ref` لفعل ما يفعله `computed` مجانًا:

```ts
// ❌ Manual sync with watch — duplicated state, easy to desync
const items = ref<Item[]>([])
const activeCount = ref(0)

watch(
  items,
  (val) => {
    activeCount.value = val.filter((i) => i.active).length
  },
  { deep: true }
)

// ✅ Just use computed — always in sync, cached, no extra state
const activeCount = computed(() => items.value.filter((i) => i.active).length)
```

إذا وجدت نفسك تكتب `watch` يضبط `ref` على قيمة مشتقة، استبدله بـ `computed`.

انظر أيضًا: [ما الفرق بين watch و watchEffect؟](/ar/q/watch-vs-watcheffect) · [ما الفرق بين ref و reactive؟](/ar/q/ref-vs-reactive)

## المراجع

- [Computed Properties](https://vuejs.org/guide/essentials/computed.html) - Vue.js docs
- [Watchers](https://vuejs.org/guide/essentials/watchers.html) - Vue.js docs
- [computed()](https://vuejs.org/api/reactivity-core.html#computed) - Vue.js docs
- [watch()](https://vuejs.org/api/reactivity-core.html#watch) - Vue.js docs
