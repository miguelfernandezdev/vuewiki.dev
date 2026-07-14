---
order: 81
title: 'ما هو effectScope ومتى تستخدمه؟'
difficulty: 'advanced'
tags: ['reactivity', 'composables', 'pinia', 'watchers']
summary: 'effectScope يجمع المراقبين (watchers) و computed و watchEffect في حاوية. استدعاء scope.stop() يتخلص منهم جميعًا مرة واحدة.'
---

[effectScope](https://vuejs.org/api/reactivity-advanced.html#effectscope) ينشئ حاوية تجمع كل التأثيرات التفاعلية (المراقبين، computed، watchEffect) التي تم إنشاؤها داخلها. عندما تستدعي `scope.stop()`، يتم التخلص من كل تأثير في النطاق مرة واحدة. هذا ما يفعله Vue داخليًا لكل مثيل مكون، لكن يمكنك استخدامه بنفسك في composables أو سياقات غير مكونة.

<img src="/diagrams/en/effect-scope.svg" alt="مخطط يظهر effectScope يحتوي على computed و watchers مع scope.stop الذي يتخلص من الجميع" style="max-width: 100%;" />

## الاستخدام الأساسي

```ts
import { effectScope, ref, watch, computed } from 'vue'

const scope = effectScope()

scope.run(() => {
  const count = ref(0)
  const doubled = computed(() => count.value * 2)

  watch(count, (val) => {
    console.log('count changed:', val)
  })
})

// لاحقًا: تخلص من كل شيء تم إنشاؤه داخل
scope.stop()
// تم تنظيف watch و computed الآن
```

## لماذا تحتاجه

داخل المكون، Vue يوقف تلقائيًا كل التأثيرات عندما يُفك المكون. لكن في سيناريوهين ليس لديك شبكة الأمان هذه:

**1. Composables التي تنشئ العديد من التأثيرات.** بدون `effectScope`، كان عليك تتبع وإيقاف كل واحد يدويًا:

```ts
// بدون effectScope: تنظيف يدوي ممل
function useFeature() {
  const stop1 = watch(source1, handler1)
  const stop2 = watch(source2, handler2)
  const stop3 = watchEffect(handler3)

  function cleanup() {
    stop1()
    stop2()
    stop3()
  }

  return { cleanup }
}
```

```ts
// مع effectScope: إيقاف واحد ينظف كل شيء
function useFeature() {
  const scope = effectScope()

  scope.run(() => {
    watch(source1, handler1)
    watch(source2, handler2)
    watchEffect(handler3)
  })

  function cleanup() {
    scope.stop()
  }

  return { cleanup }
}
```

**2. منطق تفاعلي خارج المكونات.** المخازن، طبقات الخدمة، أو إعدادات الاختبار التي تنشئ تأثيرات لكن ليس لها دورة حياة مكون لتنظيفها:

```ts
// مخزن عام بنطاقه الخاص
const scope = effectScope()

const store = scope.run(() => {
  const items = ref<Item[]>([])
  const total = computed(() => items.value.length)

  watchEffect(() => {
    localStorage.setItem('items', JSON.stringify(items.value))
  })

  return { items, total }
})!

// عندما لا يعود المخزن مطلوبًا
scope.stop()
```

## getCurrentScope و onScopeDispose

`getCurrentScope` يُرجع النطاق النشط (مفيد لكود المكتبة). `onScopeDispose` يُسجّل رد اتصال للتنظيف على النطاق الحالي، مشابه لـ `onUnmounted` لكن لأي نطاق، وليس فقط المكونات:

```ts
import { getCurrentScope, onScopeDispose } from 'vue'

function useEventListener(
  target: EventTarget,
  event: string,
  handler: EventListener
) {
  target.addEventListener(event, handler)

  if (getCurrentScope()) {
    onScopeDispose(() => {
      target.removeEventListener(event, handler)
    })
  }
}
```

هذا composable ينظف المستمع عندما يتوقف النطاق، سواء كان هذا النطاق تابعًا لمكون أو `effectScope` أنشأته بنفسك.

## النطاقات المنفصلة

افتراضيًا، النطاق الذي يُنشأ داخل نطاق آخر هو نطاق فرعي وسيتوقف عندما يتوقف النطاق الأب. مرّر `true` لإنشاء نطاق منفصل يجب إيقافه بشكل مستقل:

```ts
const parentScope = effectScope()

parentScope.run(() => {
  const childScope = effectScope(true) // منفصل
  childScope.run(() => {
    // هذا يبقى بعد parentScope.stop()
  })
})

parentScope.stop() // childScope لم يتوقف
```

## متى تستخدم effectScope

| السيناريو                               | هل تستخدم effectScope؟          |
| --------------------------------------- | ------------------------------- |
| منطق مكون عادي                          | لا، Vue يتولى ذلك               |
| Composable مع مراقبين/ computed كثيرة   | نعم، يبسط التنظيف               |
| مخزن شبيه بـ Pinia خارج المكونات        | نعم، يتحكم في عمر التأثير      |
| إعداد اختبار بحالة تفاعلية              | نعم، نظّف في afterEach          |
| مراقب واحد يمكنك إيقافه يدويًا          | لا، مبالغة                      |

انظر أيضًا: [لماذا تسبب المراقبون المنشأون داخل استدعاءات async تسربًا للذاكرة؟](/ar/q/watch-async-memory-leak) · [ما هو nextTick ومتى تحتاجه؟](/ar/q/nexttick)

## المراجع

- [effectScope() - وثائق Vue](https://vuejs.org/api/reactivity-advanced.html#effectscope)
- [watch() - وثائق Vue](https://vuejs.org/api/reactivity-core.html#watch)
- [دليل Composables - وثائق Vue](https://vuejs.org/guide/reusability/composables.html)
