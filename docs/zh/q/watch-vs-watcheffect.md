---
order: 68
title: 'watch 和 watchEffect 有什么区别？'
difficulty: 'intermediate'
tags: ['reactivity', 'composition-api', 'watchers']
summary: 'watch specifies explicit sources and gives old/new values. watchEffect auto-tracks dependencies and runs immediately. watch is more predictable for complex logic.'
---

[English](/q/watch-vs-watcheffect)

两者都可以在响应式数据变化时执行代码。选择哪一个，取决于**如何指定需要侦听的数据**，以及**回调第一次应该在何时执行**。

<img src="/diagrams/en/watch-vs-watcheffect.svg" alt="watch 显式指定数据源，默认延迟执行，并提供新旧值；watchEffect 会立即执行并自动追踪依赖。" style="max-width: 100%;" />

## 用 watch 指定侦听源

[`watch`](https://vuejs.org/api/reactivity-core.html#watch) 接受显式的数据源，可以是 ref、getter 函数，也可以是由多个数据源组成的数组。指定的数据源变化时，回调会收到新值和旧值。

```ts
import { ref, watch } from 'vue'

const count = ref(0)

watch(count, (newVal, oldVal) => {
  console.log(`Changed from ${oldVal} to ${newVal}`)
})

// Watch multiple sources
const firstName = ref('Ana')
const lastName = ref('García')

watch([firstName, lastName], ([newFirst, newLast], [oldFirst, oldLast]) => {
  console.log(`Name changed to ${newFirst} ${newLast}`)
})
```

`watch` **默认延迟执行**，数据源第一次发生变化时才调用回调。如果还需要在注册时执行一次，可以传入 `{ immediate: true }`。

## 用 watchEffect 自动追踪依赖

[`watchEffect`](https://vuejs.org/api/reactivity-core.html#watcheffect) 会立即调用回调，并自动追踪回调在同步执行期间读取的响应式值。其中任意一个值变化，回调都会重新执行。

```ts
import { ref, watchEffect } from 'vue'

const query = ref('')
const page = ref(1)

watchEffect(async () => {
  // Vue sees you reading query.value and page.value
  // It will re-run this whenever either changes
  const results = await fetch(`/api/search?q=${query.value}&page=${page.value}`)
  // ...
})
```

无需列出依赖项。Vue 会在运行时记录代码实际读取了哪些响应式值。

## 如何选择

**以下情况适合使用 `watch`**

- 需要**旧值**，例如比较新旧值后再决定下一步操作。
- 只想侦听**指定的数据源**，即使回调还读取了其他响应式数据。
- 希望**延迟执行**，等到数据第一次发生变化时再运行。
- 需要通过 `{ deep: true }` 侦听对象内部的嵌套变化。

```ts
watch(route, (newRoute, oldRoute) => {
  if (newRoute.path !== oldRoute.path) {
    analytics.track('page_view', { path: newRoute.path })
  }
})
```

**以下情况适合使用 `watchEffect`**

- 副作用依赖响应式数据，并且应该立即执行。
- 回调只需要当前值。
- 希望自动追踪依赖，省去手动维护依赖列表的工作。

```ts
watchEffect(() => {
  document.title = `${count.value} items — MyApp`
})
```

## 异步回调中的依赖追踪

`watchEffect` 只能追踪**同步执行期间**读取的依赖。在下面的例子里，回调第一次 `await` 之后才读取的响应式值不会被追踪。

```ts
watchEffect(async () => {
  // ✅ tracked — read before await
  const url = `/api/users?role=${role.value}`

  const data = await fetch(url)

  // ❌ NOT tracked — read after await
  console.log(filter.value)
})
```

遇到这种情况，可以在第一次 `await` 之前读取所需的响应式值，也可以改用 `watch` 显式指定数据源。

相关阅读：[computed 和 watch 有什么区别？](/q/computed-vs-watch) · [Vue 如何批量更新 DOM？](/q/dom-update-batching) · [为什么 await 之后读取的依赖没有被追踪？](/zh/q/watcheffect-async-tracking)

## 参考资料

- [Vue 文档：watch()](https://vuejs.org/api/reactivity-core.html#watch)
- [Vue 文档：watchEffect()](https://vuejs.org/api/reactivity-core.html#watcheffect)
- [Vue 指南：侦听器](https://vuejs.org/guide/essentials/watchers.html)
