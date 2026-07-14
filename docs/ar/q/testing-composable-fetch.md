---
order: 117
title: 'كيف تختبر composable يجلب البيانات؟'
difficulty: 'advanced'
tags: ['testing', 'composables', 'vitest', 'vueuse']
summary: 'قم بمحاكاة fetch أو $fetch باستخدام vi.fn()، استدعِ composable، انتظر promise، واختبر ضد المراجع التفاعلية المُعادة (data، error، isLoading).'
---

```ts
import { describe, it, expect, vi, beforeEach } from 'vitest'
import { useFetch } from '../useFetch'
import { flushPromises } from '@vue/test-utils'

// Mock global fetch
const mockFetch = vi.fn()
global.fetch = mockFetch

describe('useFetch', () => {
  beforeEach(() => {
    mockFetch.mockReset()
  })

  it('fetches data successfully', async () => {
    mockFetch.mockResolvedValueOnce({
      ok: true,
      json: () => Promise.resolve({ name: 'John' })
    })

    const { data, loading, error } = useFetch('/api/user')

    expect(loading.value).toBe(true)
    await flushPromises()

    expect(loading.value).toBe(false)
    expect(data.value).toEqual({ name: 'John' })
    expect(error.value).toBeNull()
  })

  it('handles errors', async () => {
    mockFetch.mockResolvedValueOnce({
      ok: false,
      status: 404
    })

    const { data, error } = useFetch('/api/missing')
    await flushPromises()

    expect(data.value).toBeNull()
    expect(error.value).toContain('404')
  })
})
```

انظر أيضاً: [كيف تبني composable لجلب البيانات؟](/ar/q/composable-data-fetching) · [كيف تختبر composable بمؤقتات وهمية؟](/ar/q/test-composable-fake-timers)

## المراجع

- [Testing Composables](https://vuejs.org/guide/reusability/composables.html#testing-composables) - توثيق Vue.js
- [vi.fn](https://vitest.dev/api/vi.html#vi-fn) - توثيق Vitest
