---
order: 119
title: 'كيف تختبر المكونات التي تستخدم async setup و Suspense؟'
difficulty: 'advanced'
tags: ['testing', 'components', 'vitest', 'suspense']
summary: 'لف المكون في <Suspense> في اختبارك، ثم استدعِ flushPromises() لانتظار حل الإعداد غير المتزامن قبل التأكيد.'
---

لف المكون في حد `<Suspense>` في اختبارك، ثم استخدم `flushPromises()` لانتظار حل الإعداد غير المتزامن. بدون `<Suspense>`، يحذر Vue أن المكون لديه `setup()` غير متزامن ولكن لا يوجد حد Suspense أصلي، ولا يُعرض المكون أبداً. الاختبار يُثبت غلافاً يوفر Suspense، ثم يؤكد بعد استقرار جميع الوعود.

## المكون قيد الاختبار

```vue
<!-- UserProfile.vue -->
<script setup>
const props = defineProps<{ userId: number }>()

const user = await $fetch(`/api/users/${props.userId}`)
</script>

<template>
  <h1>{{ user.name }}</h1>
  <p>{{ user.email }}</p>
</template>
```

<PlaygroundLink code="<script setup>
const props = defineProps<{ userId: number }>()
&#10;const user = await $fetch(`/api/users/${props.userId}`)
</script>
&#10;<template>
  <h1>{{ user.name }}</h1>
  <p>{{ user.email }}</p>
</template>" />

`await` على المستوى الأعلى يجعل هذا مكون إعداد غير متزامن. مُجمّع Vue يلف `<script setup>` بالكامل في دالة `async setup()`.

## الاختبار

```ts
import { describe, it, expect, vi, beforeEach } from 'vitest'
import { mount, flushPromises } from '@vue/test-utils'
import { Suspense, defineComponent, h } from 'vue'
import UserProfile from './UserProfile.vue'

function mountSuspense(component: any, props: Record<string, any> = {}) {
  return mount(
    defineComponent({
      setup() {
        return () =>
          h(Suspense, null, {
            default: () => h(component, props),
            fallback: () => h('div', 'Loading...')
          })
      }
    })
  )
}

describe('UserProfile', () => {
  beforeEach(() => {
    global.fetch = vi.fn(() =>
      Promise.resolve(
        new Response(
          JSON.stringify({ name: 'Alice', email: 'alice@example.com' })
        )
      )
    )
  })

  it('renders user data after async setup resolves', async () => {
    const wrapper = mountSuspense(UserProfile, { userId: 1 })

    // Initially shows fallback
    expect(wrapper.text()).toContain('Loading...')

    // Wait for all promises (the async setup) to resolve
    await flushPromises()

    expect(wrapper.text()).toContain('Alice')
    expect(wrapper.text()).toContain('alice@example.com')
  })

  it('can test the loading state', async () => {
    // Create a promise we control
    let resolveData: (value: any) => void
    global.fetch = vi.fn(
      () =>
        new Promise((resolve) => {
          resolveData = () =>
            resolve(
              new Response(
                JSON.stringify({ name: 'Bob', email: 'bob@test.com' })
              )
            )
        })
    )

    const wrapper = mountSuspense(UserProfile, { userId: 2 })
    expect(wrapper.text()).toContain('Loading...')

    // Resolve the fetch
    resolveData!()
    await flushPromises()

    expect(wrapper.text()).toContain('Bob')
  })
})
```

## لماذا flushPromises ضرورية

`flushPromises()` من `@vue/test-utils` تنتظر حتى تكتمل جميع المهام الصغيرة (حلول Promise). الإعداد غير المتزامن هو Promise ينتظره Vue داخلياً. بدون التدفق، التأكيدات تعمل قبل حل الإعداد:

```
mount(Suspense wrapper)
  → Suspense renders fallback
  → Async setup starts (fetch fires)

await flushPromises()
  → fetch resolves
  → Async setup completes
  → Suspense swaps fallback for default slot
  → Component renders with data
```

## اختبار حالات الخطأ مع onErrorCaptured

Suspense لا يعالج الأخطاء بنفسه. استخدم `onErrorCaptured` في الغلاف:

```ts
function mountSuspenseWithError(
  component: any,
  props: Record<string, any> = {}
) {
  const errors: Error[] = []

  const wrapper = mount(
    defineComponent({
      setup() {
        onErrorCaptured((err) => {
          errors.push(err as Error)
          return false
        })
        return () =>
          h(Suspense, null, {
            default: () => h(component, props),
            fallback: () => h('div', 'Loading...')
          })
      }
    })
  )

  return { wrapper, errors }
}

it('captures errors from async setup', async () => {
  global.fetch = vi.fn(() => Promise.reject(new Error('Not found')))

  const { errors } = mountSuspenseWithError(UserProfile, { userId: 999 })
  await flushPromises()

  expect(errors).toHaveLength(1)
  expect(errors[0].message).toBe('Not found')
})
```

## أداة مساعدة قابلة لإعادة الاستخدام

استخرج غلاف Suspense إلى أداة اختبار مساعدة:

```ts
// test/helpers.ts
import { mount, flushPromises } from '@vue/test-utils'
import { Suspense, defineComponent, h } from 'vue'

export async function mountAsync(
  component: any,
  options: { props?: Record<string, any>; global?: any } = {}
) {
  const wrapper = mount(
    defineComponent({
      setup() {
        return () =>
          h(Suspense, null, {
            default: () => h(component, options.props ?? {}),
            fallback: () => h('div', 'Loading...')
          })
      }
    }),
    { global: options.global }
  )

  await flushPromises()
  return wrapper
}
```

```ts
// Usage in tests
it('renders user data', async () => {
  const wrapper = await mountAsync(UserProfile, { props: { userId: 1 } })
  expect(wrapper.text()).toContain('Alice')
})
```

الأداة المساعدة `mountAsync` تتعامل مع لف Suspense وتدفق الوعود في استدعاء واحد، لذا تبقى الاختبارات مركزة على التأكيدات.

انظر أيضاً: [كيف يعمل Suspense؟](/ar/q/suspense) · [كيف تختبر composable يستخدم fetch؟](/ar/q/testing-composable-fetch)

## المراجع

- [Testing Async Components](https://test-utils.vuejs.org/guide/advanced/async-suspense.html) - توثيق Vue Test Utils
- [flushPromises](https://test-utils.vuejs.org/api/#flushpromises) - توثيق Vue Test Utils
