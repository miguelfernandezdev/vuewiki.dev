---
order: 101
title: 'ما هي إضافات Pinia وكيف تنشئ واحدة؟'
difficulty: 'advanced'
tags: ['state-management', 'architecture', 'pinia']
summary: 'دالة تعمل لكل إنشاء مخزن. استخدمها لإضافة حفظ في localStorage، تسجيل، خصائص مشتركة، أو أغلفة إجراءات.'
---

إضافات Pinia تتيح لك إضافة سلوك لكل مخزن بشكل عام: حفظ الحالة في localStorage، إضافة خصائص مشتركة، تغليف الإجراءات بالتسجيل، المزامنة مع أنظمة خارجية. الإضافة هي دالة تستقبل كائن سياق وتعمل مرة واحدة لكل إنشاء مخزن.

## إنشاء إضافة

الإضافة هي دالة يستدعيها Pinia لكل مخزن:

```ts
import { type PiniaPlugin } from 'pinia'

const myPlugin: PiniaPlugin = (context) => {
  // context.store  — مثيل المخزن
  // context.pinia  — مثيل Pinia الجذر
  // context.app    — مثيل تطبيق Vue
  // context.options — الخيارات الممررة إلى defineStore
}
```

سجلها قبل تركيب التطبيق:

```ts
const pinia = createPinia()
pinia.use(myPlugin)
app.use(pinia)
```

## مثال: حفظ في localStorage

```ts
function piniaLocalStorage(): PiniaPlugin {
  return ({ store }) => {
    const saved = localStorage.getItem(store.$id)
    if (saved) {
      store.$patch(JSON.parse(saved))
    }

    store.$subscribe((mutation, state) => {
      localStorage.setItem(store.$id, JSON.stringify(state))
    })
  }
}

const pinia = createPinia()
pinia.use(piniaLocalStorage())
```

كل مخزن الآن يحفظ ويستعيد حالته تلقائيًا من localStorage.

## مثال: مسجل الإجراءات

```ts
function piniaLogger(): PiniaPlugin {
  return ({ store }) => {
    store.$onAction(({ name, args, after, onError }) => {
      const start = performance.now()

      after(() => {
        const duration = (performance.now() - start).toFixed(1)
        console.log(
          `[${store.$id}] ${name}(${JSON.stringify(args)}) — ${duration}ms`
        )
      })

      onError((error) => {
        console.error(`[${store.$id}] ${name} failed:`, error)
      })
    })
  }
}
```

## إضافة خصائص لكل مخزن

أعد كائنًا من الإضافة لتوسيع جميع المخازن:

```ts
function piniaCreatedAt(): PiniaPlugin {
  return ({ store }) => {
    store.createdAt = new Date()
    return { createdAt: store.createdAt }
  }
}
```

بالنسبة لـ TypeScript، وسّع واجهة المخزن:

```ts
declare module 'pinia' {
  export interface PiniaCustomProperties {
    createdAt: Date
  }
}
```

الآن `store.createdAt` متاح ومقيد بالنوع على كل مخزن.

## إضافة حالة لكل مخزن

استخدم `ref` لإضافة حالة تفاعلية تُضمن في أدوات المطورين والتسلسل:

```ts
function piniaLoadingState(): PiniaPlugin {
  return ({ store }) => {
    const isLoading = ref(false)

    store.$onAction(({ after, onError }) => {
      isLoading.value = true
      after(() => {
        isLoading.value = false
      })
      onError(() => {
        isLoading.value = false
      })
    })

    return { isLoading }
  }
}
```

```vue
<script setup>
const userStore = useUserStore()
// isLoading متاح على كل مخزن
</script>

<template>
  <Spinner v-if="userStore.isLoading" />
</template>
```

<PlaygroundLink code="<script setup>
const userStore = useUserStore()
// isLoading is available on every store
</script>
&#10;<template>
  <Spinner v-if=&quot;userStore.isLoading&quot; />
</template>" />

## استهداف مخازن محددة

تحقق من `store.$id` أو استخدم كائن الخيارات لتطبيق المنطق بشكل انتقائي:

```ts
function piniaDebounce(): PiniaPlugin {
  return ({ store, options }) => {
    if (options.debounce) {
      return Object.keys(options.debounce).reduce(
        (debounced, action) => {
          debounced[action] = useDebounceFn(
            store[action],
            options.debounce[action]
          )
          return debounced
        },
        {} as Record<string, Function>
      )
    }
  }
}
```

```ts
defineStore('search', {
  actions: {
    search() {
      /* ... */
    }
  },
  debounce: {
    search: 300
  }
})
```

## الإضافات في Nuxt

مع `@pinia/nuxt`، سجل الإضافات في ملف إضافة Nuxt:

```ts
// plugins/pinia-persist.ts
export default defineNuxtPlugin(({ $pinia }) => {
  if (import.meta.client) {
    $pinia.use(piniaLocalStorage())
  }
})
```

## إضافات المجتمع الشائعة

| الإضافة                        | ماذا تفعل                                                                    |
| ----------------------------- | ------------------------------------------------------------------------------- |
| `pinia-plugin-persistedstate` | حفظ المخازن في localStorage/sessionStorage/cookies مع تحكم دقيق |
| `@pinia/colada`               | إدارة حالة غير متزامنة (جلب بيانات، تخزين مؤقت، إبطال)                   |

## إضافة مقابل إجراء مخزن مقابل تركيبة

| الحاجة                                                              | استخدم          |
| ----------------------------------------------------------------- | ------------ |
| سلوك مضاف إلى جميع المخازن (تسجيل، حفظ، حالة مشتركة) | إضافة       |
| منطق أعمال لمخزن واحد محدد                             | إجراء مخزن |
| منطق قابل لإعادة الاستخدام غير مرتبط بمخزن                                | تركيبة   |

انظر أيضًا: [كيف تعمل Pinia؟](/ar/q/how-pinia-works) · [ما هو Pinia Colada؟](/ar/q/pinia-colada) · [متى يجب أن تعيش الحالة في Pinia مقابل تركيبة مقابل ref محلي؟](/ar/q/pinia-vs-composable-vs-local)

## المراجع

- [الإضافات](https://pinia.vuejs.org/core-concepts/plugins.html) - وثائق Pinia
- [pinia-plugin-persistedstate](https://prazdevs.github.io/pinia-plugin-persistedstate/) - وثائق إضافة الحالة المحفوظة
- [تعريف المخازن](https://pinia.vuejs.org/core-concepts/) - وثائق Pinia
