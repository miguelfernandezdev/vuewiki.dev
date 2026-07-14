---
order: 99
title: 'متى تستخدم Pinia مقابل تركيبة مقابل حالة محلية؟'
difficulty: 'intermediate'
tags:
  ['state-management', 'architecture', 'pinia', 'watchers', 'provide-inject']
summary: 'حالة محلية افتراضيًا. تركيبة عندما يكون المنطق قابلاً لإعادة الاستخدام عبر المكونات. Pinia عندما يجب مشاركة الحالة عالميًا أو البقاء خلال التنقل.'
---

حالة محلية افتراضيًا. Pinia فقط عندما يكون هناك سبب واضح. القرار يعتمد على ثلاثة أسئلة: كم مكونًا يحتاج هذه البيانات، هل يجب أن تبقى خلال التنقل بين الصفحات، وهل المنطق قابل لإعادة الاستخدام. النمط المعكوس هو وضع كل شيء في مخزن "فقط في حالة"، مما يخلق حالة عالمية منتفخة حيث 80% هي حالة محلية متنكرة.

<img src="/diagrams/en/pinia-vs-composable-vs-local.svg" alt="شجرة قرار لاختيار بين ref محلي أو مخزن Pinia أو تركيبة بناءً على احتياجات مشاركة الحالة" style="max-width: 100%;" />

## شجرة القرار

```
هل مكون واحد فقط يستخدم هذه البيانات؟
  → نعم: ref محلي

هل يجب أن تبقى البيانات خلال التنقل بين الصفحات؟
  → نعم: مخزن Pinia (أو useState في Nuxt)

هل مكونات متعددة ليست أب-ابن تحتاج هذه البيانات؟
  → نعم: مخزن Pinia

هل هو منطق أعمال معقد مع عمليات غير متزامنة؟
  → نعم: مخزن Pinia

هل هو منطق قابل لإعادة الاستخدام لكن كل مستهلك يحتاج نسخته الخاصة؟
  → نعم: تركيبة

هل هي حالة واجهة مستخدم (نافذة منبثقة مفتوحة، تبويب نشط، قيم نموذج)؟
  → نعم: ref محلي (أو تركيبة إذا تكرر النمط)
```

## حالة محلية (ref في المكون)

الخيار الأبسط. الحالة تعيش في المكون، تموت عند إلغاء تركيب المكون.

```vue
<script setup>
const isModalOpen = ref(false)
const activeTab = ref('عام')
const searchQuery = ref('')
</script>
```

<PlaygroundLink code="<script setup>
const isModalOpen = ref(false)
const activeTab = ref('general')
const searchQuery = ref('')
</script>" />

استخدم لـ: مدخلات النماذج، حالات التبديل، تفاعلات واجهة المستخدم، أي شيء يهم هذا المكون فقط.

## تركيبة (منطق قابل لإعادة الاستخدام، نسخة خاصة لكل مستهلك)

دالة تغلف حالة تفاعلية ومنطق. كل مكون يستدعيها يحصل على نسخة مستقلة خاصة به:

```ts
// composables/useSearch.ts
export function useSearch(endpoint: string) {
  const query = ref('')
  const results = ref([])
  const isLoading = ref(false)

  async function search() {
    isLoading.value = true
    results.value = await $fetch(endpoint, {
      params: { q: query.value }
    })
    isLoading.value = false
  }

  const debouncedSearch = useDebounceFn(search, 300)
  watch(query, debouncedSearch)

  return { query, results, isLoading, search }
}
```

```vue
<!-- ProductSearch.vue — يحصل على query و results و loading الخاصة به -->
<script setup>
const { query, results, isLoading } = useSearch('/api/products')
</script>

<!-- UserSearch.vue — نسخة مستقلة تمامًا -->
<script setup>
const { query, results, isLoading } = useSearch('/api/users')
</script>
```

<PlaygroundLink code="<script setup>
const { query, results, isLoading } = useSearch('/api/products')
</script>
&#10;<script setup>
const { query, results, isLoading } = useSearch('/api/users')
</script>" />

استخدم لـ: أنماط جلب البيانات، التحقق من صحة النماذج، المؤقتات، APIs المتصفح، أي منطق قابل لإعادة الاستخدام حيث يحتاج كل مستهلك حالته الخاصة.

## مخزن Pinia (حالة عالمية مشتركة)

حالة تعيش خارج المكونات وتُشارك عبر التطبيق:

```ts
// stores/cart.ts
export const useCartStore = defineStore('cart', () => {
  const items = ref<CartItem[]>([])

  const total = computed(() =>
    items.value.reduce((sum, item) => sum + item.price * item.quantity, 0)
  )

  function addItem(product: Product) {
    const existing = items.value.find((i) => i.productId === product.id)
    if (existing) {
      existing.quantity++
    } else {
      items.value.push({
        productId: product.id,
        name: product.name,
        price: product.price,
        quantity: 1
      })
    }
  }

  function removeItem(productId: string) {
    items.value = items.value.filter((i) => i.productId !== productId)
  }

  return { items, total, addItem, removeItem }
})
```

السلة تُستخدم من قبل صفحة المنتج (زر إضافة إلى السلة)، والرأس (عداد السلة)، وصفحة الدفع (ملخص السلة). الثلاثة يشيرون إلى نفس مثيل المخزن.

استخدم لـ: المستخدم المصادق، سلة التسوق، فلاتر مشتركة، قائمة انتظار الإشعارات، أي بيانات مشتركة عبر مكونات غير مرتبطة يجب أن تبقى خلال التنقل.

## أمثلة ملموسة

| الحالة                                      | أين      | لماذا                                               |
| ------------------------------------------ | ---------- | ------------------------------------------------- |
| المستخدم المصادق                         | Pinia      | عالمي، يبقى عبر الصفحات، مستخدم في كل مكان    |
| عناصر سلة التسوق                        | Pinia      | مشتركة عبر صفحة المنتج والرأس والدفع      |
| فلاتر بحث تستخدمها مكونات متعددة | Pinia      | مشتركة بين الشريط الجانبي وقائمة النتائج           |
| استجابة API مخزنة مستخدمة في صفحات متعددة | Pinia      | تبقى خلال التنقل، تتجنب إعادة الجلب            |
| نافذة منبثقة مفتوحة/مغلقة                          | ref محلي  | فقط المكون الذي لديه النافذة المنبثقة يهتم             |
| تبويب نشط في مكون تبويب              | ref محلي  | حالة واجهة مستخدم، لا مكون آخر يحتاجها             |
| قيم إدخال نموذج                          | ref محلي  | محلية للنموذج                                 |
| منطق بحث مؤجل قابل لإعادة الاستخدام            | تركيبة | نفس النمط، نسخ مستقلة               |
| منطق مراقب التقاطع                | تركيبة | قابل لإعادة الاستخدام، كل مكون يراقب عنصره الخاص |

## نمط التركيبة المشتركة (مفردة)

إذا عرّفت الحالة خارج الدالة، كل المستهلكين يشاركونها. هذا بديل خفيف لـ Pinia لحالة مشتركة بسيطة:

```ts
// composables/useTheme.ts
const theme = ref<'light' | 'dark'>('light')

export function useTheme() {
  function toggle() {
    theme.value = theme.value === 'light' ? 'dark' : 'light'
  }
  return { theme, toggle }
}
```

كل مكون يستدعي `useTheme()` يحصل على نفس ref `theme`. هذا يعمل للحالات البسيطة لكنه يفتقر إلى تكامل أدوات المطورين ودعم الإضافات والاتفاقيات الهيكلية التي يوفرها Pinia. في Nuxt، الحالة على مستوى الوحدة مثل هذه تتسرب بين الطلبات أثناء SSR. استخدم `useState` أو Pinia بدلاً من ذلك.

## عندما يفرط الناس في استخدام Pinia

```ts
// لا تفعل: مخزن لحالة يستخدمها مكون واحد فقط
export const useModalStore = defineStore('modal', () => {
  const isOpen = ref(false)
  return { isOpen }
})

// افعل: فقط استخدم ref محلي
const isModalOpen = ref(false)
```

```ts
// لا تفعل: مخزن لبيانات يمكن أن تكون خاصية
export const useSelectedUserStore = defineStore('selectedUser', () => {
  const userId = ref<number | null>(null)
  return { userId }
})

// افعل: مررها كخاصية أو استخدم provide/inject للأشجار العميقة
```

إذا كان يمكنك حلها بـ ref أو خاصية أو emit، فأنت لا تحتاج إلى مخزن.

انظر أيضًا: [كيف تعمل Pinia؟](/ar/q/how-pinia-works) · [ما هي التركيبة؟](/ar/q/what-is-a-composable) · [ما هو رفع الحالة للأعلى؟](/ar/q/lifting-state-up)

## المراجع

- [تعريف المخازن](https://pinia.vuejs.org/core-concepts/) - وثائق Pinia
- [التركيبات](https://vuejs.org/guide/reusability/composables.html) - وثائق Vue.js
- [توفير / حقن](https://vuejs.org/guide/components/provide-inject.html) - وثائق Vue.js
