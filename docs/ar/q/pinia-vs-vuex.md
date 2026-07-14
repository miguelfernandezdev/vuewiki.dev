---
order: 96
title: 'ما هو Pinia وما الفرق بينه وبين Vuex؟'
difficulty: 'beginner'
tags: ['state-management', 'pinia', 'vuex']
summary: 'Pinia يحل محل Vuex: لا يوجد mutations، لا API قائم على السلاسل النصية، دعم كامل لـ TypeScript، معياري بطبيعته. Vuex في وضع الصيانة.'
---

[Pinia](https://pinia.vuejs.org/) هي مكتبة إدارة الحالة الرسمية لـ Vue 3. لقد حلت محل [Vuex](/ar/q/how-vuex-works). أنشأ فريق Vue هذا لأن تصميم Vuex (mutations، API قائم على السلاسل النصية، وحدات معقدة) لم يتوافق جيدًا مع TypeScript و Composition API.

## لماذا حل Pinia محل Vuex

لدى Vuex ثلاث نقاط ضعف يزيلها Pinia:

**1. تمت إزالة Mutations.** في Vuex، لا يمكنك تغيير الحالة مباشرة. يجب كتابة mutation (متزامنة) وإرسالها بالاسم. يتيح Pinia للإجراءات تغيير الحالة مباشرة، لأن نظام التفاعلية في Vue 3 يتتبع التغييرات تلقائيًا عبر DevTools دون الحاجة إلى طبقة mutation منفصلة.

**2. استنتاج TypeScript كامل.** يعتمد Vuex على مفاتيح نصية (`commit('SET_USER')`، `dispatch('fetchUser')`، `getters.userName`). أي خطأ إملائي في أي من هذه السلاسل هو خطأ وقت تشغيل، وليس خطأ ترجمة. مخازن Pinia هي كائنات عادية؛ IDE الخاص بك يعرف كل خاصية وطريقة.

**3. لا وحدات أو نطاقات أسماء.** لدى Vuex مخزن عام واحد، مقسم إلى وحدات ذات نطاق أسماء (`store.commit('cart/ADD_ITEM')`). مخازن Pinia مستقلة، كل منها هو `defineStore()` خاص به، يتم استيراده مباشرة حيثما دعت الحاجة.

## مقارنة جنبًا إلى جنب

```ts
// Vuex: mutations مطلوبة، قائمة على السلاسل النصية
store.commit('SET_COUNT', 5)
store.dispatch('fetchUsers')
store.getters.activeUsers

// Pinia: مباشر، آمن من حيث النوع
counterStore.count = 5
await userStore.fetchUsers()
userStore.activeUsers
```

## تعريف مخزن Pinia

```ts
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

export const useCartStore = defineStore('cart', () => {
  const items = ref<CartItem[]>([])

  const total = computed(() =>
    items.value.reduce((sum, item) => sum + item.price, 0)
  )

  function addItem(item: CartItem) {
    items.value.push(item)
  }

  async function checkout() {
    await api.checkout(items.value)
    items.value = []
  }

  return { items, total, addItem, checkout }
})
```

يستخدم هذا صيغة [Composition API](https://pinia.vuejs.org/core-concepts/#Setup-Stores) (دالة setup). هناك أيضًا [صيغة Options](https://pinia.vuejs.org/core-concepts/#Option-Stores) مع خصائص `state` و `getters` و `actions`. نفس النتيجة، أسلوب مختلف.

## استخدامه في المكون

```vue
<script setup lang="ts">
import { useCartStore } from '@/stores/cart'

const cart = useCartStore()
</script>

<template>
  <span>{{ cart.items.length }} items, {{ cart.total }}€</span>
  <button @click="cart.checkout()">Checkout</button>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
import { useCartStore } from '@/stores/cart'
&#10;const cart = useCartStore()
</script>
&#10;<template>
  <span>{{ cart.items.length }} items, {{ cart.total }}€</span>
  <button @click=&quot;cart.checkout()&quot;>Checkout</button>
</template>" />

لا `commit`، لا `dispatch`، لا `mapGetters`. فقط قم باستيراد المخزن واستخدامه.

## جدول الاختلافات الرئيسية

| الجانب          | Vuex                            | Pinia                              |
| --------------- | ------------------------------- | ---------------------------------- |
| Mutations       | مطلوبة (متزامنة)                | غير موجودة                         |
| TypeScript      | محدود، API قائم على السلاسل    | استنتاج كامل، آمن من حيث النوع     |
| هيكل المخزن     | مخزن واحد، وحدات ذات نطاق أسماء | مخازن مستقلة                       |
| أدوات المطورين  | نعم                             | نعم (السفر عبر الزمن، تحرير الحالة)|
| SSR             | يتطلب إعدادًا دقيقًا            | دعم مدمج                           |
| حجم الحزمة      | ~6kb                            | ~1kb                               |

انظر أيضًا: [كيف يعمل Vuex؟](/ar/q/how-vuex-works) · [كيف يعمل Pinia داخليًا؟](/ar/q/how-pinia-works) · [كيف تهاجر وحدة Vuex إلى Pinia؟](/ar/q/vuex-module-to-pinia)

## المراجع

- [ما هو Pinia؟](https://pinia.vuejs.org/introduction.html) - وثائق Pinia
- [مقارنة مع Vuex](https://pinia.vuejs.org/introduction.html#comparison-with-vuex-3-x-4-x) - وثائق Pinia
- [الترحيل من Vuex](https://pinia.vuejs.org/cookbook/migration-vuex.html) - وثائق Pinia
