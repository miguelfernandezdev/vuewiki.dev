---
order: 40
title: 'كيف تعمل دوال التصيير و JSX في Vue؟'
difficulty: 'intermediate'
tags: ['components', 'v-model']
summary: 'h() تنشئ vnodes برمجيًا بدلاً من استخدام القوالب. JSX هو سكر نحوي لـ h(). القوالب تُترجم إلى دوال تصيير في وقت البناء.'
---

دوال التصيير هي بديل للقوالب. بدلاً من كتابة ترميز شبيه بـ HTML، تستخدم دالة `h()` (أو JSX) لإنشاء vnodes برمجيًا. القوالب تُترجم إلى دوال تصيير في وقت البناء، لذا دوال التصيير هي ما ينفذه Vue فعليًا.

## دالة h()

`h` تعني "hyperscript" (JavaScript ينشئ HTML). تأخذ وسمًا (أو مكونًا)، props، وأبناء:

```ts
import { h, ref } from 'vue'

export default {
  setup() {
    const count = ref(0)

    return () =>
      h(
        'button',
        {
          onClick: () => count.value++
        },
        `Count: ${count.value}`
      )
  }
}
```

عندما يعيد `setup` دالة بدلاً من كائن، تلك الدالة هي دالة التصيير.

## JSX (البديل القابل للقراءة)

JSX يجعل دوال التصيير تبدو أقرب إلى القوالب. يتطلب `@vitejs/plugin-vue-jsx`:

```tsx
import { ref, defineComponent } from 'vue'

export default defineComponent({
  setup() {
    const count = ref(0)

    return () => (
      <button onClick={() => count.value++}>Count: {count.value}</button>
    )
  }
})
```

## متى تكون دوال التصيير منطقية

القوالب تتعامل مع 95% من الحالات. دوال التصيير مفيدة عندما يكون الإخراج ديناميكيًا جدًا لصيغة القالب:

```ts
import { h } from 'vue'

// مستوى عنوان ديناميكي: h1, h2, h3...
function DynamicHeading(props: { level: number }, { slots }) {
  return h(`h${props.level}`, slots.default?.())
}
DynamicHeading.props = ['level']
```

```tsx
// نفس المكون في JSX
function DynamicHeading(props: { level: number }, { slots }) {
  const Tag = `h${props.level}`
  return <Tag>{slots.default?.()}</Tag>
}
```

فعل هذا في قالب سيتطلب سلسلة `v-if` لكل مستوى عنوان.

## الأنماط الرئيسية

**القوائم تحتاج مفاتيح**، تمامًا كما في القوالب:

```ts
return () =>
  h(
    'ul',
    items.value.map((item) => h('li', { key: item.id }, item.name))
  )
```

**معدلات الأحداث** تستخدم `withModifiers` و `withKeys`:

```ts
import { h, withModifiers, withKeys } from 'vue'

h(
  'button',
  {
    onClick: withModifiers(handleClick, ['stop', 'prevent'])
  },
  'Click'
)

h('input', {
  onKeyup: withKeys(handleEnter, ['enter'])
})
```

**v-model** يتم توسيعه يدويًا:

```ts
h(CustomInput, {
  modelValue: text.value,
  'onUpdate:modelValue': (val) => {
    text.value = val
  }
})
```

**التوجيهات المخصصة** تستخدم `withDirectives`:

```ts
import { h, withDirectives } from 'vue'

const vFocus = { mounted: (el) => el.focus() }

withDirectives(h('input'), [[vFocus]])
```

## القوالب مقابل دوال التصيير

|                            | القوالب                       | دوال التصيير / JSX            |
| -------------------------- | ----------------------------- | ----------------------------- |
| سهولة القراءة              | شبيهة بـ HTML، مألوفة         | JavaScript، أكثر تفصيلاً      |
| تحسينات المترجم            | رفع ثابت، علامات التصحيح      | لا شيء (تختار الخروج)         |
| الإخراج الديناميكي         | محدود بصيغة التوجيهات         | مرونة JavaScript كاملة        |
| دعم IDE                    | أدوات Vue خاصة (Volar)        | TypeScript/JSX قياسي          |
| حالة الاستخدام             | معظم المكونات                 | منطق تصيير ديناميكي عالي      |

فضل القوالب افتراضيًا. استخدم دوال التصيير عندما يكون القالب صعبًا أو مستحيل التعبير عنه تصريحيًا.

انظر أيضًا: [ما هي المكونات الوظيفية؟](/ar/q/functional-components) · [ما هي الفتحات؟](/ar/q/slots)

## المراجع

- [دوال التصيير و JSX](https://vuejs.org/guide/extras/render-function.html) - وثائق Vue.js
- [h()](https://vuejs.org/api/render-function.html#h) - وثائق Vue.js
