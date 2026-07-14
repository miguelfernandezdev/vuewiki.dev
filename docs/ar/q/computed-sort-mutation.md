---
order: 73
title: 'لماذا يؤدي ترتيب مصفوفة داخل computed إلى تغيير البيانات الأصلية؟'
difficulty: 'intermediate'
tags: ['reactivity', 'errors']
summary: 'sort() و reverse() و splice() تغير المصفوفة في مكانها. داخل computed، استخدم الانتشار ([...arr].sort()) أو toSorted() لتجنب تغيير المصدر.'
---

لأن `.sort()` و `.reverse()` و `.splice()` تعدل المصفوفة **في مكانها**. داخل [computed](https://vuejs.org/api/reactivity-core.html#computed)، أنت تستدعي هذه الدوال على المصفوفة المصدر التفاعلية. "النسخة المرتبة" والأصلية ينتهي بهما الأمر إلى نفس المصفوفة المعدلة.

```ts
const items = ref([3, 1, 4, 1, 5])

const sorted = computed(() => {
  return items.value.sort((a, b) => a - b)
  // items.value is now also sorted, original order is gone
})
```

## كيفية الإصلاح

**الخيار 1:** انسخ المصفوفة أولاً باستخدام الانتشار.

```ts
const sorted = computed(() => {
  return [...items.value].sort((a, b) => a - b)
})
```

**الخيار 2:** استخدم `.slice()` لإنشاء نسخة.

```ts
const reversed = computed(() => {
  return items.value.slice().reverse()
})
```

**الخيار 3 (ES2023):** استخدم الإصدارات غير المعدلة.

```ts
const sorted = computed(() => items.value.toSorted((a, b) => a - b))
const reversed = computed(() => items.value.toReversed())
```

## الدوال المعدلة مقابل غير المعدلة

| تعدل الأصل | تُعيد مصفوفة جديدة |
| ---------------- | ----------------- |
| `sort()`         | `toSorted()`      |
| `reverse()`      | `toReversed()`    |
| `splice()`       | `toSpliced()`     |
| `push()`         | `concat()`        |

القاعدة العامة: إذا كنت داخل `computed`، لا تستدعِ أبدًا دالة تغير المصفوفة المصدر. اعمل دائمًا على نسخة.

انظر أيضًا: [لماذا لا يتم تحديث خاصيتي المحسوبة عندما تتغير إحدى التبعيات؟](/ar/q/computed-conditional-dependencies) · [كيف تعمل الخصائص المحسوبة القابلة للكتابة؟](/ar/q/writable-computed)

## المراجع

- [computed() - Vue docs](https://vuejs.org/api/reactivity-core.html#computed)
- [Computed Best Practices - Vue guide](https://vuejs.org/guide/essentials/computed.html#best-practices)
- [Array.prototype.toSorted() - MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/toSorted)
