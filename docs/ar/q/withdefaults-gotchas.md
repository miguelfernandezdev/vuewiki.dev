---
order: 110
title: 'كيف يعمل withDefaults وما هي مزالقها؟'
difficulty: 'intermediate'
tags: ['typescript', 'components']
summary: 'withDefaults يوفر قيمًا افتراضية لـ defineProps القائم على الأنواع. المزالق: القيم الافتراضية القابلة للتغيير (المصفوفات، الكائنات) يجب أن تستخدم دوال المصنع لتجنب المراجع المشتركة.'
---

`withDefaults` يوفر قيمًا افتراضية لـ `defineProps` القائم على الأنواع. المزلق الرئيسي: القيم الافتراضية القابلة للتغيير (المصفوفات، الكائنات) يجب أن تستخدم دوال المصنع، وإلا ستشارك جميع نسخ المكون نفس المرجع. Vue 3.5+ يقدم قيمًا افتراضية مفككة تتعامل مع هذا تلقائيًا.

## الاستخدام الأساسي

```vue
<script setup lang="ts">
interface Props {
  title?: string
  count?: number
  items?: string[]
}

const props = withDefaults(defineProps<Props>(), {
  title: 'بدون عنوان',
  count: 0,
  items: () => []
})
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
interface Props {
  title?: string
  count?: number
  items?: string[]
}
&#10;const props = withDefaults(defineProps<Props>(), {
  title: 'Untitled',
  count: 0,
  items: () => []
})
</script>" />

`withDefaults` ينطبق فقط على الخصائص الاختيارية (تلك التي بها `?`). الخصائص المطلوبة لا تحتاج قيمًا افتراضية.

## مشكلة القيمة الافتراضية القابلة للتغيير

المصفوفات والكائنات تُمرر بالمرجع. بدون دالة مصنع، كل نسخة من المكون تحصل على نفس الكائن:

```vue
<script setup lang="ts">
// خطأ: جميع النسخ تشارك نفس المصفوفة
const props = withDefaults(defineProps<{ tags?: string[] }>(), {
  tags: ['افتراضي']
})
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
// BUG: all instances share the same array
const props = withDefaults(defineProps<{ tags?: string[] }>(), {
  tags: ['default']
})
</script>" />

إذا غيرت نسخة مكون `tags`، كل نسخة أخرى ترى التغيير. هذا يسبب أخطاء مثل "اختيار صف في جدول يختاره في جميع الجداول."

## الحل: دوال المصنع

لف القيم الافتراضية القابلة للتغيير في دالة سهمية بحيث تحصل كل نسخة على نسخة جديدة:

```vue
<script setup lang="ts">
interface Props {
  title?: string
  disabled?: boolean
  items?: string[]
  config?: { theme: string; locale: string }
  selectedIds?: Set<string>
}

const props = withDefaults(defineProps<Props>(), {
  title: 'افتراضي', // بدائي — لا حاجة لمصنع
  disabled: false, // بدائي — لا حاجة لمصنع
  items: () => [], // مصفوفة — مصنع مطلوب
  config: () => ({
    // كائن — مصنع مطلوب
    theme: 'فاتح',
    locale: 'ar'
  }),
  selectedIds: () => new Set() // Set — مصنع مطلوب
})
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
interface Props {
  title?: string
  disabled?: boolean
  items?: string[]
  config?: { theme: string; locale: string }
  selectedIds?: Set<string>
}
&#10;const props = withDefaults(defineProps<Props>(), {
  title: 'Default', // primitive — no factory needed
  disabled: false, // primitive — no factory needed
  items: () => [], // array — factory required
  config: () => ({
    // object — factory required
    theme: 'light',
    locale: 'en'
  }),
  selectedIds: () => new Set() // Set — factory required
})
</script>" />

## متى تحتاج دالة مصنع

| النوع          | مصنع مطلوب | الصيغة الافتراضية     |
| ------------- | -------------- | ------------------ |
| `string`      | لا             | `'مرحبًا'`          |
| `number`      | لا             | `42`               |
| `boolean`     | لا             | `false`            |
| `null`        | لا             | `null`             |
| `Array`       | نعم            | `() => []`         |
| `Object`      | نعم            | `() => ({})`       |
| `Map` / `Set` | نعم            | `() => new Map()`  |
| `Date`        | نعم            | `() => new Date()` |

القاعدة: إذا كان `typeof value === 'object'`، استخدم مصنعًا.

## Vue 3.5+: القيم الافتراضية المفككة

Vue 3.5 قدم تفكيك الخصائص التفاعلية. تُكتب القيم الافتراضية باستخدام صيغة التفكيك القياسية في JavaScript، و Vue يتعامل مع عزل النسخ تلقائيًا:

```vue
<script setup lang="ts">
const {
  title = 'بدون عنوان',
  count = 0,
  items = ['افتراضي'],
  config = { theme: 'فاتح' }
} = defineProps<{
  title?: string
  count?: number
  items?: string[]
  config?: { theme: string }
}>()
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const {
  title = 'Untitled',
  count = 0,
  items = ['default'],
  config = { theme: 'light' }
} = defineProps<{
  title?: string
  count?: number
  items?: string[]
  config?: { theme: string }
}>()
</script>" />

لا `withDefaults`، ولا دوال مصنع. كل نسخة مكون تحصل على نسختها الخاصة. هذا هو النهج الموصى به في Vue 3.5+.

## withDefaults مقابل القيم الافتراضية المفككة

```vue
<!-- Vue 3.4 وما دون: withDefaults -->
<script setup lang="ts">
const props = withDefaults(
  defineProps<{
    items?: string[]
    label?: string
  }>(),
  {
    items: () => [],
    label: 'افتراضي'
  }
)
// الوصول: props.items, props.label
</script>

<!-- Vue 3.5+: القيم الافتراضية المفككة -->
<script setup lang="ts">
const { items = [], label = 'افتراضي' } = defineProps<{
  items?: string[]
  label?: string
}>()
// الوصول: items, label (مباشرة، بدون بادئة 'props.')
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const props = withDefaults(
  defineProps<{
    items?: string[]
    label?: string
  }>(),
  {
    items: () => [],
    label: 'Default'
  }
)
// access: props.items, props.label
</script>
&#10;<script setup lang=&quot;ts&quot;>
const { items = [], label = 'Default' } = defineProps<{
  items?: string[]
  label?: string
}>()
// access: items, label (directly, no 'props.' prefix)
</script>" />

كلا النهجين صحيحان. `withDefaults` يعطيك كائن `props` واحد. التفكيك يعطيك متغيرات فردية. في Vue 3.5+، التفكيك أبسط ويتجنب مشكلة دالة المصنع بالكامل.

انظر أيضًا: [كيف تعلن الخصائص مع TypeScript؟](/ar/q/props-with-typescript) · [ما هي قيود أنواع defineProps؟](/ar/q/defineprops-type-limitations)

## المراجع

- [قيم الخصائص الافتراضية](https://vuejs.org/api/sfc-script-setup.html#default-props-values-when-using-type-declaration) - وثائق Vue.js
- [تفكيك الخصائص التفاعلية](https://vuejs.org/guide/components/props.html#reactive-props-destructure) - وثائق Vue.js
