---
order: 58
title: 'ما هي جميع وحدات المترجم الماكرو في Vue؟'
difficulty: 'advanced'
tags: ['composition-api', 'typescript', 'v-model', 'slots']
summary: 'defineProps، defineEmits، defineExpose، defineModel، defineSlots، و defineOptions. تعمل في وقت الترجمة ولا تحتاج إلى استيرادات.'
---

وحدات المترجم الماكرو هي دوال خاصة تعمل فقط داخل [`<script setup>`](https://vuejs.org/api/sfc-script-setup.html). تُعالج في وقت الترجمة ولا تحتاج إلى استيرادها. Vue 3.5 يحتوي على ستة منها.

## defineProps

تُصرّح بالخصائص التي يقبلها المكون. تعيد كائنًا تفاعليًا.

```vue
<script setup lang="ts">
const props = defineProps<{
  title: string
  count?: number
}>()

// With defaults
const props = withDefaults(
  defineProps<{
    title: string
    items?: string[]
  }>(),
  {
    items: () => []
  }
)
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const props = defineProps<{
  title: string
  count?: number
}>()
&#10;// With defaults
const props = withDefaults(
  defineProps<{
    title: string
    items?: string[]
  }>(),
  {
    items: () => []
  }
)
</script>" />

## defineEmits

تُصرّح بالأحداث التي يمكن للمكون إصدارها. تعيد دالة emit مطبوعة.

```vue
<script setup lang="ts">
const emit = defineEmits<{
  submit: [data: FormData]
  cancel: []
}>()

emit('submit', formData)
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const emit = defineEmits<{
  submit: [data: FormData]
  cancel: []
}>()
&#10;emit('submit', formData)
</script>" />

## defineModel (Vue 3.4+)

تنشئ ربطًا ثنائي الاتجاه لـ `v-model`. تعيد ref يقرأ من prop ويصدر عند الكتابة.

```vue
<script setup lang="ts">
const name = defineModel<string>('name', { required: true })
const checked = defineModel<boolean>({ default: false })

// With custom modifiers
const [text, modifiers] = defineModel<string>({
  set(value) {
    return modifiers.trim ? value.trim() : value
  }
})
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const name = defineModel<string>('name', { required: true })
const checked = defineModel<boolean>({ default: false })
&#10;// With custom modifiers
const [text, modifiers] = defineModel<string>({
  set(value) {
    return modifiers.trim ? value.trim() : value
  }
})
</script>" />

## defineExpose

تتحكم فيما يعرضه المكون لمراجع القالب الأب. بدونها، مكونات `<script setup>` لا تعرض شيئًا.

```vue
<script setup>
import { ref } from 'vue'

const count = ref(0)
function reset() {
  count.value = 0
}

defineExpose({ count, reset })
</script>
```

<PlaygroundLink code="<script setup>
import { ref } from 'vue'
&#10;const count = ref(0)
function reset() {
  count.value = 0
}
&#10;defineExpose({ count, reset })
</script>" />

## defineOptions (Vue 3.3+)

تضبط خيارات المكون التي ليس لها ماكرو مكافئ، مثل `name` و `inheritAttrs`.

```vue
<script setup>
defineOptions({
  name: 'MyComponent',
  inheritAttrs: false
})
</script>
```

<PlaygroundLink code="<script setup>
defineOptions({
  name: 'MyComponent',
  inheritAttrs: false
})
</script>" />

قبل 3.3، كنت بحاجة إلى كتلة `<script>` منفصلة لهذه.

## defineSlots (Vue 3.3+)

تُصرّح بأنواع الفتحات لـ TypeScript. تعيد كائن الفتحات (نفس `useSlots()`).

```vue
<script setup lang="ts">
const slots = defineSlots<{
  default: (props: { item: User }) => any
  header: (props: { title: string }) => any
  empty: () => any
}>()
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const slots = defineSlots<{
  default: (props: { item: User }) => any
  header: (props: { title: string }) => any
  empty: () => any
}>()
</script>" />

هذا لا يغير سلوك وقت التشغيل. يوفر فقط فحص الأنواع لخصائص الفتحات في القالب وللمستهلكين الذين يستخدمون المكون.

## جدول الملخص

| الماكرو           | منذ   | الغرض                      | يُرجع               |
| --------------- | ----- | ---------------------------- | --------------------- |
| `defineProps`   | 3.0   | تعريف الخصائص                | كائن خصائص تفاعلي |
| `defineEmits`   | 3.0   | تعريف الأحداث               | دالة emit مطبوعة   |
| `defineModel`   | 3.4   | ربط v-model ثنائي الاتجاه      | ref قابل للكتابة          |
| `defineExpose`  | 3.0   | التحكم في الواجهة العامة للمراجع  | void                  |
| `defineOptions` | 3.3   | تعيين الاسم، inheritAttrs، إلخ. | void                  |
| `defineSlots`   | 3.3   | كتابة خصائص الفتحة              | كائن الفتحات          |

## القواعد التي تنطبق على جميع الماكرو

- تعمل فقط داخل `<script setup>`، وليس في `<script>` العادي أو ملفات `.ts`.
- لا تستوردها. يزيلها المترجم في وقت البناء.
- يجب استدعاؤها على المستوى الأعلى، وليس داخل دوال أو شروط.
- `defineProps` و `defineEmits` لا يمكن استخدامهما في نفس المكون مع نظائرهما في Options API (`props`، `emits`).

انظر أيضًا: [ما هو script setup؟](/ar/q/script-setup) · [ما هو defineExpose ومتى يكون مطلوبًا؟](/ar/q/define-expose)

## المراجع

- [defineProps / defineEmits](https://vuejs.org/api/sfc-script-setup.html#defineprops-defineemits) - Vue.js docs
- [defineExpose](https://vuejs.org/api/sfc-script-setup.html#defineexpose) - Vue.js docs
- [script setup](https://vuejs.org/api/sfc-script-setup.html) - Vue.js docs
