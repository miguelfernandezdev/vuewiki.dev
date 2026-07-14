---
order: 116
title: 'كيف تختبر مخزن Pinia؟'
difficulty: 'intermediate'
tags: ['testing', 'state-management', 'pinia', 'vitest']
summary: 'استدعِ setActivePinia(createPinia()) في beforeEach للعزل. ثم استدعِ دالة المخزن، نفّذ الإجراءات، واختبر ضد الحالة والمحسوبات.'
---

أنشئ نسخة Pinia جديدة في `beforeEach` باستخدام `setActivePinia(createPinia())`. هذا يعطي كل اختبار مخزناً معزولاً بحالة نظيفة. ثم استدعِ دالة composable للمخزن، تفاعل مع إجراءاته، واختبر ضد حالته ومحسوباته. للإجراءات غير المتزامنة التي تستدعي واجهات برمجة، قم بمحاكاة `fetch` أو `$fetch` باستخدام `vi.fn()`.

## المخزن قيد الاختبار

```ts
// stores/cart.ts
import { ref, computed } from 'vue'
import { defineStore } from 'pinia'

interface CartItem {
  id: number
  name: string
  price: number
}

export const useCartStore = defineStore('cart', () => {
  const items = ref<CartItem[]>([])

  const itemCount = computed(() => items.value.length)
  const total = computed(() =>
    items.value.reduce((sum, item) => sum + item.price, 0)
  )

  function addItem(item: CartItem) {
    items.value.push(item)
  }

  function removeItem(id: number) {
    items.value = items.value.filter((i) => i.id !== id)
  }

  async function checkout() {
    await fetch('/api/checkout', {
      method: 'POST',
      body: JSON.stringify(items.value)
    })
    items.value = []
  }

  return { items, itemCount, total, addItem, removeItem, checkout }
})
```

## الاختبارات الأساسية: الحالة، المحسوبات، الإجراءات

```ts
import { describe, it, expect, beforeEach } from 'vitest'
import { setActivePinia, createPinia } from 'pinia'
import { useCartStore } from './cart'

describe('useCartStore', () => {
  beforeEach(() => {
    setActivePinia(createPinia())
  })

  it('starts with an empty cart', () => {
    const store = useCartStore()
    expect(store.items).toEqual([])
    expect(store.itemCount).toBe(0)
    expect(store.total).toBe(0)
  })

  it('adds an item', () => {
    const store = useCartStore()
    store.addItem({ id: 1, name: 'Widget', price: 9.99 })

    expect(store.itemCount).toBe(1)
    expect(store.total).toBe(9.99)
    expect(store.items[0].name).toBe('Widget')
  })

  it('removes an item', () => {
    const store = useCartStore()
    store.addItem({ id: 1, name: 'Widget', price: 9.99 })
    store.addItem({ id: 2, name: 'Gadget', price: 19.99 })

    store.removeItem(1)

    expect(store.itemCount).toBe(1)
    expect(store.items[0].id).toBe(2)
    expect(store.total).toBe(19.99)
  })
})
```

`setActivePinia(createPinia())` في `beforeEach` يضمن أن كل اختبار يحصل على مخزن جديد. بدونها، تتسرب الحالة بين الاختبارات.

## اختبار الإجراءات غير المتزامنة مع fetch وهمي

```ts
import { describe, it, expect, beforeEach, vi } from 'vitest'
import { setActivePinia, createPinia } from 'pinia'
import { useCartStore } from './cart'

describe('useCartStore checkout', () => {
  beforeEach(() => {
    setActivePinia(createPinia())
    global.fetch = vi.fn(() =>
      Promise.resolve(new Response(null, { status: 200 }))
    )
  })

  it('sends items to the API and clears the cart', async () => {
    const store = useCartStore()
    store.addItem({ id: 1, name: 'Widget', price: 9.99 })

    await store.checkout()

    expect(fetch).toHaveBeenCalledWith('/api/checkout', {
      method: 'POST',
      body: JSON.stringify([{ id: 1, name: 'Widget', price: 9.99 }])
    })
    expect(store.items).toHaveLength(0)
    expect(store.total).toBe(0)
  })

  it('keeps items if the API call fails', async () => {
    global.fetch = vi.fn(() => Promise.reject(new Error('Network error')))
    const store = useCartStore()
    store.addItem({ id: 1, name: 'Widget', price: 9.99 })

    await expect(store.checkout()).rejects.toThrow('Network error')
    expect(store.items).toHaveLength(1)
  })
})
```

## اختبار المخازن التي تستخدم مخازن أخرى

مخازن Pinia يمكنها استيراد مخازن أخرى. لأن كل اختبار ينشئ Pinia جديداً، جميع المخازن في نفس الاختبار تشارك تلك النسخة:

```ts
// stores/order.ts
export const useOrderStore = defineStore('order', () => {
  const cart = useCartStore()

  async function placeOrder(address: string) {
    if (cart.itemCount === 0) throw new Error('Cart is empty')
    await $fetch('/api/orders', {
      method: 'POST',
      body: { items: cart.items, address }
    })
    cart.items = []
  }

  return { placeOrder }
})
```

```ts
describe('useOrderStore', () => {
  beforeEach(() => {
    setActivePinia(createPinia())
    global.fetch = vi.fn(() =>
      Promise.resolve(new Response(null, { status: 200 }))
    )
  })

  it('places an order with cart items', async () => {
    const cart = useCartStore()
    const order = useOrderStore()

    cart.addItem({ id: 1, name: 'Widget', price: 9.99 })
    await order.placeOrder('123 Main St')

    expect(fetch).toHaveBeenCalled()
    expect(cart.items).toHaveLength(0)
  })

  it('rejects when cart is empty', async () => {
    const order = useOrderStore()
    await expect(order.placeOrder('123 Main St')).rejects.toThrow(
      'Cart is empty'
    )
  })
})
```

كلا `useCartStore()` و `useOrderStore()` يستخدمان نفس نسخة Pinia التي أُنشئت في `beforeEach`، لذا يتفاعلان بشكل صحيح.

## الاختبار مع $subscribe و $onAction

Pinia يوفر خطافات لمراقبة نشاط المخزن:

```ts
it('notifies on action', () => {
  const store = useCartStore()
  const actions: string[] = []

  store.$onAction(({ name }) => {
    actions.push(name)
  })

  store.addItem({ id: 1, name: 'Widget', price: 9.99 })
  store.removeItem(1)

  expect(actions).toEqual(['addItem', 'removeItem'])
})

it('notifies on state change', () => {
  const store = useCartStore()
  const snapshots: number[] = []

  store.$subscribe((mutation, state) => {
    snapshots.push(state.items.length)
  })

  store.addItem({ id: 1, name: 'Widget', price: 9.99 })
  store.addItem({ id: 2, name: 'Gadget', price: 19.99 })

  expect(snapshots).toEqual([1, 2])
})
```

## قائمة التحقق

| الخطوة | السبب |
| ----------------------------------------------- | -------------------------------------------------------- |
| `setActivePinia(createPinia())` في `beforeEach` | عزل حالة المخزن بين الاختبارات |
| استدعاء إجراءات المخزن مباشرة | اختبر السلوك، وليس التنفيذ |
| محاكاة `fetch` / `$fetch` مع `vi.fn()` | التحكم في استجابات API بدون خادم |
| اختبر الحالة والمحسوبات معاً | المحسوبات تُحسب، تحقق من تفاعلها مع تغييرات الحالة |
| اختبر مسارات الخطأ | تحقق من أن المخزن يعالج فشل API بشكل صحيح |
| استعادة المحاكيات في `afterEach` إذا لزم الأمر | منع تسرب المحاكيات بين ملفات الاختبار |

انظر أيضاً: [كيف يعمل Pinia؟](/ar/q/how-pinia-works) · [كيف تختبر composable يستخدم fetch؟](/ar/q/testing-composable-fetch)

## المراجع

- [Testing Stores](https://pinia.vuejs.org/cookbook/testing.html) - توثيق Pinia
- [createTestingPinia](https://pinia.vuejs.org/cookbook/testing.html#Unit-testing-a-store) - توثيق Pinia
