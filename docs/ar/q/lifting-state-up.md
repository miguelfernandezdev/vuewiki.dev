---
order: 23
title: 'ما هو رفع الحالة (lifting state up) ومتى يجب أن تفعله؟'
difficulty: 'beginner'
tags: ['components', 'architecture', 'pinia', 'provide-inject']
summary: 'انقل البيانات المشتركة إلى أقرب سلف مشترك. الأبناء يستقبلونها عبر props ويبلغون عن التغييرات عبر events. يتجنب الحالة المكررة وغير المتزامنة.'
---

رفع الحالة يعني نقل البيانات المشتركة من مكون طفل إلى أقرب سلف مشترك بحيث يمكن لعدة أبناء الوصول إلى نفس الحالة والبقاء متزامنين معها.

<img src="/diagrams/en/lifting-state-up.svg" alt="مخطط قبل/بعد: أشقاء مع حالة خاصة بهم تم إعادة هيكلتهم إلى أب يحمل حالة مشتركة مع props للأسفل و events للأعلى" style="max-width: 100%;" />

## المشكلة

مكونان شقيقان بحاجة للوصول إلى نفس البيانات، لكن كل منهما يدير نسخته الخاصة. يصبحان خارج التزامن.

```
App
├── TemperatureInput (مئوي)   ← لديه حالته الخاصة
└── TemperatureInput (فهرنهايت) ← لديه حالته الخاصة
```

كل إدخال يتتبع درجة الحرارة بشكل مستقل. الكتابة في أحدهما لا تحدث الآخر.

## الحل: رفع الحالة إلى المكون الأب

```vue
<!-- App.vue -->
<template>
  <TemperatureInput
    label="مئوي"
    :value="celsius"
    @update="celsius = $event"
  />
  <TemperatureInput
    label="فهرنهايت"
    :value="fahrenheit"
    @update="updateFromFahrenheit"
  />
</template>

<script setup>
import { ref, computed } from 'vue'

const celsius = ref(0)

const fahrenheit = computed(() => celsius.value * 9 / 5 + 32)

function updateFromFahrenheit(f: number) {
  celsius.value = (f - 32) * 5 / 9
}
</script>
```

<PlaygroundLink code="<template>
  <TemperatureInput
    label=&quot;Celsius&quot;
    :value=&quot;celsius&quot;
    @update=&quot;celsius = $event&quot;
  />
  <TemperatureInput
    label=&quot;Fahrenheit&quot;
    :value=&quot;fahrenheit&quot;
    @update=&quot;updateFromFahrenheit&quot;
  />
</template>
&#10;<script setup>
import { ref, computed } from 'vue'
&#10;const celsius = ref(0)
&#10;const fahrenheit = computed(() => celsius.value * 9 / 5 + 32)
&#10;function updateFromFahrenheit(f: number) {
  celsius.value = (f - 32) * 5 / 9
}
</script>" />

```vue
<!-- TemperatureInput.vue -->
<script setup>
defineProps<{ label: string; value: number }>()
const emit = defineEmits<{ update: [value: number] }>()
</script>

<template>
  <label>
    {{ label }}
    <input
      type="number"
      :value="value"
      @input="emit('update', Number(($event.target as HTMLInputElement).value))"
    />
  </label>
</template>
```

<PlaygroundLink code="<script setup>
defineProps<{ label: string; value: number }>()
const emit = defineEmits<{ update: [value: number] }>()
</script>
&#10;<template>
  <label>
    {{ label }}
    <input
      type=&quot;number&quot;
      :value=&quot;value&quot;
      @input=&quot;emit('update', Number(($event.target as HTMLInputElement).value))&quot;
    />
  </label>
</template>" />

الآن المكون الأب هو مصدر الحقيقة الوحيد. كلا الإدخالين يظهران دائمًا قيمًا متسقة.

## متى ترفع الحالة

| الموقف                          | الإجراء                            |
| ---------------------------------- | --------------------------------- |
| مكون واحد فقط يستخدم البيانات   | أبقها محلية                     |
| الأب والطفل يشاركان البيانات        | Props للأسفل، emit للأعلى               |
| الأشقاء بحاجة لنفس البيانات        | ارفع إلى أقرب أب مشترك |
| مكونات بعيدة عبر الشجرة | `provide`/`inject` أو Pinia       |

## عندما يصبح الرفع مؤلمًا

إذا كنت تمرر props عبر 3+ مستويات من المكونات التي لا تستخدم البيانات بنفسها ("prop drilling")، لم يعد رفع الحالة هو الأداة المناسبة. انتقل إلى:

- **`provide` / `inject`** لحالة مشتركة ضمن نطاق شجرة فرعية دون prop drilling.
- **Pinia** لحالة عامة أو عبر الميزات تحتاجها العديد من المكونات غير المرتبطة.

```
App                         App (مع provide)
├── Layout                  ├── Layout
│   ├── Sidebar             │   ├── Sidebar
│   │   └── UserMenu ← يحتاج user    │   │   └── UserMenu ← inject('user')
│   └── Main                │   └── Main
│       └── Header ← يحتاج user      │       └── Header ← inject('user')
```

القاعدة: ارفع الحالة إلى أقرب سلف مشترك يجعل تدفق البيانات بسيطًا وواضحًا. إذا كان ذلك السلف بعيدًا جدًا، استخدم آلية مشاركة مختلفة.

انظر أيضًا: [كيف يعمل provide/inject؟](/ar/q/provide-inject) · [ما الفرق بين props و state؟](/ar/q/props-vs-state) · [ما هو تدفق البيانات أحادي الاتجاه؟](/ar/q/flux-unidirectional-data-flow)

## المراجع

- [Props](https://vuejs.org/guide/components/props.html) - توثيق Vue.js
- [الأحداث](https://vuejs.org/guide/components/events.html) - توثيق Vue.js
- [Provide / Inject](https://vuejs.org/guide/components/provide-inject.html) - توثيق Vue.js
