---
order: 85
title: 'كيف يقوم Vue بتجميع تحديثات DOM؟'
difficulty: 'advanced'
tags: ['reactivity', 'performance', 'watchers']
summary: 'يقوم Vue بتجميع كل تغييرات الحالة المتزامنة ضمن دورة واحدة في تحديث DOM واحد. استخدم nextTick() لقراءة DOM بعد تطبيق التجميع.'
---

لا يقوم Vue بتحديث DOM بعد كل تغيير حالة تفاعلي. يقوم بتجميع كل التغييرات المتزامنة ضمن نفس دورة event loop ويطبقها في تحديث DOM واحد. المراقبون (watchers) و [computed](https://vuejs.org/api/reactivity-core.html#computed) تُشغّل مرة واحدة فقط بالقيمة النهائية، وليس لكل تغيير وسيط.

<img src="/diagrams/en/dom-update-batching.svg" alt="مخطط تسلسل يظهر تغييرات حالة متعددة تم تجميعها في تحديث DOM واحد" style="max-width: 100%;" />

## التجميع في العمل

```ts
import { ref, watch } from 'vue'

const count = ref(0)

watch(count, (val) => {
  console.log('count:', val)
})

function update() {
  count.value = 1
  count.value = 2
  count.value = 3
}

update()
// يسجل مرة واحدة: "count: 3"
// وليس ثلاث مرات بـ 1, 2, 3
```

هذا تحسين للأداء. بدون تجميع، حلقة تدفع 1,000 عنصر إلى مصفوفة تفاعلية كانت ستشغل 1,000 إعادة تقديم. مع التجميع، تُقدّم مرة واحدة.

```ts
const list = reactive<number[]>([])

function addMany() {
  for (let i = 0; i < 1000; i++) {
    list.push(i)
  }
  // تقديم واحد بكل 1,000 عنصر، وليس 1,000 تقديم
}
```

## توقيت التفريغ

يجدول Vue ثلاثة أنواع من تفريغ التأثير:

| التفريغ                                              | وقت التشغيل                 | يُستخدم بواسطة                              |
| ---------------------------------------------------- | --------------------------- | ------------------------------------------- |
| `'pre'` (الافتراضي لكل من `watch` و `watchEffect`)   | قبل تحديث DOM               | معظم المراقبين والتأثيرات                    |
| `'post'`                                             | بعد تحديث DOM               | تأثيرات تحتاج قراءة DOM المُحدّث             |
| `'sync'`                                             | فورًا عند كل تغيير          | التنقيح، حالات نادرة                         |

```ts
// الافتراضي: يُشغل مرة واحدة لكل دورة، قبل تحديث DOM
watch(source, handler)
watchEffect(handler) // أيضًا 'pre' افتراضيًا

// Post: يُشغل مرة واحدة لكل دورة، بعد تحديث DOM
watch(source, handler, { flush: 'post' })
watchEffect(handler, { flush: 'post' })

// Sync: يُشغل عند كل تغيير، بدون تجميع
watch(source, handler, { flush: 'sync' })
```

## فرض دفعات منفصلة باستخدام nextTick

إذا كنت تحتاج معالجة الحالات الوسيطة بشكل منفصل، قسمها إلى دورات مختلفة:

```ts
import { nextTick } from 'vue'

async function stepByStep() {
  count.value = 1
  await nextTick() // تفريغ: المراقب يُشغل بـ 1، DOM يتحدّث

  count.value = 2
  await nextTick() // تفريغ: المراقب يُشغل بـ 2، DOM يتحدّث

  count.value = 3
  // المراقب يُشغل بـ 3 في نهاية هذه الدورة
}
```

## لماذا التجميع مهم للنماذج

عند ملء نموذج من بيانات محفوظة، يُشغّل التحقق مرة واحدة بالحالة الكاملة بدلاً من التشغيل لكل حقل:

```ts
const form = reactive({ email: '', password: '' })

watch(
  form,
  (data) => {
    validateForm(data)
  },
  { deep: true }
)

function loadSavedData(saved: { email: string; password: string }) {
  form.email = saved.email
  form.password = saved.password
  // التحقق يُشغل مرة واحدة بكل من الحقلين
}
```

## flush: 'sync' (استخدم بحذر)

تتجاوز مراقبو Sync التجميع وتُشغّل عند كل تغيير فردي. هذا مفيد للتنقيح لكنه ضار للأداء:

```ts
watch(
  count,
  (val) => {
    console.log('immediate:', val)
  },
  { flush: 'sync' }
)

count.value = 1 // يسجل: "immediate: 1"
count.value = 2 // يسجل: "immediate: 2"
count.value = 3 // يسجل: "immediate: 3"
```

تجنب `flush: 'sync'` في كود الإنتاج. إذا كنت تظن أنك تحتاجه، فعلى الأرجح تحتاج إعادة هيكلة المنطق بدلاً من ذلك.

انظر أيضًا: [ما هو nextTick ومتى تحتاجه؟](/ar/q/nexttick) · [كيف تؤثر استقرارية كائن computed على إعادة التقديم؟](/ar/q/perf-computed-object-stability)

## المراجع

- [nextTick() - وثائق Vue](https://vuejs.org/api/general.html#nexttick)
- [watch() - وثائق Vue](https://vuejs.org/api/reactivity-core.html#watch)
- [watchEffect() - وثائق Vue](https://vuejs.org/api/reactivity-core.html#watcheffect)
