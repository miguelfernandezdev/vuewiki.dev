---
order: 88
title: 'ما هو customRef ومتى تستخدمه؟'
difficulty: 'advanced'
tags: ['reactivity', 'v-model']
summary: 'customRef يسمح لك بالتحكم في متى يتم تشغيل track() و trigger()، مما يتيح refs منقاة أو محققة أو متزامنة مع localStorage.'
---

[customRef](https://vuejs.org/api/reactivity-advanced.html#customref) ينشئ ref حيث تتحكم في متى يحدث تتبع التبعيات (`track`) وتشغيل التحديث (`trigger`). الـ refs العادية تتتبع عند كل قراءة وتُشغّل عند كل كتابة تلقائيًا. مع `customRef`، تدخل منطقك الخاص بين القراءة/الكتابة ونظام التفاعل. حالة الاستخدام الكلاسيكية هي ref منقاة تؤخر تشغيل التحديثات حتى يتوقف المستخدم عن الكتابة.

## كيف يعمل

`customRef` يأخذ دالة مصنع تستقبل استدعاءات `track` و `trigger`، وتُعيد كائنًا به `get` و `set`:

```ts
import { customRef } from 'vue'

function useDebouncedRef<T>(initialValue: T, delay = 300) {
  let timeout: ReturnType<typeof setTimeout>
  let value = initialValue

  return customRef<T>((track, trigger) => ({
    get() {
      track()
      return value
    },
    set(newValue) {
      clearTimeout(timeout)
      timeout = setTimeout(() => {
        value = newValue
        trigger()
      }, delay)
    }
  }))
}
```

```vue
<script setup>
const searchQuery = useDebouncedRef('', 500)
</script>

<template>
  <!-- Typing updates the internal value immediately,
       but watchers and computed only fire after 500ms of inactivity -->
  <input v-model="searchQuery" placeholder="Search..." />
  <p>Debounced value: {{ searchQuery }}</p>
</template>
```

<PlaygroundLink code="<script setup>
const searchQuery = useDebouncedRef('', 500)
</script>
&#10;<template>
&#10;  <input v-model=&quot;searchQuery&quot; placeholder=&quot;Search...&quot; />
  <p>Debounced value: {{ searchQuery }}</p>
</template>" />

كل ضغطة مفتاح تعيد ضبط مؤقت الإلغاء. `value` الداخلي و `trigger()` يُستدعيان فقط بعد أن يتوقف المستخدم عن الكتابة لمدة 500ms. هذا يعني أن المراقبين والخصائص المحسوبة وإعادة عرض القالب تنتظر جميعًا.

## شرح track() و trigger()

هاتان الدالتان هما نفس الآلية التي يستخدمها `ref` داخليًا:

- **`track()`**: يخبر Vue "هذا ref قُرئ، لذا يجب إخطار أي شيء يقرؤه عندما يتغير." استدعه في `get()`.
- **`trigger()`**: يخبر Vue "هذا ref تغير، أعد تشغيل كل ما يعتمد عليه." استدعه في `set()`، ولكن فقط عندما تقرر أن التحديث يجب أن يحدث.

`ref` عادي يستدعي `track` في كل `get` و `trigger` في كل `set`. `customRef` يسمح لك بتخطي أو تأخير أو استدعاء أي منهما بشكل شرطي.

## Ref مُحقّق

ref يرفض القيم غير الصالحة:

```ts
function useValidatedRef(initial: number, min: number, max: number) {
  let value = initial

  return customRef<number>((track, trigger) => ({
    get() {
      track()
      return value
    },
    set(newValue) {
      if (newValue >= min && newValue <= max) {
        value = newValue
        trigger()
      }
      // invalid values are silently ignored — no trigger, no re-render
    }
  }))
}

const quantity = useValidatedRef(1, 1, 99)
quantity.value = 50 // works, triggers update
quantity.value = 200 // ignored, nothing happens
quantity.value = -5 // ignored, nothing happens
```

## Ref مع مزامنة localStorage

احفظ قيمة ref إلى `localStorage` وأعد ترطيبها عند القراءة:

```ts
function useLocalStorageRef<T>(key: string, defaultValue: T) {
  return customRef<T>((track, trigger) => ({
    get() {
      track()
      const stored = localStorage.getItem(key)
      return stored !== null ? JSON.parse(stored) : defaultValue
    },
    set(newValue) {
      localStorage.setItem(key, JSON.stringify(newValue))
      trigger()
    }
  }))
}

const theme = useLocalStorageRef<'light' | 'dark'>('theme', 'light')
```

كل قراءة تمر عبر `localStorage`، لذا حتى إذا غيّرت علامة تبويب أخرى القيمة، تلتقطها هذه العلامة في القراءة التالية. `set` يكتب إلى كل من `localStorage` ويُشغّل تفاعلية Vue.

## متى تستخدم customRef مقابل البدائل

| الاحتياج                              | الحل                           |
| --------------------------------- | ---------------------------------- |
| تأخير التحديثات (إلغاء/تقييد) | `customRef`                        |
| التحقق قبل التحديث          | `customRef` أو setter composable |
| المزامنة مع تخزين خارجي        | `customRef`                        |
| تحويل القيم عند القراءة/الكتابة    | `computed` مع getter/setter      |
| التفاعل مع التغييرات بعد حدوثها   | `watch`                            |
| اشتقاق قيمة من refs أخرى    | `computed`                         |

`customRef` للحالات التي تحتاج فيها إلى التحكم في خط أنابيب التفاعل نفسه. إذا كنت تحتاج فقط إلى تحويل أو اشتقاق القيم، `computed` أبسط.

## القواعد

1. استدعِ `track()` دائمًا في `get()`. إذا لم تفعل، لن تعرف التوابع إعادة التشغيل عندما تتغير القيمة.
2. استدعِ `trigger()` فقط عندما تريد إخطار التوابع. هذا هو بيت القصيد.
3. لا تستدعِ `trigger()` داخل `get()`. يخلق حلقة لا نهائية.
4. دالة المصنع تُشغل مرة واحدة. إغلاقات `get`/`set` تلتقط `track` و `trigger` بشكل دائم.

انظر أيضًا: [ما هو nextTick ومتى تحتاجه؟](/ar/q/nexttick) · [متى تستخدم shallowRef / shallowReactive؟](/ar/q/shallow-ref-reactive)

## المراجع

- [customRef() - Vue docs](https://vuejs.org/api/reactivity-advanced.html#customref)
- [ref() - Vue docs](https://vuejs.org/api/reactivity-core.html#ref)
- [Reactivity in Depth - Vue guide](https://vuejs.org/guide/extras/reactivity-in-depth.html)
