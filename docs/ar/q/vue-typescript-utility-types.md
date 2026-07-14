---
order: 112
title: 'ما هي أنواع TypeScript المساعدة الرئيسية لـ Vue؟'
difficulty: 'advanced'
tags: ['typescript', 'watchers', 'provide-inject']
summary: 'الأنواع الرئيسية: PropType (خصائص وقت التشغيل)، ComponentPublicInstance (مراجع المكونات)، ExtractPropTypes، MaybeRef/MaybeRefOrGetter (مدخلات composable).'
---

Vue يصدر عدة أنواع مساعدة تساعدك في كتابة الخصائص، والمراجع، والمكونات، والأحداث بشكل صحيح. معرفتها توفر عليك كتابة أنواع عامة معقدة يدويًا وتمنحك دعم IDE أفضل.

## PropType

يفرض نوعًا محددًا على خاصية معلنة في وقت التشغيل. مطلوب فقط مع Options API أو تصريحات الخصائص في وقت التشغيل، وليس مع `defineProps` القائم على الأنواع:

```ts
import type { PropType } from 'vue'

interface User {
  id: number
  name: string
}

export default defineComponent({
  props: {
    user: {
      type: Object as PropType<User>,
      required: true
    },
    status: {
      type: String as PropType<'active' | 'inactive'>,
      default: 'active'
    }
  }
})
```

مع `<script setup>` والخصائص القائمة على الأنواع، لا تحتاج `PropType` على الإطلاق:

```ts
defineProps<{ user: User; status?: 'active' | 'inactive' }>()
```

## ExtractPropTypes / ExtractPublicPropTypes

استخراج أنواع الخصائص المحلولة من كائن خصائص وقت التشغيل. مفيد عندما تعرّف الخصائص خارج المكون (مثل تعريفات الخصائص المشتركة):

```ts
import type { ExtractPropTypes, ExtractPublicPropTypes } from 'vue'

const buttonProps = {
  size: { type: String as PropType<'sm' | 'md' | 'lg'>, default: 'md' },
  disabled: { type: Boolean, default: false }
} as const

// النوع الداخلي (ما يراه المكون — القيم الافتراضية محلولة)
type InternalProps = ExtractPropTypes<typeof buttonProps>
// { size: 'sm' | 'md' | 'lg'; disabled: boolean }

// النوع العام (ما يمرره المكون الأب — الخصائص الاختيارية تبقى اختيارية)
type PublicProps = ExtractPublicPropTypes<typeof buttonProps>
// { size?: 'sm' | 'md' | 'lg'; disabled?: boolean }
```

## ComponentPublicInstance

نوع نسخة المكون كما تُرى من الخارج (مراجع القالب):

```ts
import type { ComponentPublicInstance } from 'vue'

const compRef = ref<ComponentPublicInstance | null>(null)
```

لمكون محدد، استخدم `InstanceType`:

```ts
import MyForm from './MyForm.vue'

const formRef = ref<InstanceType<typeof MyForm> | null>(null)
```

`InstanceType<typeof Component>` يمنحك الوصول إلى ما يعرضه المكون عبر `defineExpose`.

## MaybeRef / MaybeRefOrGetter

شائع في معاملات composable. يقبل قيمة، أو ref، أو getter:

```ts
import type { MaybeRef, MaybeRefOrGetter } from 'vue'
import { toValue } from 'vue'

function useTitle(title: MaybeRefOrGetter<string>) {
  watchEffect(() => {
    document.title = toValue(title)
  })
}

// كلها صالحة:
useTitle('عنوان ثابت')
useTitle(ref('عنوان تفاعلي'))
useTitle(() => `صفحة ${page.value}`)
```

`MaybeRef<T>` يقبل `T | Ref<T>`. `MaybeRefOrGetter<T>` يقبل أيضًا `() => T`. استخدم `toValue()` لفك أي منها.

## Ref / ComputedRef / ShallowRef

أنواع صريحة للمراجع التفاعلية:

```ts
import type { Ref, ComputedRef, ShallowRef } from 'vue'

function useCounter(): { count: Ref<number>; doubled: ComputedRef<number> } {
  const count = ref(0)
  const doubled = computed(() => count.value * 2)
  return { count, doubled }
}
```

عادة لا تحتاج هذه لأن TypeScript يستنتجها. إنها مفيدة لأنواع الإرجاع الصريحة في composables أو معاملات الدوال.

## InjectionKey

provide/inject آمن من حيث النوع:

```ts
import type { InjectionKey } from 'vue'

interface AuthContext {
  user: Ref<User | null>
  login: (credentials: Credentials) => Promise<void>
}

export const AUTH_KEY: InjectionKey<AuthContext> = Symbol('auth')

// المزود
provide(AUTH_KEY, { user, login })

// المستهلك — مكتوب بالكامل، لا حاجة لتحويل النوع
const auth = inject(AUTH_KEY)!
```

## VNode

نوع عقدة DOM الافتراضية. مفيد عند العمل مع دوال العرض أو التلاعب بالفتحات:

```ts
import type { VNode } from 'vue'

function renderItems(items: string[]): VNode[] {
  return items.map((item) => h('li', item))
}
```

## مرجع سريع

| النوع                        | حالة الاستخدام                                             |
| --------------------------- | ---------------------------------------------------- |
| `PropType<T>`               | كتابة تصريح خاصية وقت التشغيل                      |
| `ExtractPropTypes<T>`       | الحصول على أنواع الخصائص المحلولة (داخلي، مع تطبيق القيم الافتراضية) |
| `ExtractPublicPropTypes<T>` | الحصول على أنواع الخصائص كما يراها المكون الأب                 |
| `InstanceType<typeof Comp>` | كتابة مرجع قالب لمكون ابن             |
| `ComponentPublicInstance`   | نوع مرجع مكون عام                           |
| `MaybeRef<T>`               | معامل composable يقبل `T` أو `Ref<T>`        |
| `MaybeRefOrGetter<T>`       | يقبل أيضًا `() => T`                               |
| `InjectionKey<T>`           | مفتاح provide/inject آمن من حيث النوع                         |
| `Ref<T>` / `ComputedRef<T>` | أنواع ref صريحة لتوقيعات الدوال           |
| `VNode`                     | عقدة DOM افتراضية (دوال العرض)                  |

انظر أيضًا: [كيف تعلن الخصائص مع TypeScript؟](/ar/q/props-with-typescript) · [ما هو DOM الافتراضي؟](/ar/q/virtual-dom) · [ما هو composable؟](/ar/q/what-is-a-composable)

## المراجع

- [TypeScript مع Composition API](https://vuejs.org/guide/typescript/composition-api.html) - وثائق Vue.js
- [الأنواع المساعدة](https://vuejs.org/api/utility-types.html) - وثائق Vue.js
- [TypeScript](https://vuejs.org/guide/typescript/overview.html) - وثائق Vue.js
