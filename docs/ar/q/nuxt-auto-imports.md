---
order: 148
title: 'ما هو الاستيراد التلقائي (auto-imports) في Nuxt وكيف يعمل؟'
difficulty: 'beginner'
tags: ['nuxt', 'tooling', 'vueuse', 'watchers']
summary: 'Nuxt يستورد تلقائيًا Vue APIs و composables والأدوات والمكونات. لا تكتب أبدًا عبارات import لها.'
---

Nuxt يستورد تلقائيًا Vue APIs و Nuxt composables و composables الخاصة بك والأدوات والمكونات. لا تكتب أبدًا `import { ref } from 'vue'` أو `import { useFetch } from '#app'` في مشروع Nuxt. كل شيء متاح مباشرة.

## ما الذي يُستورد تلقائيًا

**Vue APIs** (ref, computed, watch, خطافات دورة الحياة، إلخ.):

```vue
<script setup>
const count = ref(0)
const doubled = computed(() => count.value * 2)

watch(count, (val) => console.log(val))

onMounted(() => console.log('جاهز'))
</script>
```

**Nuxt composables** (useFetch, useRoute, useState, useHead, إلخ.):

```vue
<script setup>
const route = useRoute()
const config = useRuntimeConfig()
const { data } = await useFetch('/api/posts')

useHead({ title: 'صفحتي' })
useSeoMeta({ description: 'وصف الصفحة' })
</script>
```

**Composables الخاصة بك** من `composables/`:

```ts
// composables/useAuth.ts
export function useAuth() {
  const user = useState<User | null>('user', () => null)
  const isLoggedIn = computed(() => !!user.value)
  return { user, isLoggedIn }
}
```

```vue
<script setup>
const { user, isLoggedIn } = useAuth() // لا حاجة للاستيراد
</script>
```

**أدواتك المساعدة** من `utils/`:

```ts
// utils/format.ts
export function formatDate(date: Date) {
  return date.toLocaleDateString()
}
```

```vue
<script setup>
const date = formatDate(new Date()) // لا حاجة للاستيراد
</script>
```

**المكونات** من `components/`:

```vue
<template>
  <!-- لا حاجة للاستيراد -->
  <AppHeader />
  <BaseButton>انقر</BaseButton>
</template>
```

## كيف تُسمى المكونات

هيكل الدليل يُحدد أسماء المكونات:

```
components/
├── AppHeader.vue          → <AppHeader />
├── base/
│   └── Button.vue         → <BaseButton />
└── form/
    ├── Input.vue          → <FormInput />
    └── Select.vue         → <FormSelect />
```

مسار المجلد يصبح البادئة. يمكنك تعطيل هذا باستخدام `pathPrefix: false` في الإعدادات.

## تحميل المكونات البطيء

أسبق أي مكون بـ `Lazy` وسيصبح مقسم الكود إلى جزء خاص به، يُحمل فقط عند عرضه:

```vue
<template>
  <LazyHeavyChart v-if="showChart" />
  <button @click="showChart = true">إظهار الرسم البياني</button>
</template>
```

لا تحتاج لإنشاء نسخة "Lazy" منفصلة. Nuxt يولد المتغير البطيء تلقائيًا لكل مكون.

## قواعد فحص الملفات

فقط الملفات ذات المستوى الأعلى في `composables/` و `utils/` تُفحص:

```
composables/
├── useAuth.ts         → مستورد تلقائيًا
├── useCounter.ts      → مستورد تلقائيًا
└── helpers/
    └── validate.ts    → غير مستورد تلقائيًا (متداخل)
```

لتضمين الملفات المتداخلة، إما أعد التصدير من ملف `index.ts` أو هيئ الفحص:

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  imports: {
    dirs: ['composables', 'composables/**']
  }
})
```

## الاستيراد التلقائي للخادم

`server/utils/` يعمل بنفس الطريقة لمسارات الخادم:

```ts
// server/utils/db.ts
export function getDb() {
  return createPool(process.env.DATABASE_URL)
}

// server/api/users.get.ts — لا حاجة للاستيراد
export default defineEventHandler(() => {
  const db = getDb()
  return db.query('SELECT * FROM users')
})
```

## استيراد مكتبات الطرف الثالث تلقائيًا

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  imports: {
    presets: [
      {
        from: '@vueuse/core',
        imports: ['useMouse', 'useWindowSize']
      },
      {
        from: 'date-fns',
        imports: ['format', 'parseISO']
      }
    ]
  }
})
```

## الاستيراد الصريح مع #imports

عندما تحتاج لأن تكون صريحًا (اختبارات، ملفات خارجية، وضوح)، استورد من `#imports`:

```ts
import { ref, useFetch, useRoute } from '#imports'
```

## تعطيل الاستيراد التلقائي

```ts
export default defineNuxtConfig({
  imports: {
    autoImport: false // تعطيل جميع الاستيرادات التلقائية
  }
})
```

بعد التعطيل، يجب استيراد كل شيء يدويًا، بما في ذلك Vue APIs.

انظر أيضًا: [ما هو هيكل دليل Nuxt؟](/ar/q/nuxt-directory-structure) · [كيف تعمل وحدات Nuxt؟](/ar/q/nuxt-modules) · [ما هو composable؟](/ar/q/what-is-a-composable)

## المراجع

- [الاستيراد التلقائي](https://nuxt.com/docs/guide/concepts/auto-imports) - توثيق Nuxt
- [دليل composables/](https://nuxt.com/docs/guide/directory-structure/composables) - توثيق Nuxt
- [unimport](https://github.com/unjs/unimport) - GitHub
