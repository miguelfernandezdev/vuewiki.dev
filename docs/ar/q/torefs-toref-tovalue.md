---
order: 82
title: 'كيف تعمل toRefs و toRef و toValue؟'
difficulty: 'advanced'
tags: ['reactivity', 'vueuse', 'watchers']
summary: 'toRefs تحول كل خاصية تفاعلية إلى ref (تفكيك آمن). toRef تُنشئ ref واحد مرتبط بخاصية واحدة. toValue تفك غلاف refs/getters.'
---

هذه المرافق الثلاثة تحل مشكلة التحويل بين أنواع التفاعلية في Vue. هي الأكثر فائدة عند تفكيك الكائنات التفاعلية، كتابة composables تقبل مدخلات مرنة، أو الربط بين `reactive()` و `ref()`. اطلع على [toRefs](https://vuejs.org/api/reactivity-utilities.html#torefs)، [toRef](https://vuejs.org/api/reactivity-utilities.html#toref)، و [unref](https://vuejs.org/api/reactivity-utilities.html#unref) في التوثيق.

## toRefs: فكّك reactive دون فقدان التفاعلية

كائنات `reactive()` تفقد التفاعلية عند تفكيكها. `toRefs` تحول كل خاصية إلى ref فردي يبقى متصلاً بالمصدر:

```ts
import { reactive, toRefs } from 'vue'

const state = reactive({ count: 0, name: 'Ana' })

// Wrong: loses reactivity
const { count, name } = state
count++ // doesn't update state.count

// Right: each property becomes a ref
const { count, name } = toRefs(state)
count.value++ // updates state.count
```

هذا أساسي عند إعادة حالة تفاعلية من composables، حتى يتمكن المستهلكون من التفكيك:

```ts
function useCounter() {
  const state = reactive({ count: 0, doubled: computed(() => state.count * 2) })

  function increment() {
    state.count++
  }

  return { ...toRefs(state), increment }
}

// Consumer can destructure safely
const { count, doubled, increment } = useCounter()
```

## toRef: ref لخاصية واحدة

`toRef` يُنشئ ref لخاصية واحدة من كائن تفاعلي. على عكس `toRefs`، يعمل حتى لو كانت الخاصية غير موجودة بعد:

```ts
import { reactive, toRef } from 'vue'

const state = reactive({ count: 0 })

const countRef = toRef(state, 'count')
countRef.value++ // updates state.count

// Works with props too
const props = defineProps<{ name: string }>()
const nameRef = toRef(props, 'name')
```

منذ Vue 3.3، `toRef` يقبل أيضاً دالة getter:

```ts
const countRef = toRef(() => state.count)
// Read-only ref that tracks the getter
```

## toValue: تطبيع أي مدخل تفاعلي (Vue 3.3+)

`toValue` يفك غلاف refs، يستدعي دوال getter، ويُمرر القيم العادية. صُمم للـ composables التي تقبل مدخلات مرنة:

```ts
import { toValue } from 'vue'

toValue(ref(1)) // 1
toValue(() => 2) // 2
toValue(3) // 3
```

حالة الاستخدام الرئيسية هي composables التي تقبل ref أو getter أو قيمة عادية:

```ts
import { toValue, watchEffect } from 'vue'
import type { MaybeRefOrGetter } from 'vue'

function useTitle(title: MaybeRefOrGetter<string>) {
  watchEffect(() => {
    document.title = toValue(title)
  })
}

// All three work:
useTitle('Static title')
useTitle(titleRef)
useTitle(() => `${page.value} - My App`)
```

## مرجع سريع

| الأداة | المُدخل | المُخرج | حالة الاستخدام |
| ------------------- | --------------------------- | --------------- | ------------------------------------- |
| `toRefs(obj)` | كائن `reactive` | كائن من refs | التفكيك دون فقدان التفاعلية |
| `toRef(obj, 'key')` | كائن `reactive` + مفتاح | ref واحد | خاصية واحدة كـ ref |
| `toRef(() => val)` | دالة Getter | ref للقراءة فقط | لف getter كـ ref (3.3+) |
| `toValue(input)` | Ref أو getter أو قيمة عادية | قيمة مفكوكة | تطبيع مدخلات composable المرنة |

## نمط شائع: composable مع MaybeRefOrGetter

```ts
import { toValue, watch } from 'vue'
import type { MaybeRefOrGetter } from 'vue'

function useFetch(url: MaybeRefOrGetter<string>) {
  const data = ref(null)
  const error = ref(null)

  async function fetchData() {
    try {
      const response = await fetch(toValue(url))
      data.value = await response.json()
    } catch (e) {
      error.value = e
    }
  }

  watch(() => toValue(url), fetchData, { immediate: true })

  return { data, error }
}

// Works with all input types:
useFetch('/api/users')
useFetch(urlRef)
useFetch(() => `/api/users/${id.value}`)
```

انظر أيضاً: [لماذا أفقد التفاعلية عند تفكيك كائن reactive؟](/ar/q/reactive-destructuring-gotcha) · [ما الفرق بين ref و reactive؟](/ar/q/ref-vs-reactive)

## المراجع

- [toRefs() - توثيق Vue](https://vuejs.org/api/reactivity-utilities.html#torefs)
- [toRef() - توثيق Vue](https://vuejs.org/api/reactivity-utilities.html#toref)
- [دليل Composables - توثيق Vue](https://vuejs.org/guide/reusability/composables.html)
