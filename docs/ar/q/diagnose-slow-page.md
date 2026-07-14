---
order: 129
title: 'صفحة تستغرق 3-4 ثوانٍ لتصبح تفاعلية. كيف تشخص وتصلح؟'
difficulty: 'advanced'
tags: ['performance', 'debugging', 'watchers']
summary: 'قس أولاً (Performance tab، Lighthouse). تحقق من الشبكة (طلبات API بطيئة/كثيرة)، الحزمة (تقسيم الكود)، والتقديم (تفاعل مفرط).'
---

اتبع عملية منظمة: قس، حدد فئة عنق الزجاجة، أصلح، قس مرة أخرى. عنق الزجاجة دائمًا أحد ثلاثة أشياء: الشبكة (بطيئة أو طلبات API كثيرة)، الحزمة (كود JavaScript كبير جدًا)، أو التقديم (عمل كثير على الخيط الرئيسي).

## الخطوة 1: القياس

افتح أدوات مطوري المتصفح وسجل تتبع أداء (Performance trace) لتحميل الصفحة. هذا يعطيك مخططًا مضيئًا يظهر أين يُقضى الوقت بالضبط.

المقاييس الرئيسية للتحقق:

- **الوقت حتى التفاعل (TTI)**: عندما تستجيب الصفحة للإدخال
- **أكبر محتوى مرئي (LCP)**: عندما يكون المحتوى الرئيسي مرئيًا
- **إجمالي وقت الحظر (TBT)**: كم من الوقت كان الخيط الرئيسي محظورًا

قم أيضًا بتشغيل تدقيق Lighthouse (DevTools > علامة Lighthouse) للحصول على ملخص مقيد بتوصيات محددة.

## الخطوة 2: تحقق من الشبكة

افتح علامة الشبكة وأعد التحميل. ابحث عن:

**استدعاءات API بطيئة**: نقطة نهاية تستغرق ثانيتين تجعل الصفحة بأكملها تنتظر. أصلح على الخادم (استعلامات قاعدة البيانات، التخزين المؤقت، التقسيم) أو جلب بالتوازي بدلاً من التسلسل.

```vue
<script setup>
// سيء: تسلسلي — الوقت الإجمالي = A + B + C
const users = await fetch('/api/users').then((r) => r.json())
const posts = await fetch('/api/posts').then((r) => r.json())
const stats = await fetch('/api/stats').then((r) => r.json())

// جيد: متوازي — الوقت الإجمالي = max(A, B, C)
const [users, posts, stats] = await Promise.all([
  fetch('/api/users').then((r) => r.json()),
  fetch('/api/posts').then((r) => r.json()),
  fetch('/api/stats').then((r) => r.json())
])
</script>
```

<PlaygroundLink code="<script setup>
// BAD: sequential — total time = A + B + C
const users = await fetch('/api/users').then((r) => r.json())
const posts = await fetch('/api/posts').then((r) => r.json())
const stats = await fetch('/api/stats').then((r) => r.json())
&#10;// GOOD: parallel — total time = max(A, B, C)
const [users, posts, stats] = await Promise.all([
  fetch('/api/users').then((r) => r.json()),
  fetch('/api/posts').then((r) => r.json()),
  fetch('/api/stats').then((r) => r.json())
])
</script>" />

**طلبات كثيرة جدًا**: 20 استدعاء API عند تحميل الصفحة يعني 20 رحلة ذهاب وإياب. ادمج في نقاط نهاية أقل أو استخدم نمط BFF (الواجهة الخلفية للواجهة الأمامية).

**حمولات كبيرة**: API يعيد 500 كيلوبايت من JSON عندما تحتاج الصفحة فقط 10 حقول. أضف تقسيمًا (pagination)، اختيار الحقول، أو ضغط الاستجابة.

## الخطوة 3: تحقق من حجم الحزمة

شغّل `npx vite-bundle-visualizer` لترى ما في حزمة JavaScript الخاصة بك. المشكلات الشائعة:

**استيراد مكتبات كاملة عندما تحتاج دالة واحدة**:

```js
// سيء: يستورد كل lodash (~70 كيلوبايت)
import _ from 'lodash'

// جيد: يستورد debounce فقط (~1 كيلوبايت)
import debounce from 'lodash-es/debounce'
```

**عدم تقسيم كود المسارات**:

```ts
// سيء: كل المسارات في الحزمة الرئيسية
import Dashboard from './views/Dashboard.vue'
import Settings from './views/Settings.vue'

// جيد: كل مسار يُحمّل عند الطلب
const Dashboard = () => import('./views/Dashboard.vue')
const Settings = () => import('./views/Settings.vue')
```

**مكونات ثقيلة تُحمّل بشغف**:

```vue
<script setup>
// سيء: مكتبة الرسم البياني تُحمّل حتى لو كانت علامة التبويب غير مرئية
import HeavyChart from './HeavyChart.vue'

// جيد: تُحمّل فقط عند التقديم
const HeavyChart = defineAsyncComponent(() => import('./HeavyChart.vue'))
</script>
```

<PlaygroundLink code="<script setup>
// BAD: chart library loads even if the tab isn't visible
import HeavyChart from './HeavyChart.vue'
&#10;// GOOD: loads only when rendered
const HeavyChart = defineAsyncComponent(() => import('./HeavyChart.vue'))
</script>" />

## الخطوة 4: تحقق من مشكلات تفاعل Vue

افتح Vue DevTools وانظر إلى علامة الأداء. رتّب المكونات حسب وقت التقديم.

**عدد كبير جدًا من refs أو عمق كبير جدًا**: `reactive()` على مصفوفة من 10,000 عنصر ينشئ Proxy لكل كائن متداخل. استخدم `shallowRef` عندما تستبدل البيانات بالكامل.

```js
// سيء: Vue ينشئ أغلفة Proxy لكل عنصر وخاصية متداخلة
const items = ref(hugeArrayFromApi)

// جيد: فقط ref المستوى الأعلى هو التفاعلي
const items = shallowRef(hugeArrayFromApi)
```

**مراقبون يسببون تحديثات متتالية**: `watch` يعدّل الحالة مما يؤدي إلى تقديم آخر، مما يشغل watch آخر.

```js
// سيء: watch يشغل تغيير حالة → إعادة تقديم → watch يُطلق مرة أخرى
watch(items, () => {
  filteredItems.value = items.value.filter((i) => i.active)
})

// جيد: computed مخبأ، يُشغل مرة واحدة لكل تغيير تبعية
const filteredItems = computed(() => items.value.filter((i) => i.active))
```

**طرق تُستدعى في القوالب**: طريقة في تعبير القالب تُشغّل في كل تقديم. computed يُشغّل فقط عندما تتغير تبعياته.

```vue
<!-- سيء: expensiveFilter() تُشغّل في كل تقديم -->
<div v-for="item in expensiveFilter(items)" :key="item.id">

<!-- جيد: تُشغّل فقط عندما تتغير items -->
<div v-for="item in filteredItems" :key="item.id">
```

<PlaygroundLink code="<div v-for=&quot;item in expensiveFilter(items)&quot; :key=&quot;item.id&quot;>
&#10;<div v-for=&quot;item in filteredItems&quot; :key=&quot;item.id&quot;>" />

## الخطوة 5: تحقق من مشكلات التقديم

**v-if مقابل v-show**: `v-if` يدمر ويعيد إنشاء DOM. لشيء يتكرر تشغيله (علامات التبويب، التلميحات)، `v-show` يبدّل فقط `display: none`.

**عدم وجود :key على v-for**: بدون مفتاح ثابت، لا يمكن لـ Vue تتبع العناصر التي تغيرت ويعيد تقديم القائمة بأكملها بدلاً من تصحيح العناصر الفردية.

**قوائم كبيرة بدون افتراضية**: 10,000 عقدة DOM مكلفة. استخدم `@tanstack/vue-virtual` أو `vue-virtual-scroller` لتقديم العناصر المرئية فقط.

```vue
<script setup>
import { useVirtualList } from '@vueuse/core'

const { list, containerProps, wrapperProps } = useVirtualList(items, {
  itemHeight: 50
})
</script>
```

<PlaygroundLink code="<script setup>
import { useVirtualList } from '@vueuse/core'
&#10;const { list, containerProps, wrapperProps } = useVirtualList(items, {
  itemHeight: 50
})
</script>" />

**مكونات تعيد التقديم دون داع**: تحقق من Vue DevTools للمكونات التي تعيد التقديم عندما لا يجب عليها. سبب شائع: props غير مستقرة (تمرير مرجع كائن جديد كل تقديم).

## الخطوة 6: قس مرة أخرى

بعد كل إصلاح، أعد تشغيل تتبع الأداء وتدقيق Lighthouse. قارن TTI و LCP و TBT قبل وبعد. إذا لم تتحسن الأرقام، فإن الإصلاح استهدف عنق الزجاجة الخطأ. عد إلى الخطوة 2.

## قائمة مراجعة التشخيص

| عنق الزجاجة              | أداة التعرف                      | الإصلاحات الشائعة                                  |
| ------------------------ | --------------------------------- | -------------------------------------------------- |
| APIs بطيئة               | علامة الشبكة، مخطط waterfall      | طلبات متوازية، تخزين مؤقت، تقسيم                    |
| طلبات كثيرة              | علامة الشبكة، عدد الطلبات         | دمج نقاط النهاية، BFF                              |
| حزمة كبيرة               | vite-bundle-visualizer            | تقسيم الكود، مسارات كسولة، tree shaking            |
| تفاعل عميق               | علامة أداء Vue DevTools           | shallowRef، تجنب التفاعل العميق على البيانات الكبيرة |
| مراقبون متتاليون         | خط زمني Vue DevTools              | استبدال watch بـ computed                          |
| قوائم كبيرة              | علامة العناصر، عدد عقد DOM        | التمرير الافتراضي                                  |
| إعادة تقديم غير ضرورية   | إضاءات مكونات Vue DevTools        | Props ثابتة، v-once، v-memo                        |

## هيكل المقابلة

عند الإجابة على هذا السؤال في مقابلة، اتبع العملية بالترتيب: قس، شبكة، حزمة، تفاعل، تقديم، قس مرة أخرى. السير خلال عملية تشخيص منظمة يُظهر نضجًا هندسيًا أكثر من سرد تحسينات عشوائية.

انظر أيضًا: [كيف تحسّن الأداء في تطبيق Vue؟](/ar/q/performance-optimization) · [ما هما v-once و v-memo؟](/ar/q/v-once-v-memo) · [كيف تنشئ قائمة افتراضية؟](/ar/q/list-virtualization) · [ما هو tree-shaking؟](/ar/q/tree-shaking-vue3)

## المراجع

- [الأداء](https://vuejs.org/guide/best-practices/performance.html) - وثائق Vue.js
- [Lighthouse](https://developer.chrome.com/docs/lighthouse/) - وثائق Chrome
- [Web Vitals](https://web.dev/articles/vitals) - web.dev
