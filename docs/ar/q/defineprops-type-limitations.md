---
order: 113
title: 'ما هي قيود defineProps المعتمدة على الأنواع؟'
difficulty: 'advanced'
tags: ['typescript', 'components']
summary: 'مترجم Vue يحل الأنواع بشكل ثابت. الأنواع الشرطية، الأنواع المعينة العميقة، والأنواع العامة الشاملة تفشل. قم بتسطيح الأنواع المعقدة في واجهات صريحة.'
---

`defineProps<T>()` المعتمد على الأنواع يعمل مع الواجهات المستوردة وأسماء الأنواع المستعارة منذ Vue 3.3، لكن بعض أنماط TypeScript المعقدة تفشل في وقت الترجمة لأن مترجم Vue يحل الأنواع بشكل ثابت، وليس من خلال نظام TypeScript الكامل.

## ما يعمل

الواجهات البسيطة، أسماء الأنواع المستعارة، الاتحادات الحرفية، والعامة (generics):

```ts
// types/props.ts
export interface User {
  id: number
  name: string
  email?: string
}

export type Status = 'pending' | 'active' | 'completed'
```

```vue
<script setup lang="ts">
import type { User, Status } from '@/types/props'

defineProps<{
  user: User
  status: Status
  items: string[]
}>()
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
import type { User, Status } from '@/types/props'
&#10;defineProps<{
  user: User
  status: Status
  items: string[]
}>()
</script>" />

استخدام واجهة مستوردة مباشرة كنوع props يعمل أيضًا:

```vue
<script setup lang="ts">
import type { User } from '@/types/props'

defineProps<User>()
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
import type { User } from '@/types/props'
&#10;defineProps<User>()
</script>" />

## ما لا يعمل

### الأنواع الشرطية كشكل props بالكامل

```ts
export type InputProps<T> = T extends string
  ? { value: string; onChange: (v: string) => void }
  : { value: number; onChange: (v: number) => void }
```

```vue
<script setup lang="ts">
// ERROR: Vue لا يمكنه حل الأنواع الشرطية لكائن props
defineProps<InputProps<string>>()
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
// ERROR: Vue can't resolve conditional types for the props object
defineProps<InputProps<string>>()
</script>" />

**الحل:** حل النوع يدويًا:

```vue
<script setup lang="ts">
interface StringInputProps {
  value: string
  onChange: (v: string) => void
}

defineProps<StringInputProps>()
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
interface StringInputProps {
  value: string
  onChange: (v: string) => void
}
&#10;defineProps<StringInputProps>()
</script>" />

### الأنواع المعينة المعقدة

```ts
export type DeepReadonly<T> = {
  readonly [P in keyof T]: T[P] extends object ? DeepReadonly<T[P]> : T[P]
}
```

```vue
<script setup lang="ts">
// قد يفشل أو ينتج تعريفات وقت تشغيل غير صحيحة
defineProps<DeepReadonly<User>>()
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
// May fail or produce incorrect runtime declarations
defineProps<DeepReadonly<User>>()
</script>" />

**الحل:** قم بتسطيح النوع في واجهة صريحة:

```ts
export interface ReadonlyUser {
  readonly id: number
  readonly name: string
  readonly email?: string
}
```

### الأنواع العامة الشاملة (بدون export)

```ts
// global.d.ts
interface AppConfig {
  theme: string
  locale: string
}
```

```vue
<script setup lang="ts">
// ERROR: "مرجع نوع غير قابل للحل"
defineProps<{ config: AppConfig }>()
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
// ERROR: &quot;Unresolvable type reference&quot;
defineProps<{ config: AppConfig }>()
</script>" />

**الحل:** استخدم exports و imports صريحة بدلاً من التصريحات العامة:

```ts
// types/config.ts
export interface AppConfig {
  theme: string
  locale: string
}
```

### أنواع من node_modules (أحيانًا)

بعض الأنواع المعقدة من الحزم الخارجية قد تفشل إذا استخدمت Generics متقدمة أو أنواعًا شرطية داخليًا. الحل البديل هو نفسه: أنشئ واجهة محلية تقوم بتسطيح النوع الخارجي.

## القاعدة العامة

إذا كان مترجم Vue يستطيع حل النوع بشكل ثابت إلى مجموعة من أسماء الخصائص مع أنواع ملموسة، فإنه يعمل. إذا كان النوع يتطلب تقييمًا في وقت التشغيل، أو تفرعًا شرطيًا، أو حل نوع متكرر، فإنه يفشل.

**يعمل:** الواجهات، أسماء الأنواع المستعارة، الاتحادات الحرفية، `Pick`، `Omit`، `Partial`، `Required` (Vue 3.3+)، Generics بسيطة.

**يفشل:** الأنواع الشرطية (`T extends X ? A : B`)، الأنواع المعينة المتكررة بعمق، الأنواع العامة الشاملة، بعض الأنواع عبر الحزم.

## حل بديل باستخدام كتلة script مزدوجة

للحالات التي تحتاج فيها حساب نوع معقد، قم بحله في كتلة `<script>` عادية:

```vue
<script lang="ts">
import type { ComplexGeneric } from '@/types'

type Resolved = ComplexGeneric<'variant-a'>
</script>

<script setup lang="ts">
defineProps<Resolved>()
</script>
```

<PlaygroundLink code="<script lang=&quot;ts&quot;>
import type { ComplexGeneric } from '@/types'
&#10;type Resolved = ComplexGeneric<'variant-a'>
</script>
&#10;<script setup lang=&quot;ts&quot;>
defineProps<Resolved>()
</script>" />

كتلة script العادية لديها وصول كامل لـ TypeScript. النوع المُحلّ بعد ذلك يصبح بسيطًا بما يكفي لـ `<script setup>` لمعالجته.

## تاريخ الإصدارات

| إصدار Vue | ما هو مدعوم                              |
| --------- | ---------------------------------------- |
| 3.2       | الأنواع المضمنة فقط (بدون imports)       |
| 3.3       | الواجهات المستوردة، أسماء الأنواع المستعارة، التعدادات |
| 3.4+      | دعم أفضل لـ `Pick`، `Omit`، Generics عبر الملفات |

انظر أيضًا: [كيف تعلن عن props باستخدام TypeScript؟](/ar/q/props-with-typescript) · [كيف تعمل المكونات العامة؟](/ar/q/generic-components) · [ما هي محاذير withDefaults؟](/ar/q/withdefaults-gotchas)

## المراجع

- [كتابة أنواع Props للمكونات](https://vuejs.org/guide/typescript/composition-api.html#typing-component-props) - وثائق Vue.js
- [defineProps()](https://vuejs.org/api/sfc-script-setup.html#defineprops-defineemits) - وثائق Vue.js
