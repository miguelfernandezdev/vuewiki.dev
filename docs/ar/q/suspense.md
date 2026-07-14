---
order: 41
title: 'كيف يعمل Suspense مع المكونات غير المتزامنة؟'
difficulty: 'intermediate'
tags: ['components', 'slots', 'suspense', 'teleport']
summary: '<Suspense> يعرض محتوى احتياطياً بينما تُحل الأطفال غير المتزامنة. يعمل مع defineAsyncComponent والمكونات التي تحتوي على async setup().'
---

`<Suspense>` هو مكون مدمج يعرض محتوى احتياطياً بينما تُحل أطفاله غير المتزامنين. يعمل مع نوعين من التبعيات غير المتزامنة: المكونات غير المتزامنة (`defineAsyncComponent`) والمكونات التي تحتوي على `async setup()`.

## الاستخدام الأساسي

```vue
<template>
  <Suspense>
    <!-- Default slot: the async content -->
    <AsyncDashboard />

    <!-- Fallback slot: shown while loading -->
    <template #fallback>
      <LoadingSkeleton />
    </template>
  </Suspense>
</template>
```

<PlaygroundLink code="<template>
  <Suspense>
&#10;    <AsyncDashboard />
&#10;    <template #fallback>
      <LoadingSkeleton />
    </template>
  </Suspense>
</template>" />

`Suspense` ينتظر حتى تُحل جميع التبعيات غير المتزامنة داخل الفتحة الافتراضية قبل التبديل من المحتوى الاحتياطي إلى المحتوى الحقيقي.

## الإعداد غير المتزامن

المكون الذي يحتوي على `async setup()` (باستخدام `await` على المستوى الأعلى في `<script setup>`) يصبح تلقائياً تابعاً لـ Suspense:

```vue
<!-- UserProfile.vue -->
<script setup>
const user = await fetchUser() // top-level await
const posts = await fetchPosts(user.id)
</script>

<template>
  <h1>{{ user.name }}</h1>
  <PostList :posts="posts" />
</template>
```

<PlaygroundLink code="<script setup>
const user = await fetchUser() // top-level await
const posts = await fetchPosts(user.id)
</script>
&#10;<template>
  <h1>{{ user.name }}</h1>
  <PostList :posts=&quot;posts&quot; />
</template>" />

```vue
<!-- Parent.vue -->
<template>
  <Suspense>
    <UserProfile />
    <template #fallback>Loading profile...</template>
  </Suspense>
</template>
```

<PlaygroundLink code="<template>
  <Suspense>
    <UserProfile />
    <template #fallback>Loading profile...</template>
  </Suspense>
</template>" />

## جذر واحد في كل فتحة

Suspense يتتبع طفلاً واحداً مباشراً لكل فتحة. لف عناصر متعددة:

```vue
<template>
  <Suspense>
    <div>
      <AsyncHeader />
      <AsyncContent />
    </div>

    <template #fallback>
      <div>
        <LoadingSpinner />
        <p>Loading...</p>
      </div>
    </template>
  </Suspense>
</template>
```

<PlaygroundLink code="<template>
  <Suspense>
    <div>
      <AsyncHeader />
      <AsyncContent />
    </div>
&#10;    <template #fallback>
      <div>
        <LoadingSpinner />
        <p>Loading...</p>
      </div>
    </template>
  </Suspense>
</template>" />

## المهلة لإعادة التشغيل

عندما يكون Suspense قد حُل بالفعل ويبدأ عمل غير متزامن جديد (مثلاً، تبديل المشاهدات)، يبقى المحتوى القديم مرئياً حتى تنقضي المهلة. اضبط `timeout` للتحكم في وقت ظهور المحتوى الاحتياطي مجدداً:

```vue
<template>
  <!-- Show fallback after 200ms if the new view hasn't resolved -->
  <Suspense :timeout="200">
    <component :is="currentView" :key="currentView" />
    <template #fallback>Loading...</template>
  </Suspense>
</template>
```

<PlaygroundLink code="<template>
&#10;  <Suspense :timeout=&quot;200&quot;>
    <component :is=&quot;currentView&quot; :key=&quot;currentView&quot; />
    <template #fallback>Loading...</template>
  </Suspense>
</template>" />

## أحداث Suspense

تتبع حالة التحميل برمجياً باستخدام `@pending` و `@resolve` و `@fallback`:

```vue
<script setup>
import { ref } from 'vue'
const isLoading = ref(false)
</script>

<template>
  <ProgressBar v-if="isLoading" />

  <Suspense @pending="isLoading = true" @resolve="isLoading = false">
    <AsyncPage />
    <template #fallback><PageSkeleton /></template>
  </Suspense>
</template>
```

<PlaygroundLink code="<script setup>
import { ref } from 'vue'
const isLoading = ref(false)
</script>
&#10;<template>
  <ProgressBar v-if=&quot;isLoading&quot; />
&#10;  <Suspense @pending=&quot;isLoading = true&quot; @resolve=&quot;isLoading = false&quot;>
    <AsyncPage />
    <template #fallback><PageSkeleton /></template>
  </Suspense>
</template>" />

## التداخل مع RouterView و Transition و KeepAlive

ترتيب التداخل الصحيح هو RouterView، ثم Transition، ثم KeepAlive، ثم Suspense:

```vue
<template>
  <RouterView v-slot="{ Component }">
    <Transition mode="out-in">
      <KeepAlive>
        <Suspense>
          <component :is="Component" />
          <template #fallback>Loading...</template>
        </Suspense>
      </KeepAlive>
    </Transition>
  </RouterView>
</template>
```

<PlaygroundLink code="<template>
  <RouterView v-slot=&quot;{ Component }&quot;>
    <Transition mode=&quot;out-in&quot;>
      <KeepAlive>
        <Suspense>
          <component :is=&quot;Component&quot; />
          <template #fallback>Loading...</template>
        </Suspense>
      </KeepAlive>
    </Transition>
  </RouterView>
</template>" />

## Suspense لا يزال تجريبياً

Suspense لا يزال واجهة برمجة تجريبية. يعمل، لكن الواجهة قد تتغير في الإصدارات المستقبلية. في الإنتاج، اجعل حدود Suspense ضئيلة ووثق أين تستخدمها.

انظر أيضاً: [ما هي المكونات غير المتزامنة؟](/ar/q/async-components) · [ما هي Teleport و Fragments و Suspense؟](/ar/q/teleport-fragments-suspense) · [كيف يعمل معالجة الأخطاء؟](/ar/q/error-handling)

## المراجع

- [Suspense](https://vuejs.org/guide/built-ins/suspense.html) - توثيق Vue.js
- [Async Components](https://vuejs.org/guide/components/async.html) - توثيق Vue.js
