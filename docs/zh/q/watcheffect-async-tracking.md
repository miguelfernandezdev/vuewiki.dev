---
order: 72
title: '为什么 watchEffect 没有追踪 await 之后读取的依赖？'
difficulty: 'intermediate'
tags: ['reactivity', 'errors', 'watchers']
summary: 'watchEffect only tracks dependencies during synchronous execution. After the first await, Vue stops tracking. Any refs accessed after that are invisible.'
---

[English](/q/watcheffect-async-tracking)

因为 [watchEffect](https://vuejs.org/api/reactivity-core.html#watcheffect) 只在回调**同步执行**期间收集依赖。执行到第一次 `await` 时，本次收集就结束了。之后才读取的响应式属性不会成为这个侦听器的依赖。

<img src="/diagrams/en/watcheffect-async-tracking.svg" alt="时间线展示了 watchEffect 在第一次 await 之前追踪依赖，以及恢复执行后不再追踪依赖的过程。" style="max-width: 100%;" />

```ts
const userId = ref(1)
const includeDetails = ref(true)

watchEffect(async () => {
  const res = await fetch(`/api/users/${userId.value}`) // userId tracked
  const data = await res.json()

  if (includeDetails.value) {
    // NOT tracked, after await
    // ...
  }
})
```

改变 `userId` 会让副作用重新执行。单独改变 `includeDetails` 则不会，因为 Vue 收集依赖时还没有读取它。

## 如何处理

**方法一**　在第一次 `await` 之前读取所有需要追踪的响应式值。

```ts
watchEffect(async () => {
  const id = userId.value // tracked
  const withDetails = includeDetails.value // tracked

  const res = await fetch(`/api/users/${id}`)
  const data = await res.json()

  if (withDetails) {
    // ...
  }
})
```

**方法二**　用 `watch` 显式指定数据源。异步任务需要侦听哪些值，一开始就能看清楚，依赖关系也不受读取顺序影响。

```ts
watch(
  [userId, includeDetails],
  async ([id, withDetails]) => {
    const res = await fetch(`/api/users/${id}`)
    const data = await res.json()

    if (withDetails) {
      // ...
    }
  },
  { immediate: true }
)
```

## 为什么会这样

Vue 在副作用同步执行时记录对响应式属性的读取，例如读取 ref 的 `.value`。JavaScript 执行到 `await` 时会交还控制权，之后的代码要等后续的微任务才会运行。那时本轮依赖收集已经结束。在第一次 `await` 之前同步读取的值仍会正常被追踪。

相关阅读：[为什么在异步回调中创建侦听器会导致内存泄漏？](/q/watch-async-memory-leak) · [watch 和 watchEffect 有什么区别？](/zh/q/watch-vs-watcheffect)

## 参考资料

- [Vue 文档：watchEffect()](https://vuejs.org/api/reactivity-core.html#watcheffect)
- [Vue 文档：watch()](https://vuejs.org/api/reactivity-core.html#watch)
- [Vue 指南：侦听器](https://vuejs.org/guide/essentials/watchers.html)
