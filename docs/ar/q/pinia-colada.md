---
order: 102
title: 'ما هو Pinia Colada وكيف يتعامل مع الحالة غير المتزامنة؟'
difficulty: 'advanced'
tags: ['state-management', 'data-fetching', 'pinia']
summary: 'إجابة Vue لـ TanStack Query. يتعامل مع جلب البيانات والتخزين المؤقت والإبطال والتحديثات التفاؤلية وإلغاء التكرار فوق Pinia.'
---

Pinia Colada هو طبقة إدارة حالة غير متزامنة لـ Vue، من بناء Eduardo San Martin Morote (منشئ Pinia و Vue Router). يتعامل مع جلب البيانات والتخزين المؤقت والإبطال والتحديثات التفاؤلية وإلغاء التكرار. اعتبره إجابة Vue لـ TanStack Query (React Query)، لكنه مصمم حول تفاعل Vue ونظام Pinia البيئي.

## المشكلة التي يحلها

إدارة البيانات غير المتزامنة في Vue تعني عادة كتابة نفس الكود النمطي في كل مكون أو تركيبة: حالة التحميل، حالة الخطأ، التخزين المؤقت، إعادة الجلب، حالات السباق. Pinia Colada يجرّد كل ذلك.

بدون Pinia Colada:

```ts
const users = ref<User[]>([])
const isLoading = ref(false)
const error = ref<Error | null>(null)

async function fetchUsers() {
  isLoading.value = true
  error.value = null
  try {
    users.value = await fetch('/api/users').then((r) => r.json())
  } catch (e) {
    error.value = e as Error
  } finally {
    isLoading.value = false
  }
}

onMounted(fetchUsers)
```

مع Pinia Colada:

```ts
const {
  data: users,
  isLoading,
  error
} = useQuery({
  key: ['users'],
  query: () => fetch('/api/users').then((r) => r.json())
})
```

## التثبيت

```bash
npm install @pinia/colada
```

```ts
// main.ts
import { PiniaColada } from '@pinia/colada'

const app = createApp(App)
app.use(createPinia())
app.use(PiniaColada)
```

## الاستعلامات (قراءة البيانات)

`useQuery` يجلب ويخزن ويبقي البيانات حديثة:

```ts
import { useQuery } from '@pinia/colada'

const { data, isLoading, error, refresh } = useQuery({
  key: ['users'],
  query: () => fetch('/api/users').then((r) => r.json())
})
```

`key` يُحدد إدخال التخزين المؤقت. نفس المفتاح في مكونات مختلفة يشارك نفس البيانات ويتجنب الطلبات المكررة.

### استعلامات ذات معاملات

```ts
const props = defineProps<{ userId: string }>()

const { data: user } = useQuery({
  key: () => ['users', props.userId],
  query: () => fetch(`/api/users/${props.userId}`).then((r) => r.json())
})
```

عندما يتغير `props.userId`، Pinia Colada يجلب المستخدم الجديد ويخزن كل نتيجة بشكل منفصل.

### استخدم القديم وأعد التحقق

افتراضيًا، البيانات المخزنة تُعاد فورًا (قديمة) بينما يعمل طلب جديد في الخلفية. هذا يعطي المستخدمين واجهة فورية مع تحديثات تلقائية.

```ts
const { data } = useQuery({
  key: ['posts'],
  query: fetchPosts,
  staleTime: 60_000 // البيانات تبقى حديثة لمدة 60 ثانية، لا إعادة جلب
})
```

## الطفرات (كتابة البيانات)

`useMutation` يتعامل مع عمليات الإنشاء والتحديث والحذف:

```ts
import { useMutation, useQueryCache } from '@pinia/colada'

const queryCache = useQueryCache()

const { mutate, isLoading } = useMutation({
  mutation: (newUser: CreateUserDTO) =>
    fetch('/api/users', {
      method: 'POST',
      body: JSON.stringify(newUser)
    }).then((r) => r.json()),
  onSettled: () => {
    queryCache.invalidateQueries({ key: ['users'] })
  }
})
```

بعد أن تستقر الطفرة (نجاح أو خطأ)، `invalidateQueries` يعلن أن قائمة المستخدمين المخزنة قديمة، مما يtrigger إعادة جلب في أي مكون يستخدم ذلك الاستعلام.

## إبطال التخزين المؤقت

```ts
const queryCache = useQueryCache()

// إبطال استعلام واحد
queryCache.invalidateQueries({ key: ['users'] })

// إبطال جميع الاستعلامات التي تبدأ بـ 'users'
queryCache.invalidateQueries({ key: ['users'], exact: false })

// تعيين البيانات مباشرة (بدون إعادة جلب)
queryCache.setQueryData(['users', '1'], updatedUser)
```

## التحديثات التفاؤلية

حدّث واجهة المستخدم قبل أن يستجيب الخادم، ثم تراجع عند الخطأ:

```ts
const { mutate } = useMutation({
  mutation: (todo: Todo) =>
    fetch(`/api/todos/${todo.id}`, {
      method: 'PATCH',
      body: JSON.stringify({ done: !todo.done })
    }).then((r) => r.json()),
  onMutate: (todo) => {
    const previous = queryCache.getQueryData<Todo[]>(['todos'])
    queryCache.setQueryData(['todos'], (old) =>
      old?.map((t) => (t.id === todo.id ? { ...t, done: !t.done } : t))
    )
    return { previous }
  },
  onError: (error, todo, context) => {
    queryCache.setQueryData(['todos'], context.previous)
  }
})
```

## Pinia Colada مقابل TanStack Query مقابل التركيبات الخام

|                 | Pinia Colada                                      | TanStack Vue Query                      | تركيبات خام                |
| --------------- | ------------------------------------------------- | --------------------------------------- | ------------------------------ |
| أصلي لـ Vue      | نعم (مبني على Pinia)                              | محوّل من React core                 | نعم                            |
| تخزين مؤقت + إلغاء تكرار | مدمج                                          | مدمج                                | يدوي                         |
| أدوات المطورين        | أدوات مطوري Pinia                                    | أدوات مطوري مخصصة                      | لا شيء                           |
| SSR (Nuxt)      | مدعوم                                         | مدعوم                               | يدوي                         |
| حجم الحزمة     | صغير                                             | أكبر                                      | صفر                           |
| الأفضل لـ        | مشاريع Vue/Pinia تريد حالة غير متزامنة متكاملة | فرق معتادة على TanStack من React | تطبيقات بسيطة مع استدعاءات API قليلة |

انظر أيضًا: [كيف تعمل Pinia؟](/ar/q/how-pinia-works) · [ما هي إضافات Pinia؟](/ar/q/pinia-plugins) · [كيف تبني تركيبة لجلب البيانات؟](/ar/q/composable-data-fetching)

## المراجع

- [Pinia Colada](https://pinia-colada.esm.dev/) - وثائق Pinia Colada
- [Pinia](https://pinia.vuejs.org/) - وثائق Pinia
- [التركيبات](https://vuejs.org/guide/reusability/composables.html) - وثائق Vue.js
