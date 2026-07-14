---
order: 95
title: 'كيف تتعامل مع الأخطاء في composables غير المتزامنة؟'
difficulty: 'intermediate'
tags: ['composables', 'error-handling', 'watchers']
summary: 'أرجع ref خطأ بجانب data و isLoading. يلتقط composable الأخطاء داخليًا ويعرضها كحالة تفاعلية.'
---

أرجع `error` ref بجانب `data` و `isLoading`. يلتقط composable الأخطاء داخليًا ويعرضها كحالة تفاعلية، حتى يتمكن المكون من عرض واجهة خطأ بدون كتل try/catch في القالب. لا تدع الأخطاء تهرب بصمت، ولا ترمِ أبدًا من composable ما لم يتوقع المستدعي ذلك صراحةً.

## النمط الأساسي

```ts
// composables/useFetchData.ts
export function useFetchData<T>(url: string) {
  const data = ref<T | null>(null)
  const error = ref<Error | null>(null)
  const isLoading = ref(false)

  async function execute() {
    isLoading.value = true
    error.value = null

    try {
      data.value = await $fetch<T>(url)
    } catch (e) {
      error.value = e instanceof Error ? e : new Error(String(e))
      data.value = null
    } finally {
      isLoading.value = false
    }
  }

  execute()

  return { data, error, isLoading, retry: execute }
}
```

```vue
<script setup>
const { data: users, error, isLoading, retry } = useFetchData<User[]>('/api/users')
</script>

<template>
  <div v-if="isLoading">Loading...</div>
  <div v-else-if="error">
    <p>Failed to load: {{ error.message }}</p>
    <button @click="retry">Try again</button>
  </div>
  <ul v-else-if="users">
    <li v-for="user in users" :key="user.id">{{ user.name }}</li>
  </ul>
</template>
```

<PlaygroundLink code="<script setup>
const { data: users, error, isLoading, retry } = useFetchData<User[]>('/api/users')
</script>
&#10;<template>
  <div v-if=&quot;isLoading&quot;>Loading...</div>
  <div v-else-if=&quot;error&quot;>
    <p>Failed to load: {{ error.message }}</p>
    <button @click=&quot;retry&quot;>Try again</button>
  </div>
  <ul v-else-if=&quot;users&quot;>
    <li v-for=&quot;user in users&quot; :key=&quot;user.id&quot;>{{ user.name }}</li>
  </ul>
</template>" />

يتعامل المكون مع ثلاث حالات (تحميل، خطأ، نجاح) بشكل تصريحي. دالة `retry` تتيح للمستخدم التعافي من الأعطال المؤقتة.

## لماذا لا ترمي؟

إذا قام composable بالرمي، ينتشر الخطأ لأعلى ويعطل إعداد المكون. لا يوجد شيء لالتقاطه ما لم يغلف المكون الاستدعاء في try/catch، مما يبطل الغرض من composable الذي يجرد المنطق غير المتزامن:

```ts
// BAD: throwing from a composable
export function useFetchData<T>(url: string) {
  const data = ref<T | null>(null)

  onMounted(async () => {
    data.value = await $fetch<T>(url) // throws on error — crashes the component
  })

  return { data }
}
```

إرجاع `error` ref يعطي المستهلك تحكمًا كاملاً في كيفية عرض الخطأ.

## مراقبة عناوين URL التفاعلية

عندما يعتمد عنوان URL على حالة تفاعلية، أعد الجلب عند التغيير وتعامل مع الأخطاء لكل طلب:

```ts
export function useFetchData<T>(url: MaybeRefOrGetter<string>) {
  const data = ref<T | null>(null)
  const error = ref<Error | null>(null)
  const isLoading = ref(false)

  async function execute() {
    const resolvedUrl = toValue(url)
    isLoading.value = true
    error.value = null

    try {
      data.value = await $fetch<T>(resolvedUrl)
    } catch (e) {
      error.value = e instanceof Error ? e : new Error(String(e))
      data.value = null
    } finally {
      isLoading.value = false
    }
  }

  watch(() => toValue(url), execute, { immediate: true })

  return { data, error, isLoading, retry: execute }
}
```

```vue
<script setup>
const userId = ref(1)
const { data: user, error } =
  useFetchData < User > (() => `/api/users/${userId.value}`)
</script>
```

<PlaygroundLink code="<script setup>
const userId = ref(1)
const { data: user, error } =
  useFetchData < User > (() => `/api/users/${userId.value}`)
</script>" />

في كل مرة يتغير `userId`، يجلب composable عنوان URL الجديد ويعيد تعيين حالة الخطأ.

## أخطاء مطبوعة لأنماط الفشل المختلفة

ميّز بين أخطاء الشبكة وأخطاء التحقق وأخطاء منطق الأعمال:

```ts
interface FetchResult<T> {
  data: Ref<T | null>
  error: Ref<FetchError | null>
  isLoading: Ref<boolean>
  retry: () => Promise<void>
}

interface FetchError {
  message: string
  status?: number
  isNetworkError: boolean
  isValidationError: boolean
}

function toFetchError(e: unknown): FetchError {
  if (e instanceof Response || (e && typeof e === 'object' && 'status' in e)) {
    const status = (e as any).status
    return {
      message: `Request failed with status ${status}`,
      status,
      isNetworkError: false,
      isValidationError: status === 422
    }
  }

  return {
    message: e instanceof Error ? e.message : String(e),
    isNetworkError: true,
    isValidationError: false
  }
}
```

```vue
<template>
  <div v-if="error?.isNetworkError">
    Check your connection.
    <button @click="retry">Retry</button>
  </div>
  <div v-else-if="error?.isValidationError">
    The submitted data was invalid.
  </div>
  <div v-else-if="error">Something went wrong: {{ error.message }}</div>
</template>
```

<PlaygroundLink code="<template>
  <div v-if=&quot;error?.isNetworkError&quot;>
    Check your connection.
    <button @click=&quot;retry&quot;>Retry</button>
  </div>
  <div v-else-if=&quot;error?.isValidationError&quot;>
    The submitted data was invalid.
  </div>
  <div v-else-if=&quot;error&quot;>Something went wrong: {{ error.message }}</div>
</template>" />

## معالجة الأخطاء العامة باستخدام onErrorCaptured

للأخطاء التي لا تستطيع composables معالجتها (أخطاء وقت التشغيل غير المتوقعة)، استخدم `onErrorCaptured` في مكون أب:

```vue
<!-- ErrorBoundary.vue -->
<script setup>
const error = (ref < Error) | (null > null)

onErrorCaptured((err) => {
  error.value = err
  return false
})
</script>

<template>
  <div v-if="error">
    <p>Something went wrong: {{ error.message }}</p>
    <button @click="error = null">Dismiss</button>
  </div>
  <slot v-else />
</template>
```

<PlaygroundLink code="<script setup>
const error = (ref < Error) | (null > null)
&#10;onErrorCaptured((err) => {
  error.value = err
  return false
})
</script>
&#10;<template>
  <div v-if=&quot;error&quot;>
    <p>Something went wrong: {{ error.message }}</p>
    <button @click=&quot;error = null&quot;>Dismiss</button>
  </div>
  <slot v-else />
</template>" />

```vue
<!-- Usage -->
<ErrorBoundary>
  <UserProfile :user-id="1" />
</ErrorBoundary>
```

<PlaygroundLink code="<ErrorBoundary>
  <UserProfile :user-id=&quot;1&quot; />
</ErrorBoundary>" />

هذا يلتقط الأخطاء من المكونات الفرعية التي تُرمى أثناء: العرض، المراقبون، خطافات دورة الحياة، معالجات الأحداث، `setup()`، خطافات التوجيه المخصص، وخطافات الانتقال. يمنع تعطل التطبيق بأكمله.

## قائمة التحقق

| الممارسة                                    | لماذا                                        |
| ------------------------------------------- | ------------------------------------------ |
| أعد `error` ref، لا ترمِ             | المستهلك يتحكم في عرض الخطأ          |
| أعد تعيين الخطأ قبل كل طلب             | الأخطاء القديمة لا تستمر عبر إعادة المحاولات |
| قدم دالة `retry`                   | تتيح للمستخدمين التعافي من الأعطال المؤقتة |
| اطبع الأخطاء حسب الفئة                     | الأخطاء المختلفة تحتاج واجهة مختلفة         |
| استخدم `onErrorCaptured` للأخطاء غير المتوقعة | يمنع تعطل التطبيق بالكامل                  |

انظر أيضًا: [كيف تبني composable لجلب البيانات؟](/ar/q/composable-data-fetching) · [ما هو composable؟](/ar/q/what-is-a-composable) · [كيف يعمل معالجة الأخطاء في Vue؟](/ar/q/error-handling)

## المراجع

- [Composables](https://vuejs.org/guide/reusability/composables.html) - Vue.js docs
- [onErrorCaptured()](https://vuejs.org/api/composition-api-lifecycle.html#onerrorcaptured) - Vue.js docs
