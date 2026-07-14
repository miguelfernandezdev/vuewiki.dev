---
order: 145
title: 'ما هي مشاكل تروية Suspense في SSR وكيف تتعامل معها؟'
difficulty: 'advanced'
tags: ['ssr', 'components', 'vueuse', 'suspense']
summary: "أثناء التروية، قد لا تكون أجزاء المكونات غير المتزامنة قد حملت بعد، مما يسبب عدم تطابق. قم بتحميل الأجزاء مسبقاً أو استخدم معالجة Suspense المدمجة في Nuxt."
---

`<Suspense>` و SSR لهما حالات حافة معروفة. المشكلة الأساسية: أثناء التروية، قد لا يكون جزء المكون غير المتزامن قد حمل بعد، لذلك يعرض العميل المحتوى الاحتياطي بينما أرسل الخادم المحتوى المُحل. هذا يخلق عدم تطابق في التروية يسبب وميضاً أو فقداناً للحالة أو أخطاء تشغيلية.

## كيف تحدث المشكلة

```
1. الخادم يحل المكون غير المتزامن، ويعرض HTML الكامل
2. المتصفح يعرض ذلك HTML فوراً
3. JavaScript يُحمل، يبدأ Vue التروية
4. جزء المكون غير المتزامن لم يُحمل بعد
5. Vue يرى Suspense مع طفل غير محل — يعرض المحتوى الاحتياطي
6. HTML الكامل يومض إلى هيكل "جارٍ التحميل..."
7. يُحمل الجزء، يُعرض المكون مرة أخرى
```

يرى المستخدم المحتوى، ثم وميض حالة التحميل، ثم المحتوى مرة أخرى.

<img src="/diagrams/en/suspense-ssr-hydration.svg" alt="مخطط تسلسل يُظهر وميض تروية Suspense: عدم تحميل الجزء غير المتزامن يسبب ظهور المحتوى الاحتياطي لفترة وجيزة" style="max-width: 100%;" />

## كود المشكلة

```vue
<script setup>
const AsyncDashboard = defineAsyncComponent(() => import('./Dashboard.vue'))
</script>

<template>
  <Suspense>
    <AsyncDashboard />
    <template #fallback>Loading...</template>
  </Suspense>
</template>
```

<PlaygroundLink code="<script setup>
const AsyncDashboard = defineAsyncComponent(() => import('./Dashboard.vue'))
</script>
&#10;<template>
  <Suspense>
    <AsyncDashboard />
    <template #fallback>Loading...</template>
  </Suspense>
</template>" />

هذا يعمل في CSR لكنه يسبب وميض تروية في SSR لأن الجزء قد لا يكون جاهزاً عند بدء التروية.

## الحل 1: استخدام async setup بدلاً من defineAsyncComponent

المكونات التي تحتوي على `await` في `<script setup>` هي غير متزامنة بطبيعتها وتعمل بشكل أفضل مع Suspense في SSR لأن Nuxt يحمل بياناتها مسبقاً أثناء عرض الخادم:

```vue
<!-- Dashboard.vue -->
<script setup>
const { data } = await useFetch('/api/dashboard')
</script>

<template>
  <div>{{ data }}</div>
</template>
```

<PlaygroundLink code="<script setup>
const { data } = await useFetch('/api/dashboard')
</script>
&#10;<template>
  <div>{{ data }}</div>
</template>" />

```vue
<!-- Parent.vue -->
<template>
  <Suspense>
    <Dashboard />
    <template #fallback><DashboardSkeleton /></template>
  </Suspense>
</template>
```

<PlaygroundLink code="<template>
  <Suspense>
    <Dashboard />
    <template #fallback><DashboardSkeleton /></template>
  </Suspense>
</template>" />

البيانات تُسلسَل في الحمولة، لذلك التروية لديها كل ما تحتاجه دون انتظار جزء منفصل.

## الحل 2: اللف مع ClientOnly

للمكونات حيث SSR ليس مهماً، تخط عرض الخادم بالكامل:

```vue
<template>
  <ClientOnly>
    <Suspense>
      <AsyncDashboard />
      <template #fallback>Loading dashboard...</template>
    </Suspense>
    <template #fallback>
      <DashboardSkeleton />
    </template>
  </ClientOnly>
</template>
```

<PlaygroundLink code="<template>
  <ClientOnly>
    <Suspense>
      <AsyncDashboard />
      <template #fallback>Loading dashboard...</template>
    </Suspense>
    <template #fallback>
      <DashboardSkeleton />
    </template>
  </ClientOnly>
</template>" />

الخادم يعرض الهيكل العظمي. العميل يُحمل ويحل المكون غير المتزامن. لا يوجد عدم تطابق تروية لأن الخادم لم يعرض المحتوى الحقيقي أبداً.

## الحل 3: Suspense منفصل لكل مكون

بدلاً من Suspense واحد يلف كل شيء، أعط كل قسم غير متزامن حدوده الخاصة:

```vue
<template>
  <div class="dashboard">
    <Suspense>
      <AsyncHeader />
      <template #fallback><HeaderSkeleton /></template>
    </Suspense>

    <Suspense>
      <AsyncStats />
      <template #fallback><StatsSkeleton /></template>
    </Suspense>

    <Suspense>
      <AsyncTable />
      <template #fallback><TableSkeleton /></template>
    </Suspense>
  </div>
</template>
```

<PlaygroundLink code="<template>
  <div class=&quot;dashboard&quot;>
    <Suspense>
      <AsyncHeader />
      <template #fallback><HeaderSkeleton /></template>
    </Suspense>
&#10;    <Suspense>
      <AsyncStats />
      <template #fallback><StatsSkeleton /></template>
    </Suspense>
&#10;    <Suspense>
      <AsyncTable />
      <template #fallback><TableSkeleton /></template>
    </Suspense>
  </div>
</template>" />

كل قسم يُحل بشكل مستقل. الجزء البطيء يؤثر فقط على حد Suspense الخاص به، وليس الصفحة بأكملها.

## الحل 4: تجنب useQuery بعد await

مع مكتبات جلب البيانات مثل TanStack Query، كل استدعاءات `useQuery` يجب أن تأتي قبل أي `await`. سياق التركيب في Vue يُفقد بعد `await`، والاستعلامات التي تُعد بعده لن تتكامل مع Suspense بشكل صحيح:

```vue
<script setup>
// All queries BEFORE await
const { data, suspense } = useQuery({
  queryKey: ['dashboard'],
  queryFn: fetchDashboard,
  staleTime: 5 * 60 * 1000
})

// Await AFTER all queries are set up
await suspense()
</script>
```

<PlaygroundLink code="<script setup>
// All queries BEFORE await
const { data, suspense } = useQuery({
  queryKey: ['dashboard'],
  queryFn: fetchDashboard,
  staleTime: 5 * 60 * 1000
})
&#10;// Await AFTER all queries are set up
await suspense()
</script>" />

إعداد `staleTime` مناسب يمنع العميل من إعادة جلب البيانات التي تم جلبها بالفعل على الخادم.

## مرجع المشكلات الشائعة

| العرض | السبب | الحل |
| -------------------------------------- | ------------------------------------------ | ----------------------------------------- |
| المحتوى يومض إلى تحميل ثم يعود | الجزء غير المتزامن غير جاهز عند التروية | استخدم async setup، أو ClientOnly |
| وميض فارغ على Safari | تحميل أبطأ للأجزاء على Safari | حمل الأجزاء الحرجة مسبقاً، استخدم الهياكل العظمية |
| تحذير "Hydration mismatch" | الخادم والعميل يعرضان محتوى مختلفاً | طابق هيكل المحتوى الاحتياطي مع مخرجات الخادم |
| البيانات تُجلب مرتين | staleTime غير مضبوط، العميل يعيد الجلب | اضبط staleTime على الاستعلامات |
| "Cannot access composable" بعد await | useQuery استُدعي بعد await | انقل كل استدعاءات composable قبل await |

انظر أيضاً: [كيف يعمل Suspense؟](/ar/q/suspense) · [ما هي المكونات غير المتزامنة؟](/ar/q/async-components)

## المراجع

- [Suspense](https://vuejs.org/guide/built-ins/suspense.html) - توثيق Vue.js
- [SSR](https://vuejs.org/guide/scaling-up/ssr.html) - توثيق Vue.js
- [Client Hydration](https://vuejs.org/guide/scaling-up/ssr.html#client-hydration) - توثيق Vue.js
