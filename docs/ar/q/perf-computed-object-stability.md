---
order: 127
title: 'كيف يؤثر استقرار الكائن المحسوب على إعادة التقديم؟'
difficulty: 'advanced'
tags: ['performance', 'reactivity', 'watchers']
summary: 'خاصية محسوبة تعيد كائنًا جديدًا في كل مرة تشغل جميع التابعين حتى لو كانت القيم متطابقة. قارن يدويًا أو أعد قيمًا أولية.'
---

خاصية [محسوبة](https://vuejs.org/api/reactivity-core.html#computed) تعيد كائنًا جديدًا في كل مرة تنشئ مرجعًا جديدًا عند كل تقييم. Vue يرى مرجعًا جديدًا ويشغل كل مراقب وتأثير ومكون فرعي يعتمد عليه، حتى لو كانت القيم الفعلية داخل الكائن متطابقة. للقيم الأولية، Vue 3.4+ يتعامل مع هذا تلقائيًا. للكائنات، تحتاج إلى المقارنة يدويًا.

## المشكلة

```vue
<script setup>
import { ref, computed, watchEffect } from 'vue'

const count = ref(0)

const stats = computed(() => {
  return {
    isEven: count.value % 2 === 0,
    doubled: count.value * 2
  }
})

watchEffect(() => {
  console.log('Stats changed:', stats.value)
})
</script>
```

<PlaygroundLink code="<script setup>
import { ref, computed, watchEffect } from 'vue'
&#10;const count = ref(0)
&#10;const stats = computed(() => {
  return {
    isEven: count.value % 2 === 0,
    doubled: count.value * 2
  }
})
&#10;watchEffect(() => {
  console.log('Stats changed:', stats.value)
})
</script>" />

كل مرة يتغير `count`، `stats` يُرجع كائنًا جديدًا بالكامل. Vue يقارن بالمرجع (`===`)، يرى كائنًا مختلفًا، ويشغل التأثير. إذا ذهب `count` من 0 إلى 2 إلى 4، `isEven` هو `true` في المرات الثلاث، لكن التأثير يُطلق عند كل تغيير لأن مرجع الكائن جديد.

## استقرار القيم الأولية (Vue 3.4+)

Vue 3.4 قدم استقرارًا تلقائيًا للخصائص المحسوبة التي تعيد قيمًا أولية:

```js
const count = ref(0)

const isEven = computed(() => count.value % 2 === 0)

watchEffect(() => console.log(isEven.value)) // true

count.value = 2 // isEven لا يزال true → التأثير لا يعمل
count.value = 4 // isEven لا يزال true → التأثير لا يعمل
count.value = 3 // isEven الآن false → التأثير يعمل
```

Vue يتحقق من `oldValue === newValue` داخليًا. إذا لم تتغير القيمة الأولية، لا يعاد تشغيل التابعين. هذا يعمل فقط للقيم الأولية لأن `{} === {}` دائمًا `false`.

## المقارنة اليدوية للكائنات

Vue 3.4+ يمرر القيمة السابقة كأول وسيط لمُحصل computed:

```vue
<script setup>
import { ref, computed, watchEffect } from 'vue'

const count = ref(0)

const stats = computed((oldValue) => {
  const newValue = {
    isEven: count.value % 2 === 0,
    category: count.value < 10 ? 'صغير' : 'كبير'
  }

  if (
    oldValue &&
    oldValue.isEven === newValue.isEven &&
    oldValue.category === newValue.category
  ) {
    return oldValue
  }

  return newValue
})

watchEffect(() => {
  console.log('Stats changed:', stats.value)
  // يعمل فقط عندما يتغير isEven أو category فعليًا
})
</script>
```

<PlaygroundLink code="<script setup>
import { ref, computed, watchEffect } from 'vue'
&#10;const count = ref(0)
&#10;const stats = computed((oldValue) => {
  const newValue = {
    isEven: count.value % 2 === 0,
    category: count.value < 10 ? 'small' : 'large'
  }
&#10;  if (
    oldValue &amp;&amp;
    oldValue.isEven === newValue.isEven &amp;&amp;
    oldValue.category === newValue.category
  ) {
    return oldValue
  }
&#10;  return newValue
})
&#10;watchEffect(() => {
  console.log('Stats changed:', stats.value)
  // Only runs when isEven or category actually changes
})
</script>" />

إرجاع المرجع القديم يخبر Vue أنه لم يتغير شيء. لا مراقبون يُطلقون، لا مكونات فرعية تعيد التقديم.

## احسب دائمًا قبل المقارنة

يجب أن تأتي المقارنة بعد الحساب الكامل، وليس قبله. إذا رجعت مبكرًا، لن يتتبع Vue التبعيات التفاعلية التي تم الوصول إليها أثناء الحساب:

```js
// سيئ: الإرجاع المبكر يتخطى تتبع التبعية
const result = computed((oldValue) => {
  if (oldValue && someCondition) {
    return oldValue // count.value لم يتم الوصول إليه أبدًا → Vue يفقد التبعية
  }
  return { doubled: count.value * 2 }
})

// جيد: احسب أولاً، ثم قارن
const result = computed((oldValue) => {
  const newValue = { doubled: count.value * 2 } // التبعية متتبعة
  if (oldValue && oldValue.doubled === newValue.doubled) {
    return oldValue
  }
  return newValue
})
```

Vue يتتبع التبعيات أثناء التنفيذ. إذا تجاوز مسار الكود `count.value`، لا يعرف Vue أن الحساب يعتمد على `count` ولن يعيد التقييم عندما يتغير.

## المقارنة العميقة للكائنات المعقدة

للكائنات ذات العديد من الخصائص أو الهياكل المتداخلة، استخدم أداة مقارنة عميقة:

```js
import { ref, computed } from 'vue'
import { isEqual } from 'lodash-es'

const filters = ref({ category: 'all', sortBy: 'date', page: 1 })

const activeFilters = computed((oldValue) => {
  const newValue = {
    ...filters.value,
    hasFilters:
      filters.value.category !== 'all' || filters.value.sortBy !== 'date'
  }

  if (oldValue && isEqual(oldValue, newValue)) {
    return oldValue
  }

  return newValue
})
```

المقارنة العميقة لها تكلفتها الخاصة، لذا استخدمها فقط عندما تكون التأثيرات النهائية أكثر تكلفة من المقارنة نفسها.

## متى تقسم إلى قيم أولية بدلاً من ذلك

غالبًا ما يكون أفضل تحسين هو عدم إرجاع كائن على الإطلاق:

```js
// بدلاً من computed واحد يعيد كائنًا
const stats = computed(() => ({
  isEven: count.value % 2 === 0,
  doubled: count.value * 2
}))

// قسم إلى computeds أولية منفصلة
const isEven = computed(() => count.value % 2 === 0)
const doubled = computed(() => count.value * 2)
```

كل computed أولي يحصل على استقرار تلقائي من Vue 3.4+ مجانًا. المكونات التي تستخدم فقط `isEven` لن تعيد التقديم عندما يتغير `doubled`.

## مقارنة

| النهج                               | الاستقرار                      | الجهد                     |
| -------------------------------------- | ------------------------------ | -------------------------- |
| كائن computed (افتراضي)              | لا شيء، مرجع جديد كل مرة | صفر                       |
| قيمة أولية computed (Vue 3.4+)          | تلقائي                      | صفر                       |
| كائن computed مع مقارنة يدوية | مستقر عندما تتطابق القيم       | كود مقارنة سطحي    |
| كائن computed مع مقارنة عميقة   | مستقر للكائنات المتداخلة      | أداة lodash/مخصصة      |
| تقسيم إلى computeds أولية         | تلقائي لكل خاصية         | إعادة هيكلة الكود المستهلك |

انظر أيضًا: [لماذا لا يتم تحديث خاصيتي المحسوبة عندما تتغير تبعية؟](/ar/q/computed-conditional-dependencies) · [كيف تجمع Vue تحديثات DOM؟](/ar/q/dom-update-batching)

## المراجع

- [computed() - وثائق Vue](https://vuejs.org/api/reactivity-core.html#computed)
- [watchEffect() - وثائق Vue](https://vuejs.org/api/reactivity-core.html#watcheffect)
- [أفضل الممارسات للحسابات - دليل Vue](https://vuejs.org/guide/essentials/computed.html#best-practices)
