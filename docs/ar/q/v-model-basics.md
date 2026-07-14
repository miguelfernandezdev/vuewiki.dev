---
order: 17
title: 'ما هو v-model وكيف يختلف عن .sync في Vue 2؟'
difficulty: 'intermediate'
tags: ['directives', 'migration', 'v-model']
summary: 'v-model يُنشئ ربطاً ثنائي الاتجاه. على الإدخالات الأصلية: :value + @input. على المكونات: خاصية :modelValue + حدث @update:modelValue.'
---

[`v-model`](https://vuejs.org/guide/components/v-model.html) يُنشئ ربطاً ثنائي الاتجاه بين بيانات المكون الأصلي ومكون فرعي (أو عنصر نموذج). على العناصر الأصلية هو سكر نحوي لربط `:value` مع مستمع `@input`. على المكونات، يربط خاصية ويستمع لحدث تحديث.

<img src="/diagrams/en/v-model-basics.svg" alt="مخطط تدفق البيانات يظهر خاصية modelValue للأسفل وحدث التحديث للأعلى" style="max-width: 100%;" />

## v-model على العناصر الأصلية

```vue
<template>
  <!-- These two are equivalent -->
  <input v-model="text" />
  <input
    :value="text"
    @input="text = ($event.target as HTMLInputElement).value"
  />
</template>

<script setup>
import { ref } from 'vue'
const text = ref('')
</script>
```

<PlaygroundLink code="<template>
&#10;  <input v-model=&quot;text&quot; />
  <input
    :value=&quot;text&quot;
    @input=&quot;text = ($event.target as HTMLInputElement).value&quot;
  />
</template>
&#10;<script setup>
import { ref } from 'vue'
const text = ref('')
</script>" />

أنواع العناصر المختلفة تستخدم أزواج خاصية/حدث مختلفة تحت الغطاء:

| العنصر | الخاصية المربوطة | الحدث |
| ------------------------- | ---------- | -------- |
| `<input type="text">` | `value` | `input` |
| `<textarea>` | `value` | `input` |
| `<input type="checkbox">` | `checked` | `change` |
| `<input type="radio">` | `checked` | `change` |
| `<select>` | `value` | `change` |

## v-model على المكونات (Vue 3)

```vue
<!-- Parent -->
<CustomInput v-model="search" />

<!-- Equivalent to: -->
<CustomInput :modelValue="search" @update:modelValue="search = $event" />
```

<PlaygroundLink code="<CustomInput v-model=&quot;search&quot; />
&#10;<CustomInput :modelValue=&quot;search&quot; @update:modelValue=&quot;search = $event&quot; />" />

المكون يستقبل خاصية `modelValue` ويُرسل `update:modelValue`:

```vue
<!-- CustomInput.vue (Vue 3.4+ with defineModel) -->
<script setup>
const model = defineModel<string>()
</script>

<template>
  <input v-model="model" />
</template>
```

<PlaygroundLink code="<script setup>
const model = defineModel<string>()
</script>
&#10;<template>
  <input v-model=&quot;model&quot; />
</template>" />

## ما تغير من Vue 2

في Vue 2، `v-model` استخدم `value` + `input` وكان يمكن أن يكون لديك واحد فقط لكل مكون. لربط إضافي ثنائي الاتجاه، كنت تحتاج إلى معدّل `.sync` بأسماء خصائص مختلفة.

```vue
<!-- Vue 2 -->
<MyDialog v-model="isOpen" :title.sync="dialogTitle" />

<!-- Vue 2 internally: -->
<MyDialog
  :value="isOpen"
  @input="isOpen = $event"
  :title="dialogTitle"
  @update:title="dialogTitle = $event"
/>
```

<PlaygroundLink code="<MyDialog v-model=&quot;isOpen&quot; :title.sync=&quot;dialogTitle&quot; />
&#10;<MyDialog
  :value=&quot;isOpen&quot;
  @input=&quot;isOpen = $event&quot;
  :title=&quot;dialogTitle&quot;
  @update:title=&quot;dialogTitle = $event&quot;
/>" />

في Vue 3، أُزيل `.sync`. يدعم `v-model` الآن وسائط مسماة، لذا تحصل على روابط متعددة دون واجهة برمجة منفصلة:

```vue
<!-- Vue 3 -->
<MyDialog v-model="isOpen" v-model:title="dialogTitle" />

<!-- Vue 3 internally: -->
<MyDialog
  :modelValue="isOpen"
  @update:modelValue="isOpen = $event"
  :title="dialogTitle"
  @update:title="dialogTitle = $event"
/>
```

<PlaygroundLink code="<MyDialog v-model=&quot;isOpen&quot; v-model:title=&quot;dialogTitle&quot; />
&#10;<MyDialog
  :modelValue=&quot;isOpen&quot;
  @update:modelValue=&quot;isOpen = $event&quot;
  :title=&quot;dialogTitle&quot;
  @update:title=&quot;dialogTitle = $event&quot;
/>" />

## ملخص الترحيل

| Vue 2 | Vue 3 |
| -------------------------------------- | ---------------------------------- |
| `v-model` يربط خاصية `value` | `v-model` يربط خاصية `modelValue` |
| الحدث: `input` | الحدث: `update:modelValue` |
| `v-model` واحد لكل مكون | `v-model` متعدد بوسائط مسماة |
| `.sync` لروابط ثنائية الاتجاه إضافية | `v-model:propName` مسماة |
| خيار `model` لتخصيص الخاصية/الحدث | غير مطلوب، استخدم `v-model:name` |

## معدّلات v-model

المعدّلات المدمجة تعمل على العناصر الأصلية:

```vue
<input v-model.lazy="msg" />
<!-- sync on change, not input -->
<input v-model.number="age" />
<!-- cast to number -->
<input v-model.trim="name" />
<!-- trim whitespace -->
```

<PlaygroundLink code="<input v-model.lazy=&quot;msg&quot; />
&#10;<input v-model.number=&quot;age&quot; />
&#10;<input v-model.trim=&quot;name&quot; />" />

المكونات يمكنها تعريف معدّلات مخصصة باستخدام [`defineModel`](https://vuejs.org/api/sfc-script-setup.html#definemodel):

```vue
<script setup>
const [model, modifiers] =
  defineModel <
  string >
  {
    set(value) {
      if (modifiers.capitalize) {
        return value.charAt(0).toUpperCase() + value.slice(1)
      }
      return value
    }
  }
</script>
```

<PlaygroundLink code="<script setup>
const [model, modifiers] =
  defineModel <
  string >
  {
    set(value) {
      if (modifiers.capitalize) {
        return value.charAt(0).toUpperCase() + value.slice(1)
      }
      return value
    }
  }
</script>" />

```vue
<!-- Parent -->
<CustomInput v-model.capitalize="text" />
```

<PlaygroundLink code="<CustomInput v-model.capitalize=&quot;text&quot; />" />

انظر أيضاً: [استخدام روابط v-model متعددة](/ar/q/multiple-v-model) · [كيف يعمل v-model على المكونات المخصصة؟](/ar/q/v-model-custom-components) · [كيف تُنشئ معدّلات v-model مخصصة؟](/ar/q/custom-v-model-modifiers)

## المراجع

- [Component v-model](https://vuejs.org/guide/components/v-model.html) - توثيق Vue.js
- [defineModel](https://vuejs.org/api/sfc-script-setup.html#definemodel) - توثيق Vue.js
- [Form Input Bindings](https://vuejs.org/guide/essentials/forms.html) - توثيق Vue.js
