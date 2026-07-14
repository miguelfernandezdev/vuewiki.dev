---
order: 118
title: 'كيف تختبر composable يستخدم setTimeout؟'
difficulty: 'advanced'
tags: ['testing', 'composables', 'pinia', 'vitest', 'watchers']
summary: "استخدم vi.useFakeTimers() للتحكم في الوقت، و await nextTick() لتدفق مراقب Vue، ثم vi.advanceTimersByTime() لتفعيل المهلة."
---

استخدم المؤقتات الوهمية في Vitest (`vi.useFakeTimers`) للتحكم في الوقت، و `nextTick` في Vue لتدفق التحديثات التفاعلية بين الخطوات. النمط هو: تفعيل المؤقتات الوهمية، استدعاء composable، تغيير الحالة التفاعلية، `await nextTick()` للسماح لمراقب Vue بالعمل، ثم `vi.advanceTimersByTime()` لتفعيل المهلة. بدون `nextTick`، المراقب الذي يبدأ المؤقت لا يُشتعل أبداً. بدون المؤقتات الوهمية، الاختبار يجب أن ينتظر وقتاً حقيقياً.

## الـ composable قيد الاختبار

composable بحث مقموع يؤخر تحديث المخرجات حتى يتوقف المستخدم عن الكتابة:

```ts
// composables/useDebounceSearch.ts
import { ref, watch } from 'vue'

export function useDebounceSearch(delay: number = 300) {
  const query = ref('')
  const debouncedQuery = ref('')
  let timer: ReturnType<typeof setTimeout>

  watch(query, () => {
    clearTimeout(timer)
    timer = setTimeout(() => {
      debouncedQuery.value = query.value
    }, delay)
  })

  return { query, debouncedQuery }
}
```

عندما يتغير `query`، مراقب يبدأ `setTimeout`. إذا تغير `query` مرة أخرى قبل انتهاء التأخير، تُمسح المهلة السابقة وتبدأ واحدة جديدة. `debouncedQuery` يُحدث فقط بعد أن يتوقف المستخدم عن الكتابة لمدة `delay` ملي ثانية.

## الاختبار

```ts
import { describe, it, expect, vi, beforeEach, afterEach } from 'vitest'
import { nextTick } from 'vue'
import { useDebounceSearch } from './useDebounceSearch'

describe('useDebounceSearch', () => {
  beforeEach(() => vi.useFakeTimers())
  afterEach(() => vi.useRealTimers())

  it('updates debouncedQuery after the delay', async () => {
    const { query, debouncedQuery } = useDebounceSearch(300)

    query.value = 'hello'
    await nextTick() // flush the watcher (starts setTimeout)
    vi.advanceTimersByTime(300) // fast-forward 300ms

    expect(debouncedQuery.value).toBe('hello')
  })

  it('resets the timer on rapid input', async () => {
    const { query, debouncedQuery } = useDebounceSearch(300)

    query.value = 'h'
    await nextTick()
    vi.advanceTimersByTime(100) // 100ms passed

    query.value = 'he'
    await nextTick()
    vi.advanceTimersByTime(100) // 200ms total, timer restarted at 100ms

    query.value = 'hel'
    await nextTick()
    vi.advanceTimersByTime(100) // 300ms total, timer restarted at 200ms

    expect(debouncedQuery.value).toBe('') // not enough time since last change

    vi.advanceTimersByTime(200) // 500ms total, 300ms since last change

    expect(debouncedQuery.value).toBe('hel')
  })

  it('does not update before the delay', async () => {
    const { query, debouncedQuery } = useDebounceSearch(300)

    query.value = 'test'
    await nextTick()
    vi.advanceTimersByTime(299)

    expect(debouncedQuery.value).toBe('') // 1ms short
  })
})
```

## لماذا كل من nextTick و advanceTimersByTime

نظامان مختلفان للجدولة معنيان:

1. **مجدول التفاعلية في Vue**: عندما يتغير `query.value`، يتم وضع استدعاء المراقب كـ microtask. `await nextTick()` يفرغ تلك القائمة، مما ينفذ المراقب، الذي يستدعي `setTimeout`.

2. **قائمة مؤقتات المتصفح**: `setTimeout` يجدول استدعاء في قائمة المهام الكبيرة. `vi.advanceTimersByTime(300)` يُسرّع الوقت الوهمي وينفذ أي مؤقتات انقضى تأخيرها.

بدون `nextTick`، المراقب لم يعمل بعد عندما تقدم المؤقتات، لذا لا يوجد `setTimeout` لتفعيله. بدون `advanceTimersByTime`، استدعاء `setTimeout` لا يُشتعل أبداً لأن المؤقتات الوهمية تجمد الوقت.

```
query.value = 'hello'
  → Vue queues the watcher (microtask)

await nextTick()
  → Watcher runs → calls setTimeout(fn, 300)

vi.advanceTimersByTime(300)
  → setTimeout callback runs → debouncedQuery.value = 'hello'
```

## اختبار composables مع setInterval

نفس النمط يعمل للاستقصاء أو المؤقتات المتكررة:

```ts
// composables/usePolling.ts
export function usePolling(callback: () => void, interval: number) {
  const isActive = ref(false)
  let timer: ReturnType<typeof setInterval>

  function start() {
    isActive.value = true
    timer = setInterval(callback, interval)
  }

  function stop() {
    isActive.value = false
    clearInterval(timer)
  }

  onUnmounted(stop)

  return { isActive, start, stop }
}
```

```ts
it('calls the callback at each interval', () => {
  const callback = vi.fn()
  const { start } = usePolling(callback, 1000)

  start()

  vi.advanceTimersByTime(1000)
  expect(callback).toHaveBeenCalledTimes(1)

  vi.advanceTimersByTime(1000)
  expect(callback).toHaveBeenCalledTimes(2)

  vi.advanceTimersByTime(3000)
  expect(callback).toHaveBeenCalledTimes(5)
})
```

لا حاجة لـ `nextTick` هنا لأن `start()` تُستدعى مباشرة (بدون مراقب تفاعلي). `setInterval` يُنشأ بشكل متزامن.

## التنظيف مهم

دائماً استعد المؤقتات الحقيقية في `afterEach`:

```ts
afterEach(() => vi.useRealTimers())
```

إذا نسيت، المؤقتات الوهمية تتسرب إلى اختبارات أخرى. الوعود التي تعتمد على الوقت الحقيقي (مثل `flushPromises`) ستتعطل، وستفشل الاختبارات غير المرتبطة بطرق مربكة.

## مرجع سريع

| الخطوة | ما تفعله | متى تحتاجها |
| ---------------------------- | ------------------------------------------ | ---------------------------------------------------- |
| `vi.useFakeTimers()` | يستبدل setTimeout/setInterval بنسخ وهمية | قبل أي اختبار يستخدم مؤقتات |
| `await nextTick()` | يفرغ قائمة التفاعلية في Vue | بعد تغيير حالة تفاعلية، قبل تقديم الوقت |
| `vi.advanceTimersByTime(ms)` | يُسرّع الوقت الوهمي | لتفعيل استدعاءات setTimeout/setInterval |
| `vi.runAllTimers()` | يشغل جميع المؤقتات المعلقة فوراً | عندما لا تهتم بالتوقيت المحدد |
| `vi.useRealTimers()` | يستعيد دوال المؤقت الحقيقية | في afterEach، دائماً |

انظر أيضاً: [كيف تختبر مخزن Pinia؟](/ar/q/test-pinia-store) · [كيف تختبر composable يستخدم fetch؟](/ar/q/testing-composable-fetch)

## المراجع

- [vi.useFakeTimers](https://vitest.dev/api/vi.html#vi-usefaketimers) - توثيق Vitest
- [Testing Composables](https://vuejs.org/guide/reusability/composables.html#testing-composables) - توثيق Vue.js
