---
order: 59
title: 'ما الفرق بين Composition API و React Hooks؟'
difficulty: 'advanced'
tags: ['composition-api', 'watchers']
summary: 'دالة setup() في Vue تُشغل مرة واحدة لكل نسخة؛ دالة المكون في React تُشغل في كل عرض. هذا يلغي الإغلاقات القديمة ومصفوفات التبعية و useCallback/useMemo.'
---

تبدو متشابهة على السطح، كلاهما يستخرج منطقًا قابلاً لإعادة الاستخدام في دوال. لكن لديهما فرق جوهري: `setup` في Vue يُشغل **مرة واحدة** لكل نسخة مكون، بينما دالة المكون في React تُشغل في **كل عرض**. هذا الفرق الواحد يلغي فئات كاملة من الأخطاء والأنماط غير الضرورية التي يتعامل معها مطورو React يوميًا.

## setup يُشغل مرة واحدة

```vue
<script setup>
import { ref, watchEffect } from 'vue'

// This code runs ONCE when the component is created
const count = ref(0)
console.log('setup') // logs once

watchEffect(() => {
  // This runs when dependencies change, not on every render
  console.log(count.value)
})
</script>
```

<PlaygroundLink code="<script setup>
import { ref, watchEffect } from 'vue'
&#10;// This code runs ONCE when the component is created
const count = ref(0)
console.log('setup') // logs once
&#10;watchEffect(() => {
  // This runs when dependencies change, not on every render
  console.log(count.value)
})
</script>" />

في React، دالة المكون المكافئة يعاد تنفيذها في كل تغيير حالة، كل تغيير خاصية، كل إعادة عرض للأب. هذا يخلق مشاكل لا يعاني منها Vue.

## لا إغلاقات قديمة

في React، الدوال تلتقط قيمة الحالة في وقت العرض. إذا اشتعل `setTimeout` لاحقًا، سيرى قيمة قديمة ("إغلاق قديم"). في Vue، `ref.value` يقرأ دائمًا القيمة الحالية:

```ts
// Vue: always current
const count = ref(0)

onMounted(() => {
  setInterval(() => {
    console.log(count.value) // always the latest value
  }, 1000)
})
```

```tsx
// React: stale closure problem
const [count, setCount] = useState(0)

useEffect(() => {
  setInterval(() => {
    console.log(count) // captures the value from the render when useEffect ran
  }, 1000)
}, []) // missing dep, always logs 0
```

## لا مصفوفات تبعية

Vue يتتبع التبعيات التفاعلية تلقائيًا. لا تحتاج إلى سردها:

```ts
// Vue: auto-tracking
watchEffect(() => {
  fetchResults(query.value, filter.value)
  // Vue knows this depends on query and filter
})

// React: manual dependency array
useEffect(() => {
  fetchResults(query, filter)
}, [query, filter]) // forget one → stale data, add wrong one → infinite loop
```

## لا useCallback / useMemo

React يعيد إنشاء الدوال في كل عرض، لذا تغلفها في `useCallback` لمنع إعادة عرض المكونات الفرعية. دوال Vue تُنشأ مرة واحدة في `setup` ولا تُعاد إنشاؤها أبدًا:

```ts
// Vue: just define the function
function handleClick() {
  count.value++
}
// pass it to children, no wrapper needed

// React: needs memoization
const handleClick = useCallback(() => {
  setCount((c) => c + 1)
}, [])
```

نفس الشيء للحسابات المكلفة. `computed` في Vue يتتبع التبعيات ويخبؤها تلقائيًا. React يحتاج `useMemo` مع مصفوفة تبعية.

## composables يمكن أن تكون شرطية

React Hooks يجب استدعاؤها بنفس الترتيب في كل عرض (لا شروط، لا حلقات، لا إرجاعات مبكرة قبل hooks). composables Vue ليس لديها مثل هذا القيد لأن `setup` يُشغل مرة واحدة:

```ts
// Vue: perfectly fine
if (featureEnabled) {
  const { data } = useSomeFeature()
}

// React: "Hooks cannot be called conditionally"
```

## مقارنة جنبًا إلى جنب

| الاهتمام              | Vue Composition API                        | React Hooks                            |
| -------------------- | ------------------------------------------ | -------------------------------------- |
| التنفيذ            | `setup` يُشغل مرة واحدة                          | دالة المكون تُشغل في كل عرض   |
| الإغلاقات القديمة       | غير ممكن (ref.value دائمًا حالي) | خطأ شائع، يحتاج حلولاً          |
| تتبع التبعيات  | تلقائي                                  | مصفوفات يدوية، قواعد lint              |
| حفظ الدوال | غير مطلوب                                 | `useCallback` مطلوب للأداء |
| حفظ القيم    | `computed()` يتتبع تلقائيًا                   | `useMemo` مع مصفوفة تبعية        |
| الاستخدام الشرطي    | مسموح                                    | ممنوع (قواعد hooks)             |
| نطاق إعادة العرض      | دقيق (فقط ما تغير)           | شجرة المكون بأكملها افتراضيًا       |

## أنماط React يجب تجنبها في Vue

إذا كنت قادمًا من React، تخلص من هذه العادات:

- لا تغلف الدوال في computed لـ "حفظها". فقط عرّف الدالة.
- لا تنشئ مصفوفات تبعية صريحة لـ `watchEffect`. يتتبع تلقائيًا.
- لا تقلق بشأن قديمة الإغلاق. `ref.value` دائمًا حالي.
- لا تضف تحسينات على غرار `React.memo`. تفاعلية Vue دقيقة بالفعل.

انظر أيضًا: [ما هي Composition API وكيف تختلف عن Options API؟](/ar/q/composition-api-vs-options-api) · [ما هو composable؟](/ar/q/what-is-a-composable)

## المراجع

- [Composition API FAQ](https://vuejs.org/guide/extras/composition-api-faq.html) - Vue.js docs
- [watchEffect](https://vuejs.org/api/reactivity-core.html#watcheffect) - Vue.js docs
- [computed](https://vuejs.org/api/reactivity-core.html#computed) - Vue.js docs
