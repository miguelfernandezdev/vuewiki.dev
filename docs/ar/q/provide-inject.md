---
order: 26
title: 'ما هو Provide/Inject؟'
difficulty: 'intermediate'
tags: ['components', 'composition-api', 'pinia', 'provide-inject']
summary: 'provide يرسل بيانات من المكون الأب إلى أي سليل دون تنقل الخصائص. inject يقرأها. يعمل عبر أي عمق من التداخل.'
---

عندما يحتاج مكون أب إلى تمرير بيانات إلى مكون ابن متداخل بعمق، يجب عادةً تمرير props عبر كل مكون في المنتصف، حتى لو كانت المكونات الوسيطة لا تستخدم البيانات. هذا يسمى "تنقل الخصائص"، ويجعل الكود الخاص بك هشًا وصعب الصيانة.

[`provide`](https://vuejs.org/api/composition-api-dependency-injection.html#provide) و [`inject`](https://vuejs.org/api/composition-api-dependency-injection.html#inject) يحلان هذا. المكون الأب يوفر بيانات، وأي سليل، بغض النظر عن مدى عمقه، يمكنه حقنها مباشرة دون أن يعرف أي مكون وسيط عنها.

## كيف يعمل

```vue
<!-- GrandParent.vue -->
<script setup lang="ts">
import { provide, ref } from 'vue'

const theme = ref('dark')
provide('theme', theme)
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
import { provide, ref } from 'vue'
&#10;const theme = ref('dark')
provide('theme', theme)
</script>" />

```vue
<!-- DeeplyNestedChild.vue (أي عمق تحت GrandParent) -->
<script setup lang="ts">
import { inject } from 'vue'

const theme = inject('theme') // 'dark' — لا props تمر عبر المكونات الوسيطة
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
import { inject } from 'vue'
&#10;const theme = inject('theme') // 'dark' — no props passed through middle components
</script>" />

القيمة المقدمة تفاعلية. عندما يتغير `theme` في المكون الأب، كل مكون حقنها يتم تحديثه تلقائيًا.

<img src="/diagrams/en/provide-inject.svg" alt="مخطط شجري يوضح provide/inject متجاوزًا المكونات الوسيطة" style="max-width: 100%;" />

## الحقن الآمن من حيث النوع مع InjectionKey

المفاتيح النصية تعمل لكنها لا تمنحك أمانًا من حيث النوع. استخدم `InjectionKey` للـ provide/inject بنوع آمن:

```ts
// keys.ts
import type { InjectionKey, Ref } from 'vue'

interface User {
  name: string
  role: string
}

export const UserKey: InjectionKey<Ref<User>> = Symbol('user')
```

```ts
// المزود
import { provide, ref } from 'vue'
import { UserKey } from '@/keys'

const user = ref<User>({ name: 'John', role: 'admin' })
provide(UserKey, user)
```

```ts
// المستهلك
import { inject } from 'vue'
import { UserKey } from '@/keys'

const user = inject(UserKey) // Ref<User> | undefined
const userWithDefault = inject(UserKey, ref({ name: 'Guest', role: 'viewer' })) // مع قيمة افتراضية
```

## متى تستخدمه (ومتى لا)

**حالات استخدام جيدة:**

- سمة أو لغة مشتركة عبر التطبيق بأكمله
- حالة المصادقة/المستخدم قابلة للوصول في أعماق الشجرة
- سياق جدول أو نموذج (`<Table>` يوفر تكوين الأعمدة، `<TableCell>` الابن يحقنه)
- ميزات شبيهة بالإضافات (مدير إشعارات، مدير نوافذ منبثقة)

**حالات استخدام سيئة:**

- تمرير البيانات بين الأشقاء. provide/inject هو من الأب إلى السليل فقط
- استبدال جميع الـ props بـ inject. يجعل المكونات أصعب في الاختبار والفهم لأن تبعياتها ضمنية
- حالة عامة تقرأها وتكتبها مكونات غير مرتبطة. استخدم [Pinia](https://pinia.vuejs.org/) بدلاً من ذلك

## Provide/Inject مقابل Props مقابل Pinia

|              | Props                     | Provide/Inject            | Pinia                         |
| ------------ | ------------------------- | ------------------------- | ----------------------------- |
| الاتجاه      | أب → ابن (مستوى واحد)     | سلف → أي سليل             | أي مكون → أي مكون             |
| صريح         | نعم (مرئي في القالب)      | لا (اعتماد ضمني)          | نوعًا ما (استيراد المخزن)     |
| تفاعلي       | نعم                       | نعم                       | نعم                           |
| الأفضل لـ    | بيانات أب-ابن مباشرة      | سياق على مستوى الشجرة الفرعية | حالة التطبيق العامة        |

انظر أيضًا: [ما هو getCurrentInstance() ولماذا يجب تجنبه؟](/ar/q/get-current-instance) · [ما هو composable؟](/ar/q/what-is-a-composable)

## المراجع

- [Provide / Inject](https://vuejs.org/guide/components/provide-inject.html) - وثائق Vue.js
- [provide()](https://vuejs.org/api/composition-api-dependency-injection.html#provide) - وثائق Vue.js
- [inject()](https://vuejs.org/api/composition-api-dependency-injection.html#inject) - وثائق Vue.js
