---
order: 70
title: 'لماذا لا يتم تحديث خاصيتي المحسوبة عندما تتغير إحدى التبعيات؟'
difficulty: 'intermediate'
tags: ['reactivity', 'errors']
summary: 'تتتبع computed التبعيات من خلال تسجيل أي خصائص تفاعلية تُقرأ أثناء التنفيذ. إذا تخطى فرع ما قراءة خاصية، فلا يتم تتبعها.'
---

على الأرجح لأن التبعية لم يتم الوصول إليها أثناء التشغيل الأخير. Vue يتتبع تبعيات [computed](https://vuejs.org/api/reactivity-core.html#computed) من خلال تسجيل أي خصائص تفاعلية تُقرأ في كل مرة ينفذ فيها getter. إذا منع المنطق الشرطي قراءة خاصية في تقييم معين، لا يتتبعها Vue كتبعية حتى يعيد تقييم مستقبلي يقرأها.

```ts
const isEnabled = ref(false)
const data = ref('important')

const result = computed(() => {
  if (!isEnabled.value) {
    return 'disabled' // early return, data.value never read
  }
  return data.value
})
```

Vue يعيد جمع التبعيات في كل تقييم، وليس فقط التقييم الأول. عندما يكون `isEnabled` هو `false`، الإرجاع المبكر يعني أن `data.value` لم يُقرأ أبدًا، لذا لا يتتبعه Vue خلال ذلك التشغيل. إذا تغيرت `data` بينما هذا الفرع نشط، لن يعيد computed التقييم لأن `data` لم تكن تبعية متتبعة في آخر تشغيل. سيلتقط `data` مرة أخرى فقط عندما يتغير `isEnabled` إلى `true` ويطلق إعادة تقييم تقرأ `data.value`.

نفس الشيء يحدث مع تقييم الدائرة القصيرة:

```ts
const password = ref('')
const confirm = ref('')

// If password is empty, confirm.value is never read
const isValid = computed(() => {
  return password.value && password.value === confirm.value
})
```

## كيفية الإصلاح

قم بالوصول إلى جميع التبعيات في أعلى getter، قبل أي منطق شرطي:

```ts
const result = computed(() => {
  const enabled = isEnabled.value
  const currentData = data.value // always accessed

  if (!enabled) {
    return 'disabled'
  }
  return currentData
})
```

```ts
const isValid = computed(() => {
  const pwd = password.value
  const conf = confirm.value // always accessed

  return pwd && pwd === conf
})
```

هذا النمط يعمل لأن Vue يتتبع كل وصول `.value` يحدث أثناء تنفيذ getter، بغض النظر عما إذا كانت القيمة مستخدمة في الإرجاع.

انظر أيضًا: [كيف يؤثر استقرار الكائن المحسوب على إعادة العرض؟](/ar/q/perf-computed-object-stability) · [لماذا يؤدي ترتيب مصفوفة داخل computed إلى تغيير البيانات الأصلية؟](/ar/q/computed-sort-mutation)

## المراجع

- [computed() - Vue docs](https://vuejs.org/api/reactivity-core.html#computed)
- [Computed caching vs. methods - Vue guide](https://vuejs.org/guide/essentials/computed.html#computed-caching-vs-methods)
- [Best Practices: computed - Vue guide](https://vuejs.org/guide/essentials/computed.html#best-practices)
