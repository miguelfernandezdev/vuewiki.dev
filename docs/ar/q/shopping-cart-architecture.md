---
order: 136
title: 'كيف تبني سلة تسوق باستخدام Vue؟'
difficulty: 'advanced'
tags: ['architecture', 'state-management', 'pinia']
summary: 'استخدم مخزن Pinia لحالة السلة المشتركة عبر الصفحات. الإجراءات تتعامل مع الإضافة/الإزالة/المسح، والمحسوبات تحسب الإجماليات. احفظ في localStorage عبر إضافة.'
---

سلة التسوق هي مشكلة إدارة حالة كلاسيكية. حالة السلة تحتاج للمشاركة عبر صفحات متعددة (قائمة المنتجات، درج السلة، الدفع)، والحفظ عبر تحديثات الصفحة، والتحديث من أماكن مختلفة. مخزن Pinia هو الخيار الطبيعي.

## مخزن السلة

```ts
// stores/cart.ts
interface CartItem {
  id: string
  name: string
  price: number
  image: string
  qty: number
}

export const useCartStore = defineStore('cart', () => {
  const items = ref<CartItem[]>([])

  const totalItems = computed(() =>
    items.value.reduce((sum, item) => sum + item.qty, 0)
  )

  const totalPrice = computed(() =>
    items.value.reduce((sum, item) => sum + item.price * item.qty, 0)
  )

  function addItem(product: Omit<CartItem, 'qty'>, qty = 1) {
    const existing = items.value.find((i) => i.id === product.id)
    if (existing) {
      existing.qty += qty
    } else {
      items.value.push({ ...product, qty })
    }
  }

  function removeItem(id: string) {
    items.value = items.value.filter((i) => i.id !== id)
  }

  function updateQty(id: string, qty: number) {
    const item = items.value.find((i) => i.id === id)
    if (!item) return
    if (qty <= 0) {
      removeItem(id)
    } else {
      item.qty = qty
    }
  }

  function clear() {
    items.value = []
  }

  return {
    items,
    totalItems,
    totalPrice,
    addItem,
    removeItem,
    updateQty,
    clear
  }
})
```

## قائمة المنتجات (إضافة إلى السلة)

```vue
<!-- components/ProductCard.vue -->
<script setup lang="ts">
const props = defineProps<{
  id: string
  name: string
  price: number
  image: string
}>()

const cart = useCartStore()

function addToCart() {
  cart.addItem({
    id: props.id,
    name: props.name,
    price: props.price,
    image: props.image
  })
}
</script>

<template>
  <div class="product-card">
    <img :src="image" :alt="name" />
    <h3>{{ name }}</h3>
    <p>{{ price.toFixed(2) }} €</p>
    <button @click="addToCart">Add to cart</button>
  </div>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const props = defineProps<{
  id: string
  name: string
  price: number
  image: string
}>()
&#10;const cart = useCartStore()
&#10;function addToCart() {
  cart.addItem({
    id: props.id,
    name: props.name,
    price: props.price,
    image: props.image
  })
}
</script>
&#10;<template>
  <div class=&quot;product-card&quot;>
    <img :src=&quot;image&quot; :alt=&quot;name&quot; />
    <h3>{{ name }}</h3>
    <p>{{ price.toFixed(2) }} €</p>
    <button @click=&quot;addToCart&quot;>Add to cart</button>
  </div>
</template>" />

## درج السلة (العرض والتحرير)

```vue
<!-- components/CartDrawer.vue -->
<script setup lang="ts">
const cart = useCartStore()
</script>

<template>
  <aside class="cart-drawer">
    <h2>Cart ({{ cart.totalItems }})</h2>

    <p v-if="!cart.items.length">Your cart is empty.</p>

    <div v-for="item in cart.items" :key="item.id" class="cart-item">
      <img :src="item.image" :alt="item.name" />
      <div>
        <p>{{ item.name }}</p>
        <p>{{ item.price.toFixed(2) }} € × {{ item.qty }}</p>
      </div>
      <div class="qty-controls">
        <button @click="cart.updateQty(item.id, item.qty - 1)">−</button>
        <span>{{ item.qty }}</span>
        <button @click="cart.updateQty(item.id, item.qty + 1)">+</button>
      </div>
      <button @click="cart.removeItem(item.id)">Remove</button>
    </div>

    <div v-if="cart.items.length" class="cart-total">
      <strong>Total: {{ cart.totalPrice.toFixed(2) }} €</strong>
      <NuxtLink to="/checkout">Checkout</NuxtLink>
    </div>
  </aside>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const cart = useCartStore()
</script>
&#10;<template>
  <aside class=&quot;cart-drawer&quot;>
    <h2>Cart ({{ cart.totalItems }})</h2>
&#10;    <p v-if=&quot;!cart.items.length&quot;>Your cart is empty.</p>
&#10;    <div v-for=&quot;item in cart.items&quot; :key=&quot;item.id&quot; class=&quot;cart-item&quot;>
      <img :src=&quot;item.image&quot; :alt=&quot;item.name&quot; />
      <div>
        <p>{{ item.name }}</p>
        <p>{{ item.price.toFixed(2) }} € × {{ item.qty }}</p>
      </div>
      <div class=&quot;qty-controls&quot;>
        <button @click=&quot;cart.updateQty(item.id, item.qty - 1)&quot;>−</button>
        <span>{{ item.qty }}</span>
        <button @click=&quot;cart.updateQty(item.id, item.qty + 1)&quot;>+</button>
      </div>
      <button @click=&quot;cart.removeItem(item.id)&quot;>Remove</button>
    </div>
&#10;    <div v-if=&quot;cart.items.length&quot; class=&quot;cart-total&quot;>
      <strong>Total: {{ cart.totalPrice.toFixed(2) }} €</strong>
      <NuxtLink to=&quot;/checkout&quot;>Checkout</NuxtLink>
    </div>
  </aside>
</template>" />

## الحفظ بإضافة Pinia

السلة تختفي عند تحديث الصفحة دون حفظ. استخدم `pinia-plugin-persistedstate` أو `$subscribe` بسيط:

```ts
// plugins/cart-persist.ts
const cart = useCartStore()

if (import.meta.client) {
  const saved = localStorage.getItem('cart')
  if (saved) {
    cart.$patch({ items: JSON.parse(saved) })
  }

  cart.$subscribe((_, state) => {
    localStorage.setItem('cart', JSON.stringify(state.items))
  })
}
```

أو مع الإضافة:

```bash
npm install pinia-plugin-persistedstate
```

```ts
// stores/cart.ts
export const useCartStore = defineStore(
  'cart',
  () => {
    // ... نفس ما سبق
  },
  {
    persist: true
  }
)
```

## شارة السلة في الرأس

```vue
<!-- components/CartBadge.vue -->
<script setup>
const cart = useCartStore()
</script>

<template>
  <button class="cart-icon">
    🛒
    <span v-if="cart.totalItems" class="badge">{{ cart.totalItems }}</span>
  </button>
</template>
```

<PlaygroundLink code="<script setup>
const cart = useCartStore()
</script>
&#10;<template>
  <button class=&quot;cart-icon&quot;>
    🛒
    <span v-if=&quot;cart.totalItems&quot; class=&quot;badge&quot;>{{ cart.totalItems }}</span>
  </button>
</template>" />

الشارة تتحدث تفاعليًا من أي صفحة لأن جميع المكونات تشارك نفس مثيل مخزن Pinia.

## تدفق الدفع

```vue
<!-- pages/checkout.vue -->
<script setup>
const cart = useCartStore()
const isSubmitting = ref(false)

async function placeOrder() {
  isSubmitting.value = true
  try {
    await $fetch('/api/orders', {
      method: 'POST',
      body: {
        items: cart.items.map((i) => ({ id: i.id, qty: i.qty }))
      }
    })
    cart.clear()
    navigateTo('/order-confirmation')
  } finally {
    isSubmitting.value = false
  }
}
</script>

<template>
  <div>
    <h1>Checkout</h1>
    <div v-for="item in cart.items" :key="item.id">
      {{ item.name }} × {{ item.qty }} —
      {{ (item.price * item.qty).toFixed(2) }} €
    </div>
    <p>
      <strong>Total: {{ cart.totalPrice.toFixed(2) }} €</strong>
    </p>
    <button :disabled="isSubmitting || !cart.items.length" @click="placeOrder">
      Place order
    </button>
  </div>
</template>
```

<PlaygroundLink code="<script setup>
const cart = useCartStore()
const isSubmitting = ref(false)
&#10;async function placeOrder() {
  isSubmitting.value = true
  try {
    await $fetch('/api/orders', {
      method: 'POST',
      body: {
        items: cart.items.map((i) => ({ id: i.id, qty: i.qty }))
      }
    })
    cart.clear()
    navigateTo('/order-confirmation')
  } finally {
    isSubmitting.value = false
  }
}
</script>
&#10;<template>
  <div>
    <h1>Checkout</h1>
    <div v-for=&quot;item in cart.items&quot; :key=&quot;item.id&quot;>
      {{ item.name }} × {{ item.qty }} —
      {{ (item.price * item.qty).toFixed(2) }} €
    </div>
    <p>
      <strong>Total: {{ cart.totalPrice.toFixed(2) }} €</strong>
    </p>
    <button :disabled=&quot;isSubmitting || !cart.items.length&quot; @click=&quot;placeOrder&quot;>
      Place order
    </button>
  </div>
</template>" />

## ملخص البنية

```
ProductCard → cart.addItem()
CartDrawer  → cart.items, cart.updateQty(), cart.removeItem()
CartBadge   → cart.totalItems
Checkout    → cart.items, cart.clear()
                    ↓
              مخزن Pinia (مصدر حقيقة واحد)
                    ↓
              localStorage (إضافة الحفظ)
```

انظر أيضًا: [كيف يعمل Pinia؟](/ar/q/how-pinia-works) · [ما هي إضافات Pinia؟](/ar/q/pinia-plugins) · [متى يجب أن تعيش الحالة في Pinia مقابل composable مقابل ref محلي؟](/ar/q/pinia-vs-composable-vs-local)

## المراجع

- [تعريف المخازن](https://pinia.vuejs.org/core-concepts/) - وثائق Pinia
- [pinia-plugin-persistedstate](https://prazdevs.github.io/pinia-plugin-persistedstate/) - وثائق إضافة الحالة المحفوظة
- [الخصائص المحسوبة](https://vuejs.org/guide/essentials/computed.html) - وثائق Vue.js
