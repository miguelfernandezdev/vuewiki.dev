---
order: 87
title: 'كيف تنفذ التحديثات التفاؤلية في Vue؟'
difficulty: 'advanced'
tags: ['reactivity', 'performance', 'pinia']
summary: 'حدّث واجهة المستخدم فورًا، التقط لقطة للحالة السابقة باستخدام toRaw، أرسل الطلب، وتراجع عند الفشل.'
---

التحديثات التفاؤلية تغير واجهة المستخدم فورًا قبل أن يؤكد الخادم الإجراء. إذا نجح طلب الخادم، لا يتغير شيء بصريًا. إذا فشل، تتراجع إلى الحالة السابقة. يعتمد النمط على [ref](https://vuejs.org/api/reactivity-core.html#ref) و [toRaw](https://vuejs.org/api/reactivity-advanced.html#toraw) لأخذ لقطة واستعادة الحالة. هذا يجعل التطبيق يبدو فوريًا لأن المستخدم لا ينتظر رحلة الشبكة ذهابًا وإيابًا.

## النمط الأساسي

1. احفظ الحالة الحالية (لقطة)
2. طبق التغيير على واجهة المستخدم فورًا
3. أرسل الطلب إلى الخادم
4. إذا حدث خطأ، استعد اللقطة

<img src="/diagrams/en/optimistic-updates.svg" alt="مخطط تدفق يوضح نمط التحديث التفاؤلي: لقطة، تطبيق تغيير واجهة المستخدم، إرسال طلب، نجاح أو تراجع" style="max-width: 100%;" />

## مثال: تبديل مهمة

```vue
<script setup lang="ts">
interface Todo {
  id: string
  text: string
  done: boolean
}

const todos = ref<Todo[]>([])

async function toggleTodo(todo: Todo) {
  const previousValue = todo.done

  // تفاؤلي: تحديث فوري
  todo.done = !todo.done

  try {
    await $fetch(`/api/todos/${todo.id}`, {
      method: 'PATCH',
      body: { done: todo.done }
    })
  } catch {
    // تراجع عند الفشل
    todo.done = previousValue
  }
}
</script>

<template>
  <ul>
    <li v-for="todo in todos" :key="todo.id">
      <label>
        <input
          type="checkbox"
          :checked="todo.done"
          @change="toggleTodo(todo)"
        />
        {{ todo.text }}
      </label>
    </li>
  </ul>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
interface Todo {
  id: string
  text: string
  done: boolean
}
&#10;const todos = ref<Todo[]>([])
&#10;async function toggleTodo(todo: Todo) {
  const previousValue = todo.done
&#10;  // Optimistic: update immediately
  todo.done = !todo.done
&#10;  try {
    await $fetch(`/api/todos/${todo.id}`, {
      method: 'PATCH',
      body: { done: todo.done }
    })
  } catch {
    // Rollback on failure
    todo.done = previousValue
  }
}
</script>
&#10;<template>
  <ul>
    <li v-for=&quot;todo in todos&quot; :key=&quot;todo.id&quot;>
      <label>
        <input
          type=&quot;checkbox&quot;
          :checked=&quot;todo.done&quot;
          @change=&quot;toggleTodo(todo)&quot;
        />
        {{ todo.text }}
      </label>
    </li>
  </ul>
</template>" />

## مثال: الحذف من قائمة

الحذف أكثر تعقيدًا لأنك تحتاج إلى تذكر العنصر وموضعه:

```ts
async function deleteTodo(id: string) {
  const index = todos.value.findIndex((t) => t.id === id)
  if (index === -1) return

  const removed = todos.value[index]

  // تفاؤلي: إزالة فورية
  todos.value.splice(index, 1)

  try {
    await $fetch(`/api/todos/${id}`, { method: 'DELETE' })
  } catch {
    // تراجع: إعادة إدراج في الموضع الأصلي
    todos.value.splice(index, 0, removed)
  }
}
```

## مثال: الإضافة إلى قائمة

استخدم معرفًا مؤقتًا حتى يستجيب الخادم بالمعرف الحقيقي:

```ts
async function addTodo(text: string) {
  const tempId = `temp-${Date.now()}`
  const optimisticTodo: Todo = { id: tempId, text, done: false }

  // تفاؤلي: عرض فوري
  todos.value.push(optimisticTodo)

  try {
    const created = await $fetch('/api/todos', {
      method: 'POST',
      body: { text }
    })
    // استبدال المؤقت باستجابة الخادم الحقيقية
    const index = todos.value.findIndex((t) => t.id === tempId)
    if (index !== -1) todos.value[index] = created
  } catch {
    // تراجع: إزالة العنصر التفاؤلي
    todos.value = todos.value.filter((t) => t.id !== tempId)
  }
}
```

## تركيبة للإجراءات التفاؤلية

استخرج النمط في مساعد قابل لإعادة الاستخدام:

```ts
// composables/useOptimistic.ts
export function useOptimistic<T>(
  stateRef: Ref<T>,
  action: (optimisticValue: T) => Promise<void>
) {
  async function execute(optimisticValue: T) {
    const previous = structuredClone(toRaw(stateRef.value))
    stateRef.value = optimisticValue

    try {
      await action(optimisticValue)
    } catch {
      stateRef.value = previous
    }
  }

  return { execute }
}
```

```ts
const { execute: toggleOptimistic } = useOptimistic(todos, async (updated) => {
  await $fetch('/api/todos', { method: 'PUT', body: updated })
})

function toggleTodo(id: string) {
  const updated = todos.value.map((t) =>
    t.id === id ? { ...t, done: !t.done } : t
  )
  toggleOptimistic(updated)
}
```

## مع Pinia

```ts
// stores/todos.ts
export const useTodoStore = defineStore('todos', () => {
  const items = ref<Todo[]>([])

  async function toggle(id: string) {
    const todo = items.value.find((t) => t.id === id)
    if (!todo) return

    const previous = todo.done
    todo.done = !todo.done

    try {
      await $fetch(`/api/todos/${id}`, {
        method: 'PATCH',
        body: { done: todo.done }
      })
    } catch {
      todo.done = previous
    }
  }

  return { items, toggle }
})
```

## مع Pinia Colada / TanStack Query

هذه المكتبات لديها دعم مدمج للتحديثات التفاؤلية عبر `onMutate`:

```ts
const { mutate } = useMutation({
  mutation: (todo: Todo) =>
    $fetch(`/api/todos/${todo.id}`, {
      method: 'PATCH',
      body: { done: !todo.done }
    }),
  onMutate: (todo) => {
    const previous = queryCache.getQueryData<Todo[]>(['todos'])
    queryCache.setQueryData(['todos'], (old) =>
      old?.map((t) => (t.id === todo.id ? { ...t, done: !t.done } : t))
    )
    return { previous }
  },
  onError: (_err, _todo, context) => {
    queryCache.setQueryData(['todos'], context.previous)
  }
})
```

## متى تستخدم التحديثات التفاؤلية

| الإجراء               | تفاؤلي؟ | لماذا                                 |
| -------------------- | ----------- | ----------------------------------- |
| تبديل إعجاب/إشارة مرجعية | نعم         | ردود فعل سريعة، مخاطرة منخفضة             |
| حذف عنصر       | نعم         | لكن أظهر إشعار تراجع              |
| تعديل محتوى نص    | ربما       | خطر تعارض إذا حرر آخرون أيضًا |
| دفع/دفع     | لا          | يجب انتظار تأكيد الخادم   |
| رفع ملف          | لا          | لا يمكن تزييف النتيجة               |

القاعدة: استخدم التحديثات التفاؤلية عندما يكون الإجراء مرجحًا جدًا للنجاح وتجربة التراجع مقبولة.

انظر أيضًا: [كيف تجمع Vue تحديثات DOM؟](/ar/q/dom-update-batching) · [متى تستخدم markRaw و toRaw؟](/ar/q/markraw-toraw)

## المراجع

- [ref() - وثائق Vue](https://vuejs.org/api/reactivity-core.html#ref)
- [toRaw() - وثائق Vue](https://vuejs.org/api/reactivity-advanced.html#toraw)
- [Pinia Colada - إدارة الحالة غير المتزامنة](https://pinia-colada.esm.dev/)
