---
order: 47
title: 'ما هي المكونات الوظيفية ومتى تكون مفيدة؟'
difficulty: 'intermediate'
tags: ['components', 'performance']
summary: 'دوال عادية تستقبل props وتعيد VNodes. لا مثيل، لا حالة، لا دورة حياة. في Vue 3، مكسب الأداء مقارنة بالمكونات ذات الحالة لا يكاد يذكر.'
---

المكونات الوظيفية هي مكونات معرّفة كدوال عادية تستقبل props وتعيد VNodes. ليس لها مثيل، ولا حالة تفاعلية، ولا خطافات دورة حياة، ولا سياق `this`. في Vue 2، قدمت ميزة أداء قابلة للقياس لأنها تخطت حمل إنشاء مثيل المكون. في Vue 3، المكونات ذات الحالة سريعة جدًا بالفعل لدرجة أن فرق الأداء لا يكاد يذكر. المكونات الوظيفية لا تزال موجودة لكن استخدامها الرئيسي الآن هو أنماط التقديم البرمجي، وليس التحسين.

## الصيغة في Vue 3

```ts
import { h } from 'vue'
import type { FunctionalComponent } from 'vue'

interface BadgeProps {
  label: string
  color?: 'green' | 'red' | 'blue'
}

const Badge: FunctionalComponent<BadgeProps> = (props, { slots }) => {
  return h(
    'span',
    {
      class: `badge badge-${props.color ?? 'blue'}`
    },
    props.label
  )
}

Badge.props = {
  label: { type: String, required: true },
  color: { type: String, default: 'blue' }
}
```

تستقبل الدالة `props` كأول وسيطة وكائن سياق بـ `slots` و `emit` و `attrs` كالثانية.

## الاستخدام مع JSX/TSX

المكونات الوظيفية تبدو أكثر طبيعية مع JSX:

```tsx
const Badge: FunctionalComponent<BadgeProps> = (props) => (
  <span class={`badge badge-${props.color ?? 'blue'}`}>{props.label}</span>
)
```

## ما لا يمكنها فعله

| الميزة                             | مكون SFC | مكون وظيفي               |
| ---------------------------------- | -------- | ------------------------ |
| حالة تفاعلية (`ref`, `reactive`)   | نعم      | لا                        |
| خطافات دورة الحياة                 | نعم      | لا                        |
| `watch` / `computed`               | نعم      | لا                        |
| صيغة القالب                        | نعم      | لا (دالة تقديم فقط)      |
| `<style scoped>`                   | نعم      | لا                        |
| مثيل المكون (`this`)               | نعم      | لا                        |
| الخانات (slots)                    | نعم      | نعم                       |
| التحقق من props                    | نعم      | نعم                       |
| إصدار الأحداث (emit)               | نعم      | نعم                       |

## متى تكون مفيدة فعلاً

### 1. مكونات غلاف رقيقة

مكونات فقط تمرر أو تعيد تشكيل props لمكون آخر:

```ts
const PrimaryButton: FunctionalComponent<ButtonProps> = (props, { slots }) => {
  return h(BaseButton, { ...props, variant: 'primary' }, slots)
}
```

### 2. منطق قائم على التقديم (مساعدات تقديم شرطي)

```ts
const Show: FunctionalComponent<{ when: boolean }> = (props, { slots }) => {
  return props.when ? slots.default?.() : null
}
```

### 3. أنماط الرتب العالية في المكتبات

المكتبات التي تنشئ مكونات برمجيًا تستفيد من توقيع الدالة الخفيف بدلاً من إعداد SFC الكامل.

## مكونات وظيفية في Vue 2 مقابل Vue 3

في Vue 2، كانت المكونات الوظيفية محددة بـ `functional: true` في SFCs أو في خيارات المكون، وكان لها فائدة أداء كبيرة لأن إنشاء مثيل المكون في Vue 2 كان مكلفًا.

Vue 3 حسّن المكونات ذات الحالة بشكل كبير (إنشاء مثيل أسرع، تحسينات المترجم، تفاعل قائم على Proxy) لدرجة أن فرق الحمل إضافي ضئيل. فريق Vue يوصي باستخدام SFCs القياسية مع `<script setup>` لكل شيء ما لم يكن لديك سبب محدد لاستخدام دالة تقديم.

## هل يجب استخدامها؟

لكود التطبيق، تقريبًا أبدًا. SFC قياسي مع `<script setup>` أكثر قابلية للقراءة، يدعم الأنماط النطاقية، لديه دعم أدوات أفضل، وفرق الأداء لا يبرر المقايضة. استخدم المكونات الوظيفية عندما تبني مكتبة تحتاج توليد مكونات برمجيًا، أو عندما لا يحتوي المكون على حالة وتكون دالة التقديم أوضح من القالب.

انظر أيضًا: [كيف تعمل دوال التقديم و JSX؟](/ar/q/render-functions-jsx) · [ما هي الخانات (slots)؟](/ar/q/slots)

## المراجع

- [دوال التقديم](https://vuejs.org/guide/extras/render-function.html) - وثائق Vue.js
- [المكونات الوظيفية](https://vuejs.org/guide/extras/render-function.html#functional-components) - وثائق Vue.js
