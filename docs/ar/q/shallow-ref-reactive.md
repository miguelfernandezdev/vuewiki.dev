---
order: 78
title: 'متى تستخدم shallowRef / shallowReactive؟'
difficulty: 'advanced'
tags: ['reactivity', 'performance']
summary: 'shallowRef يتتبع فقط استبدال .value (وليس التغييرات المتداخلة). shallowReactive يتتبع فقط الخصائص العلوية. استخدمها للكائنات الكبيرة التي تستبدلها بالكامل.'
---

افتراضيًا، `ref` و `reactive` يجعلان بياناتك تفاعلية بعمق. Vue يتتبع كل خاصية متداخلة، بغض النظر عن العمق. هذا مريح لكن له تكلفة: Vue يجتاز شجرة الكائن بأكملها ويغلف كل كائن متداخل في Proxy. للكائنات الصغيرة هذا جيد. لقائمة من 10,000 عنصر، كل منها بخصائص متداخلة، إنه عمل مهدور إذا كنت لا تعدل أبدًا العناصر الفردية في مكانها.

[`shallowRef`](https://vuejs.org/api/reactivity-advanced.html#shallowref) و [`shallowReactive`](https://vuejs.org/api/reactivity-advanced.html#shallowreactive) يحلان هذا بتتبع المستوى العلوي فقط.

## shallowRef: يتتبع فقط استبدال `.value`

`shallowRef` يشغل تحديثات فقط عندما تستبدل `.value` بالكامل. التعديلات على الخصائص داخل القيمة لا يتم تتبعها.

```ts
import { shallowRef, triggerRef } from 'vue'

const items = shallowRef<Item[]>([])

// ❌ هذا لا يشغل إعادة تصيير
items.value.push(newItem)

// ✅ استبدال القيمة بالكامل — يشغل تحديثًا
items.value = [...items.value, newItem]

// ✅ أو تعديل والتشغيل اليدوي بالقوة
items.value.push(newItem)
triggerRef(items)
```

## shallowReactive: يتتبع فقط الخصائص الجذرية

`shallowReactive` يتتبع إضافات وحذف وتغييرات الخصائص على المستوى الجذري، لكنه لا يجعل الكائنات المتداخلة تفاعلية.

```ts
import { shallowReactive } from 'vue'

const state = shallowReactive({
  count: 0,
  nested: { deep: 'value' }
})

state.count++ // ✅ متتبع — خاصية جذرية
state.nested = { deep: 1 } // ✅ متتبع — خاصية جذرية مستبدلة
state.nested.deep = 2 // ❌ غير متتبع — تعديل متداخل
```

## متى تستخدمها

**استخدم `shallowRef` عندما:**

- تستقبل مصفوفات كبيرة من API تعرضها لكن لا تعدلها في المكان (صفوف جدول، نتائج بحث، إدخالات سجل)
- تخزن كائنات معقدة لها حالتها الداخلية التي لا تحتاج Vue لتتبعها (مثيلات مكتبات طرف ثالث، بيانات مخطط، حالة Canvas)
- دائمًا تستبدل القيمة بالكامل بدلاً من تعديل الخصائص المتداخلة

```ts
const chartData = shallowRef<ChartConfig>(initialConfig)

async function refresh() {
  const data = await fetchChartData()
  chartData.value = data // استبدال كامل يشغل تحديثًا
}
```

**استخدم `shallowReactive` عندما:**

- لديك كائن إعدادات مسطح حيث فقط الخصائص العلوية تتغير
- تبني نموذجًا حيث كل حقل قيمة بسيطة (ليس كائنًا متداخلاً)

## عميق مقابل ضحل: المفاضلة

|                | `ref` / `reactive`                 | `shallowRef` / `shallowReactive`                    |
| -------------- | ---------------------------------- | --------------------------------------------------- |
| ما يتم تتبعه   | كل شيء، تكراريًا                   | المستوى العلوي فقط                                   |
| تكلفة الإعداد  | أعلى (يغلف كل كائن متداخل)         | أقل                                                  |
| أسلوب التعديل  | عدّل أي شيء، في أي مكان            | استبدل القيمة العلوية أو استخدم `triggerRef`        |
| متى تستخدم     | افتراضي لمعظم البيانات             | مجموعات البيانات الكبيرة، كائنات خارجية، مسارات حرجة للأداء |

**ابدأ بـ `ref`/`reactive`.** انتقل فقط إلى المتغيرات الضحلة عندما تقيس مشكلة أداء أو عندما لا يكون التتبع العميق منطقيًا لبياناتك (مثل سياق Canvas أو مثيل WebSocket).

انظر أيضًا: [متى يجب استخدام markRaw و toRaw؟](/ar/q/markraw-toraw) · [ماذا يحدث عند استخدام Object.freeze() على بيانات تفاعلية؟](/ar/q/object-freeze-reactive)

## المراجع

- [shallowRef()](https://vuejs.org/api/reactivity-advanced.html#shallowref) - وثائق Vue.js
- [shallowReactive()](https://vuejs.org/api/reactivity-advanced.html#shallowreactive) - وثائق Vue.js
- [triggerRef()](https://vuejs.org/api/reactivity-advanced.html#triggerref) - وثائق Vue.js
