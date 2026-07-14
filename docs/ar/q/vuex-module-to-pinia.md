---
order: 100
title: 'كيف ترحّل وحدة Vuex إلى Pinia؟'
difficulty: 'advanced'
tags: ['state-management', 'migration', 'pinia', 'vuex']
summary: 'كل وحدة Vuex تصبح defineStore. التحويرات تختفي، commit/dispatch تصبح استدعاءات دوال مباشرة. حدّث كل مكون مستهلك.'
---

الترحيل من Vuex إلى Pinia هو في الغالب ميكانيكي: كل وحدة Vuex تصبح `defineStore` خاصة بها، التحويرات تختفي، واستدعاءات `commit`/`dispatch` القائمة على النصوص تصبح استدعاءات دوال مباشرة. الجزء الصعب ليس المخزن نفسه. بل هو العثور على كل مكون يستخدمه وتحديثه.

## التحويل خطوة بخطوة

### قبل: وحدة Vuex

```ts
const cartModule = {
  namespaced: true,
  state: () => ({
    items: [] as CartItem[],
    total: 0
  }),
  getters: {
    itemCount: (state) => state.items.length
  },
  mutations: {
    ADD_ITEM(state, item: CartItem) {
      state.items.push(item)
      state.total += item.price
    },
    CLEAR(state) {
      state.items = []
      state.total = 0
    }
  },
  actions: {
    async checkout({ state, commit }) {
      await api.checkout(state.items)
      commit('CLEAR')
    }
  }
}
```

### بعد: مخزن Pinia

```ts
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

export const useCartStore = defineStore('cart', () => {
  const items = ref<CartItem[]>([])

  const total = computed(() =>
    items.value.reduce((sum, item) => sum + item.price, 0)
  )
  const itemCount = computed(() => items.value.length)

  function addItem(item: CartItem) {
    items.value.push(item)
  }

  function clear() {
    items.value = []
  }

  async function checkout() {
    await api.checkout(items.value)
    clear()
  }

  return { items, total, itemCount, addItem, clear, checkout }
})
```

### ما الذي تغير

| Vuex                                      | Pinia                 | لماذا                                                                      |
| ----------------------------------------- | --------------------- | ------------------------------------------------------------------------ |
| `state.total` (تتبع يدوي)                 | `computed(() => ...)` | Computed يُشتق من الحالة، لا حاجة لمزامنة يدوية                       |
| التحويرات (`ADD_ITEM`, `CLEAR`)           | دوال عادية            | Pinia يتتبع تغييرات الحالة عبر التفاعلية، لا حاجة لطبقة تحويرات |
| `commit('CLEAR')`                         | `clear()`             | استدعاء دالة مباشر، آمن من حيث النوع                                          |
| `state, commit` مستخرجة من السياق        | وصول مباشر للمراجع    | كل شيء في النطاق، لا كائن سياق                                |
| وحدة ذات نطاق أسماء (`cart/ADD_ITEM`)     | مخزن مستقل            | لا نصوص نطاق أسماء، فقط استيراد المخزن                              |

### تحديث المكونات

```vue
<!-- قبل: Vuex -->
<script>
import { mapGetters, mapActions } from 'vuex'

export default {
  computed: {
    ...mapGetters('cart', ['itemCount'])
  },
  methods: {
    ...mapActions('cart', ['checkout'])
  }
}
</script>

<!-- بعد: Pinia -->
<script setup lang="ts">
import { useCartStore } from '@/stores/cart'

const cart = useCartStore()
</script>

<template>
  <span>{{ cart.itemCount }} عناصر</span>
  <button @click="cart.checkout()">إتمام الشراء</button>
</template>
```

<PlaygroundLink code="<script>
import { mapGetters, mapActions } from 'vuex'
&#10;export default {
  computed: {
    ...mapGetters('cart', ['itemCount'])
  },
  methods: {
    ...mapActions('cart', ['checkout'])
  }
}
</script>
&#10;<script setup lang=&quot;ts&quot;>
import { useCartStore } from '@/stores/cart'
&#10;const cart = useCartStore()
</script>
&#10;<template>
  <span>{{ cart.itemCount }} items</span>
  <button @click=&quot;cart.checkout()&quot;>Checkout</button>
</template>" />

## استراتيجية الترحيل للتطبيقات الكبيرة

لا تعيد كتابة كل شيء دفعة واحدة. Pinia و Vuex يمكن أن يتعايشا في نفس التطبيق:

1. ثبّت Pinia بجانب Vuex
2. رحّل وحدة واحدة في كل مرة، بدءًا بالأبسط
3. حدّث جميع المكونات التي تستخدم تلك الوحدة
4. أزل وحدة Vuex
5. كرر حتى لا تبقى وحدات Vuex
6. أزل Vuex

انظر أيضًا: [ما هو Pinia وكيف يختلف عن Vuex؟](/ar/q/pinia-vs-vuex) · [كيف يعمل Vuex؟](/ar/q/how-vuex-works) · [كيف يعمل Pinia داخليًا؟](/ar/q/how-pinia-works)

## المراجع

- [الترحيل من Vuex](https://pinia.vuejs.org/cookbook/migration-vuex.html) - وثائق Pinia
- [تعريف مخزن](https://pinia.vuejs.org/core-concepts/) - وثائق Pinia
- [مخازن الإعداد](https://pinia.vuejs.org/core-concepts/#Setup-Stores) - وثائق Pinia
