---
order: 105
title: 'كيف تعلن عن props مع TypeScript في Vue 3؟'
difficulty: 'beginner'
tags: ['typescript', 'components']
summary: 'مرر واجهة TypeScript إلى defineProps كـ generic: defineProps<{ title: string }>. يقوم Vue بإنشاء فحوصات وقت التشغيل من أنواعك.'
---

في Vue 3 مع `<script setup>`، تعلن عن props باستخدام [`defineProps`](https://vuejs.org/api/sfc-script-setup.html#defineprops-defineemits)، وهي ماكرو مترجم يعالجها Vue في وقت البناء. لا تحتاج لاستيرادها؛ إنها متاحة تلقائيًا داخل `<script setup>`.

## التصريح الأساسي

مرر نوعًا أو واجهة TypeScript إلى `defineProps` كمعامل generic. يقوم Vue بإنشاء فحوصات props في وقت التشغيل من أنواعك:

```vue
<script setup lang="ts">
interface Props {
  title: string
  count?: number
  items: string[]
}

const props = defineProps<Props>()
</script>

<template>
  <h2>{{ props.title }}</h2>
  <span>{{ props.count }} items</span>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
interface Props {
  title: string
  count?: number
  items: string[]
}
&#10;const props = defineProps<Props>()
</script>
&#10;<template>
  <h2>{{ props.title }}</h2>
  <span>{{ props.count }} items</span>
</template>" />

الخصائص الاختيارية (المحددة بـ `?`) مسموح لها أن تكون `undefined`. الخصائص الإلزامية تسبب تحذيرًا في وقت التشغيل إذا لم يوفرها المكون الأب.

## القيم الافتراضية مع withDefaults

بما أنه لا يمكنك استخدام خيار `default` مع الصيغة المعتمدة على النوع، يوفر Vue [`withDefaults`](https://vuejs.org/api/sfc-script-setup.html#default-props-values-when-using-type-declaration):

```vue
<script setup lang="ts">
interface Props {
  title: string
  count?: number
  tags?: string[]
}

const props = withDefaults(defineProps<Props>(), {
  count: 0,
  tags: () => ['vue']
})
// props.count الآن هو `number` (وليس `number | undefined`)
// props.tags الآن هو `string[]` (وليس `string[] | undefined`)
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
interface Props {
  title: string
  count?: number
  tags?: string[]
}
&#10;const props = withDefaults(defineProps<Props>(), {
  count: 0,
  tags: () => ['vue']
})
// props.count is now `number` (not `number | undefined`)
// props.tags is now `string[]` (not `string[] | undefined`)
</script>" />

للمصفوفات والكائنات، استخدم دالة مصنع (`() => ['vue']`)، لنفس سبب `data()` في Options API: كل نسخة مكون تحتاج نسختها الخاصة.

## التفكيك التفاعلي (3.5+)

منذ Vue 3.5، يمكنك تفكيك props مع الحفاظ على التفاعلية. القيم الافتراضية تستخدم صيغة JavaScript القياسية:

```vue
<script setup lang="ts">
const {
  title,
  count = 0,
  tags = ['vue']
} = defineProps<{
  title: string
  count?: number
  tags?: string[]
}>()
</script>

<template>
  <!-- `title` و `count` تفاعليان — لا حاجة لـ `.value` في القالب -->
  <h2>{{ title }}</h2>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const {
  title,
  count = 0,
  tags = ['vue']
} = defineProps<{
  title: string
  count?: number
  tags?: string[]
}>()
</script>
&#10;<template>
&#10;  <h2>{{ title }}</h2>
</template>" />

هذا يحل محل `withDefaults` في معظم الحالات. المتغيرات المفككة تفاعلية في القالب وفي `watch`/`computed`، لكن إذا مررتها إلى دالة عادية، فهي مجرد قيم في تلك النقطة.

## الأنواع المعقدة

يمكن للـ Props استخدام الاتحادات، الأنواع الحرفية، والواجهات المستوردة:

```vue
<script setup lang="ts">
import type { User } from '@/types'

interface Props {
  user: User
  status: 'active' | 'inactive' | 'pending'
  onUpdate?: (user: User) => void
}

const props = defineProps<Props>()
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
import type { User } from '@/types'
&#10;interface Props {
  user: User
  status: 'active' | 'inactive' | 'pending'
  onUpdate?: (user: User) => void
}
&#10;const props = defineProps<Props>()
</script>" />

هناك [قيود على الأنواع التي يمكنك استخدامها](/ar/q/defineprops-type-limitations). على سبيل المثال، لا يمكنك استخدام الأنواع الشرطية أو الأسماء المستعارة للأنواع المستوردة التي تتحل إلى generics معقدة في بعض الحالات.

## لماذا لا الصيغة التشغيلية؟

يدعم Vue أيضًا صيغة كائن تشغيلية (`defineProps({ title: String })`) لا تحتاج TypeScript. الصيغة المعتمدة على النوع أفضل لأن:

1. **دعم IDE**: الأنواع تتدفق إلى القالب، الإكمال التلقائي يعمل، إعادة الهيكلة تلتقط جميع الاستخدامات
2. **لا ازدواجية**: أنواع TypeScript الخاصة بك هي تعريفات props، وليس تصريحًا موازيًا
3. **أكثر صرامة**: أنواع الاتحاد، الأنواع الحرفية، والأشكال المعقدة التي لا تستطيع الصيغة التشغيلية التعبير عنها

انظر أيضًا: [ما هي قيود أنواع defineProps؟](/ar/q/defineprops-type-limitations) · [كيف تصدر أحداثًا مع TypeScript؟](/ar/q/emit-events-typescript) · [ما الفرق بين props و state؟](/ar/q/props-vs-state) · [لماذا يحذر Vue عند تعديل props؟](/ar/q/mutating-props-warning)

## المراجع

- [كتابة أنواع Props المكونات](https://vuejs.org/guide/typescript/composition-api.html#typing-component-props) - وثائق Vue.js
- [defineProps()](https://vuejs.org/api/sfc-script-setup.html#defineprops-defineemits) - وثائق Vue.js
- [تفكيك Props التفاعلي](https://vuejs.org/guide/components/props.html#reactive-props-destructure) - وثائق Vue.js
