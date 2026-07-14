---
order: 128
title: 'متى يجب استخدام خطاف updated وما آثاره على الأداء؟'
difficulty: 'advanced'
tags: ['performance', 'reactivity', 'watchers']
summary: 'onUpdated يُطلق بعد أي تغيير في الحالة، وليس فقط التغيير الذي يهمك. فضّل watch أو computed للتفاعلات المستهدفة.'
---

خطاف `updated` (`onUpdated` في Composition API) يعمل بعد كل تغيير في الحالة التفاعلية يسبب إعادة تقديم. يُطلق لأي تغيير في الحالة في المكون، وليس فقط التغيير الذي يهمك. هذا يجعله مكانًا خطيرًا للعمليات المكلفة أو استدعاءات API أو طفرات الحالة. لمعظم حالات الاستخدام، [watch](https://vuejs.org/api/reactivity-core.html#watch) أو [computed](https://vuejs.org/api/reactivity-core.html#computed) هو اختيار أفضل.

## كيف يعمل updated

```vue
<script setup>
import { ref, onUpdated } from 'vue'

const name = ref('أليس')
const count = ref(0)

onUpdated(() => {
  console.log('تم إعادة تقديم المكون')
  // يُطلق عندما يتغير name OR count
  // لا تعرف أيهما سبب التغيير
})
</script>
```

<PlaygroundLink code="<script setup>
import { ref, onUpdated } from 'vue'
&#10;const name = ref('Alice')
const count = ref(0)
&#10;onUpdated(() => {
  console.log('Component re-rendered')
  // Fires when name OR count changes
  // You don't know which one triggered it
})
</script>" />

الخطاف ليس لديه معلومات عن ما تغير. يخبرك فقط أن DOM تم تصحيحه. إذا كان للمكون 10 خصائص تفاعلية، يُطلق الخطاف عندما يتغير أي منها.

## المخاطر

### حلقات لا نهائية من طفرة الحالة

```js
// سيئ: تغيير الحالة داخل updated يُطلق تحديثًا آخر
export default {
  data() {
    return { renderCount: 0 }
  },
  updated() {
    this.renderCount++ // يُ trigger إعادة تقديم → updated → renderCount++ → ...
  }
}
```

تغييرات الحالة داخل `updated` تسبب تقديمًا آخر، الذي يستدعي `updated` مرة أخرى. المتصفح يتجمد.

### استدعاءات API في كل تقديم

```js
// سيئ: يُطلق في كل إعادة تقديم، وليس فقط عندما تتغير العناصر
export default {
  data() {
    return { items: [], searchQuery: '' }
  },
  updated() {
    fetch('/api/sync', {
      method: 'POST',
      body: JSON.stringify(this.items)
    })
  }
}
```

الكتابة في حقل البحث تُ trigger إعادة تقديم، التي تُطلق `updated`، التي ترسل استدعاء API. كل ضغطة مفتاح تضرب الخادم، على الرغم من أن `items` لم تتغير.

### البيانات المشتقة في updated

```js
// سيئ: يسبب دورة تحديث أخرى
export default {
  data() {
    return { numbers: [1, 2, 3, 4, 5] }
  },
  updated() {
    this.sum = this.numbers.reduce((a, b) => a + b, 0)
  }
}
```

تعيين `this.sum` يُ trigger إعادة تقديم، التي تُ trigger `updated` مرة أخرى. حتى لو لم تسبب حلقة لا نهائية (لأن القيمة تستقر)، تحصل على دورة تقديم إضافية غير ضرورية.

## استخدم watch بدلاً من ذلك

المراقبون مستهدفون. يُطلقون فقط عندما تتغير البيانات المحددة التي تراقبها:

```vue
<script setup>
import { ref, watch } from 'vue'
import { useDebounceFn } from '@vueuse/core'

const items = ref([])

const syncToServer = useDebounceFn((newItems) => {
  fetch('/api/sync', { method: 'POST', body: JSON.stringify(newItems) })
}, 500)

watch(
  items,
  (newItems) => {
    syncToServer(newItems)
  },
  { deep: true }
)
</script>
```

<PlaygroundLink code="<script setup>
import { ref, watch } from 'vue'
import { useDebounceFn } from '@vueuse/core'
&#10;const items = ref([])
&#10;const syncToServer = useDebounceFn((newItems) => {
  fetch('/api/sync', { method: 'POST', body: JSON.stringify(newItems) })
}, 500)
&#10;watch(
  items,
  (newItems) => {
    syncToServer(newItems)
  },
  { deep: true }
)
</script>" />

هذا يُطلق فقط عندما تتغير `items`، وليس عندما تتغير أي حالة أخرى في المكون. التحديد المسبق يمنع الضغط على الخادم.

## استخدم computed للبيانات المشتقة

```js
// جيد: computed يخزن ويتتبع تلقائيًا
export default {
  data() {
    return { numbers: [1, 2, 3, 4, 5] }
  },
  computed: {
    sum() {
      return this.numbers.reduce((a, b) => a + b, 0)
    }
  }
}
```

لا دورة تقديم إضافية. القيمة تتحدّث في نفس تمريرة التقديم.

## حالات الاستخدام الصالحة لـ updated

الخطاف مناسب لمزامنة DOM منخفضة المستوى تعتمد على المخرج المعروض، وليس على بيانات محددة:

### مزامنة مكتبة طرف ثالث مع DOM

```vue
<script setup>
import { onUpdated } from 'vue'

onUpdated(() => {
  thirdPartyWidget.refresh()
})
</script>
```

<PlaygroundLink code="<script setup>
import { onUpdated } from 'vue'
&#10;onUpdated(() => {
  thirdPartyWidget.refresh()
})
</script>" />

بعض المكتبات (عارضات الرسوم البيانية، مُبرزات بناء الجملة) تحتاج إلى معرفة متى تغير DOM حتى تتمكن من إعادة القياس أو إعادة الطلاء.

### التمرير التلقائي بعد تغييرات المحتوى

```vue
<script setup>
import { ref, onUpdated } from 'vue'

const chatContainer = (ref < HTMLElement) | (null > null)

onUpdated(() => {
  if (chatContainer.value) {
    chatContainer.value.scrollTop = chatContainer.value.scrollHeight
  }
})
</script>

<template>
  <div ref="chatContainer" class="chat">
    <div v-for="msg in messages" :key="msg.id">{{ msg.text }}</div>
  </div>
</template>
```

<PlaygroundLink code="<script setup>
import { ref, onUpdated } from 'vue'
&#10;const chatContainer = (ref < HTMLElement) | (null > null)
&#10;onUpdated(() => {
  if (chatContainer.value) {
    chatContainer.value.scrollTop = chatContainer.value.scrollHeight
  }
})
</script>
&#10;<template>
  <div ref=&quot;chatContainer&quot; class=&quot;chat&quot;>
    <div v-for=&quot;msg in messages&quot; :key=&quot;msg.id&quot;>{{ msg.text }}</div>
  </div>
</template>" />

موضع التمرير يعتمد على ارتفاع DOM المعروض، وليس على البيانات مباشرة. هذه واحدة من الحالات القليلة التي يكون فيها `updated` منطقيًا.

### مع شرط الحماية

إذا كان يجب عليك استخدام `updated`، أضف شرطًا لتجنب العمل غير الضروري:

```js
export default {
  data() {
    return { content: '', lastSynced: '' }
  },
  updated() {
    if (this.content !== this.lastSynced) {
      this.syncContent()
      this.lastSynced = this.content
    }
  }
}
```

الحماية تمنع تشغيل العملية عندما تسبب تغييرات حالة غير مرتبطة إعادة التقديم.

## متى تستخدم ماذا

| الحاجة                                      | استخدم                          |
| ----------------------------------------- | ---------------------------- |
| التفاعل مع تغيير بيانات محدد           | `watch` / `watchEffect`      |
| اشتقاق قيمة من حالة تفاعلية        | `computed`                   |
| مزامنة مكتبة طرف ثالث بعد تحديث DOM | `onUpdated`                  |
| تمرير أو قياس DOM بعد التقديم        | `onUpdated`                  |
| استدعاءات API عندما تتغير البيانات               | `watch` مع تحديد مسبق        |
| تحديث حالة مشتقة                      | `computed` (أبدًا `updated`) |

انظر أيضًا: [كيف تجمع Vue تحديثات DOM؟](/ar/q/dom-update-batching) · [ما هو nextTick ومتى تحتاجه؟](/ar/q/nexttick)

## المراجع

- [watch() - وثائق Vue](https://vuejs.org/api/reactivity-core.html#watch)
- [computed() - وثائق Vue](https://vuejs.org/api/reactivity-core.html#computed)
- [خطافات دورة الحياة - دليل Vue](https://vuejs.org/guide/essentials/lifecycle.html)
