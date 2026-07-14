---
order: 54
title: 'ما هو script setup؟'
difficulty: 'beginner'
tags: ['composition-api', 'v-model']
summary: '<script setup> هي الطريقة الموصى بها لكتابة Composition API. تزيل النمط المتكرر: لا export default، لا دالة setup()، لا عبارة return.'
---

[`<script setup>`](https://vuejs.org/api/sfc-script-setup.html) هي الطريقة الموصى بها لكتابة مكونات Vue باستخدام Composition API. تزيل النمط المتكرر الذي كان عليك كتابته يدويًا، لذا تقضي وقتًا أقل في التوصيل وأكثر في المنطق الفعلي.

## قبل وبعد

بدون `<script setup>`، يتطلب مكون Composition API `export default` ودالة `setup()` وعبارة `return` صريحة تسرد كل ما يحتاجه القالب:

```vue
<!-- بدون <script setup> — الكثير من النمط المتكرر -->
<script lang="ts">
import { defineComponent, ref, computed } from 'vue'

export default defineComponent({
  props: {
    initialCount: { type: Number, default: 0 }
  },
  emits: ['update'],
  setup(props, { emit }) {
    const count = ref(props.initialCount)
    const doubled = computed(() => count.value * 2)

    function increment() {
      count.value++
      emit('update', count.value)
    }

    return { count, doubled, increment }
  }
})
</script>
```

<PlaygroundLink code="<script lang=&quot;ts&quot;>
import { defineComponent, ref, computed } from 'vue'
&#10;export default defineComponent({
  props: {
    initialCount: { type: Number, default: 0 }
  },
  emits: ['update'],
  setup(props, { emit }) {
    const count = ref(props.initialCount)
    const doubled = computed(() => count.value * 2)
&#10;    function increment() {
      count.value++
      emit('update', count.value)
    }
&#10;    return { count, doubled, increment }
  }
})
</script>" />

مع `<script setup>`، كل ذلك يختفي. كل متغير ودالة واستيراد على المستوى العلوي متاح تلقائيًا في القالب:

```vue
<!-- مع <script setup> — نفس النتيجة، نصف الكود -->
<script setup lang="ts">
import { ref, computed } from 'vue'

const props = defineProps<{ initialCount?: number }>()
const emit = defineEmits<{ update: [value: number] }>()

const count = ref(props.initialCount ?? 0)
const doubled = computed(() => count.value * 2)

function increment() {
  count.value++
  emit('update', count.value)
}
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
import { ref, computed } from 'vue'
&#10;const props = defineProps<{ initialCount?: number }>()
const emit = defineEmits<{ update: [value: number] }>()
&#10;const count = ref(props.initialCount ?? 0)
const doubled = computed(() => count.value * 2)
&#10;function increment() {
  count.value++
  emit('update', count.value)
}
</script>" />

لا `export default`. لا دالة `setup()`. لا عبارة `return`. كل شيء مصرح به على المستوى العلوي مكشوف للقالب تلقائيًا.

## Macros المترجم

`<script setup>` يقدم [macros المترجم](/ar/q/compiler-macros)، دوال خاصة يعالجها مترجم Vue في وقت البناء. لا تحتاج لاستيرادها:

- **`defineProps`**: يعلن عن props مع استنتاج نوع TypeScript كامل
- **`defineEmits`**: يعلن عن الأحداث التي يمكن للمكون إصدارها
- **`defineModel`**: يعلن عن prop للربط ثنائي الاتجاه (v-model)
- **`defineExpose`**: يكشف القيم صراحة لمراجع قالب الأب

```vue
<script setup lang="ts">
const props = defineProps<{ title: string }>()
const emit = defineEmits<{ close: [] }>()
const model = defineModel<string>()

defineExpose({
  reset() {
    /* ... */
  }
})
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const props = defineProps<{ title: string }>()
const emit = defineEmits<{ close: [] }>()
const model = defineModel<string>()
&#10;defineExpose({
  reset() {
    /* ... */
  }
})
</script>" />

## متى لا تزال بحاجة إلى `<script>` عادي

أحيانًا تحتاج كلاً من `<script setup>` وكتلة `<script>` عادية في نفس المكون. على سبيل المثال، لتعيين `inheritAttrs: false` أو لتصديرات مسماة:

```vue
<script lang="ts">
export default { inheritAttrs: false }
</script>

<script setup lang="ts">
const attrs = useAttrs()
</script>
```

<PlaygroundLink code="<script lang=&quot;ts&quot;>
export default { inheritAttrs: false }
</script>
&#10;<script setup lang=&quot;ts&quot;>
const attrs = useAttrs()
</script>" />

هذا نادر. للغالبية العظمى من المكونات، `<script setup>` وحده هو كل ما تحتاجه.

انظر أيضًا: [ما هي جميع macros المترجم في Vue؟](/ar/q/compiler-macros) · [ما هو Composition API وكيف يختلف عن Options API؟](/ar/q/composition-api-vs-options-api)

## المراجع

- [\<script setup\>](https://vuejs.org/api/sfc-script-setup.html) - وثائق Vue.js
- [أسئلة شائعة عن Composition API](https://vuejs.org/guide/extras/composition-api-faq.html) - وثائق Vue.js
- [مواصفات صيغة SFC](https://vuejs.org/api/sfc-spec.html) - وثائق Vue.js
