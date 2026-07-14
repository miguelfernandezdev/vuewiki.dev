---
order: 83
title: 'متى يجب استخدام markRaw و toRaw؟'
difficulty: 'advanced'
tags: ['reactivity', 'performance']
summary: 'markRaw يمنع كائنًا من أن يصبح تفاعليًا (للمكتبات، عناصر DOM، البيانات الثابتة). toRaw يعيد الكائن الأصلي خلف Proxy التفاعلي.'
---

[markRaw](https://vuejs.org/api/reactivity-advanced.html#markraw) يخبر Vue بألا يغلف كائنًا أبدًا في [Proxy](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy) تفاعلي. [toRaw](https://vuejs.org/api/reactivity-advanced.html#toraw) يعيد الكائن الأصلي خلف Proxy موجود. كلاهما موجود لأن ليس كل شيء ينتمي داخل نظام التفاعل.

## markRaw: منع كائن من أن يصبح تفاعليًا

عند تخزين نسخة مكتبة طرف ثالث، أو عنصر DOM، أو مجموعة بيانات ثابتة كبيرة داخل حالة تفاعلية، Vue يغلفها في Proxy. هذا يسبب مشاكل: دوال المكتبة الداخلية يمكن أن تنكسر، فحوصات الهوية تفشل، وتدفع كلفة تتبع لبيانات لن تؤدي أبدًا إلى إعادة عرض.

```ts
import { reactive, markRaw } from 'vue'
import mapboxgl from 'mapbox-gl'

// خطأ: نسخة Mapbox تحصل على Proxy، الدوال الداخلية قد تنكسر
const state = reactive({
  map: new mapboxgl.Map({ container: 'map' })
})

// صحيح: markRaw يمنع تغليف Proxy
const state = reactive({
  map: markRaw(new mapboxgl.Map({ container: 'map' }))
})
```

### المرشحون الشائعون لـ markRaw

```ts
// نسخ المكتبات (رسوم بيانية، محررات، خرائط)
const editor = markRaw(monaco.editor.create(element, {}))

// نسخ الفئات ذات الحالة الداخلية
const ws = markRaw(new WebSocketManager('ws://example.com'))

// مجموعات بيانات ثابتة كبيرة لا تتغير أبدًا
const geoData = markRaw(await fetch('/huge.json').then((r) => r.json()))

// عناصر DOM مخزنة في حالة تفاعلية
const el = markRaw(document.getElementById('canvas')!)
```

### أفضل نمط: shallowRef + markRaw

[shallowRef](https://vuejs.org/api/reactivity-advanced.html#shallowref) يتتبع فقط إعادة تعيين `.value` (وليس الخصائص العميقة)، و `markRaw` يمنع الكائن المعين من أن يصبح Proxy:

```ts
import { shallowRef, markRaw, onMounted, onUnmounted } from 'vue'

function useChart(containerId: string) {
  const chart = shallowRef<Chart | null>(null)

  onMounted(() => {
    chart.value = markRaw(
      new Chart(containerId, {
        /* إعدادات */
      })
    )
  })

  onUnmounted(() => {
    chart.value?.destroy()
  })

  return { chart }
}
```

## toRaw: الوصول إلى الكائن الأصلي خلف Proxy

`toRaw` يزيل Proxy التفاعلي ويعيد الكائن العادي الأساسي. استخدمه عندما تحتاج لتمرير بيانات لشيء لا يجب أن يستقبل Proxy (واجهات برمجة، مكتبات، استنساخ منظم، مقارنة).

```ts
import { reactive, toRaw } from 'vue'

const state = reactive({ name: 'آنا', age: 30 })

// إرسال بيانات عادية لواجهة برمجة (بدون Proxy في الحمولة)
await fetch('/api/users', {
  method: 'POST',
  body: JSON.stringify(toRaw(state))
})

// structuredClone يحتاج كائنات عادية
const snapshot = structuredClone(toRaw(state))

// مقارنة الهوية
const raw = toRaw(state)
console.log(raw === state) // false (state هو Proxy)
```

## markRaw مقابل toRaw

|                     | `markRaw`                          | `toRaw`                                 |
| ------------------- | ---------------------------------- | --------------------------------------- |
| متى تستخدم         | قبل التخزين في حالة تفاعلية   | بعد أن يصبح الشيء تفاعليًا     |
| ما يفعله        | يضع علامة على الكائن حتى لا يُغلف أبدًا | يعيد الكائن العادي خلف Proxy |
| دائم؟          | نعم، العلامة تبقى على الكائن  | لا، يفك التغليف مرة واحدة فقط            |
| يغير الكائن؟ | يضيف علامة `__v_skip`             | لا                                      |

## تنبيه: markRaw سطحي

`markRaw` يمنع فقط الكائن الجذر من أن يصبح Proxy. الكائنات المتداخلة يمكن أن تُغلف إذا تم الوصول إليها من خلال أب تفاعلي:

```ts
const data = markRaw({ nested: { value: 1 } })

const state = reactive({ data })
// state.data لن يُغلف
// لكن state.data.nested قد يُغلف في بعض الحالات الحدودية

// أكثر أمانًا: ادمج مع shallowRef
const safeData = shallowRef(markRaw(data))
```

انظر أيضًا: [ماذا يحدث عند استخدام Object.freeze() على بيانات تفاعلية؟](/ar/q/object-freeze-reactive) · [ما هو خطر هوية Proxy التفاعلي؟](/ar/q/proxy-identity-hazard)

## المراجع

- [markRaw() - توثيق Vue](https://vuejs.org/api/reactivity-advanced.html#markraw)
- [toRaw() - توثيق Vue](https://vuejs.org/api/reactivity-advanced.html#toraw)
- [shallowRef() - توثيق Vue](https://vuejs.org/api/reactivity-advanced.html#shallowref)
