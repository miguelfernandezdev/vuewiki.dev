---
order: 138
title: 'كيف تصمم لوحة تحكم مع عدة ويدجتات تجلب بياناتها بشكل مستقل؟'
difficulty: 'advanced'
tags:
  [
    'architecture',
    'composables',
    'performance',
    'pinia',
    'provide-inject',
    'suspense'
  ]
summary: 'كل ويدجت هي مكون مستقل مع composable خاص بها لجلب البيانات. البيانات المشتركة توضع في Pinia؛ بيانات الودجت فقط تبقى في refs محلية.'
---

يجب أن تكون كل ويدجت مكونًا مستقلاً مع composable خاص بها لجلب البيانات. تدير كل ويدجت حالة التحميل والخطأ والبيانات الخاصة بها بحيث لا تؤدي واجهة API بطيئة إلى حجب الودجات الأخرى. البيانات المشتركة توضع في مخزن Pinia؛ بيانات الودجت فقط تبقى في refs المحلية في composable. يستخدم التخطيط CSS Grid بحيث تكون الودجت خلايا شبكية متجاوبة يتم تقديمها بشكل مستقل.

## هيكل المكونات

```
DashboardPage.vue
├── SalesWidget.vue        → useSalesWidget()
├── ActivityFeed.vue       → useActivityFeed()
├── PerformanceChart.vue   → usePerformanceChart()
├── RecentOrders.vue       → useRecentOrders()
└── UserStats.vue          → useUserStats()
```

كل ويدجت مكتفية بذاتها. صفحة لوحة التحكم تقوم فقط بترتيبها في شبكة.

## Composable جلب بيانات عام

ابدأ بقاعدة قابلة لإعادة الاستخدام يمكن لجميع composables الودجت استخدامها:

```ts
// composables/useFetchData.ts
export function useFetchData<T>(url: MaybeRefOrGetter<string>) {
  const data = shallowRef<T | null>(null)
  const error = ref<Error | null>(null)
  const isLoading = ref(false)

  async function execute() {
    isLoading.value = true
    error.value = null
    try {
      const response = await fetch(toValue(url))
      if (!response.ok) throw new Error(`HTTP ${response.status}`)
      data.value = await response.json()
    } catch (e) {
      error.value = e as Error
    } finally {
      isLoading.value = false
    }
  }

  execute()

  return { data, error, isLoading, refresh: execute }
}
```

`shallowRef` مقصود هنا. بيانات الودجت عادةً ما تُستبدل بالكامل (استجابة API جديدة)، وليس تعديلها بعمق. تجنب التفاعل العميق على الكائنات الكبيرة يوفر حملًا إضافيًا.

## Composable خاص بالودجت

```ts
// composables/useSalesWidget.ts
interface SalesData {
  totalRevenue: number
  ordersToday: number
  topProduct: string
}

export function useSalesWidget() {
  const { data, error, isLoading, refresh } = useFetchData<SalesData>(
    '/api/dashboard/sales'
  )

  const formattedRevenue = computed(() => {
    if (!data.value) return '$0'
    return new Intl.NumberFormat('en-US', {
      style: 'currency',
      currency: 'USD'
    }).format(data.value.totalRevenue)
  })

  return { data, error, isLoading, refresh, formattedRevenue }
}
```

المنطق الخاص بالودجت (التنسيق، القيم المشتقة) يعيش في composable الودجت، وليس في `useFetchData` العام.

## مكون الودجت

```vue
<!-- SalesWidget.vue -->
<script setup>
const { data, error, isLoading, formattedRevenue, refresh } = useSalesWidget()
</script>

<template>
  <div class="widget">
    <div class="widget-header">
      <h3>المبيعات</h3>
      <button @click="refresh">تحديث</button>
    </div>

    <div v-if="isLoading" class="skeleton" />

    <div v-else-if="error" class="widget-error">
      <p>فشل تحميل بيانات المبيعات</p>
      <button @click="refresh">إعادة المحاولة</button>
    </div>

    <div v-else-if="data">
      <p class="metric">{{ formattedRevenue }}</p>
      <p>{{ data.ordersToday }} طلب اليوم</p>
      <p>الأفضل: {{ data.topProduct }}</p>
    </div>
  </div>
</template>
```

<PlaygroundLink code="<script setup>
const { data, error, isLoading, formattedRevenue, refresh } = useSalesWidget()
</script>
&#10;<template>
  <div class=&quot;widget&quot;>
    <div class=&quot;widget-header&quot;>
      <h3>Sales</h3>
      <button @click=&quot;refresh&quot;>Refresh</button>
    </div>
&#10;    <div v-if=&quot;isLoading&quot; class=&quot;skeleton&quot; />
&#10;    <div v-else-if=&quot;error&quot; class=&quot;widget-error&quot;>
      <p>Failed to load sales data</p>
      <button @click=&quot;refresh&quot;>Retry</button>
    </div>
&#10;    <div v-else-if=&quot;data&quot;>
      <p class=&quot;metric&quot;>{{ formattedRevenue }}</p>
      <p>{{ data.ordersToday }} orders today</p>
      <p>Top: {{ data.topProduct }}</p>
    </div>
  </div>
</template>" />

تتعامل كل ويدجت مع حالاتها الثلاث (تحميل، خطأ، بيانات) بشكل مستقل.

## تخطيط لوحة التحكم

```vue
<!-- DashboardPage.vue -->
<template>
  <div class="dashboard-grid">
    <SalesWidget />
    <ActivityFeed />
    <PerformanceChart />
    <RecentOrders />
    <UserStats />
  </div>
</template>

<style scoped>
.dashboard-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 1rem;
}
</style>
```

<PlaygroundLink code="<template>
  <div class=&quot;dashboard-grid&quot;>
    <SalesWidget />
    <ActivityFeed />
    <PerformanceChart />
    <RecentOrders />
    <UserStats />
  </div>
</template>
&#10;<style scoped>
.dashboard-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 1rem;
}
</style>" />

مكون الصفحة ليس لديه منطق جلب بيانات. هو فقط يحدد التخطيط. كل ويدجت تظهر أثناء تحميلها، بشكل مستقل عن الأخرى.

## البيانات المشتركة: مخزن Pinia

إذا كانت عدة ويدجتات تحتاج نفس البيانات (المستخدم الحالي، إعدادات الشركة، فلاتر مشتركة)، ضعها في مخزن بدلاً من جلبها في كل ويدجت:

```ts
// stores/dashboard.ts
export const useDashboardStore = defineStore('dashboard', () => {
  const dateRange = ref({ from: startOfWeek(), to: new Date() })
  const currentUser = ref<User | null>(null)

  async function loadUser() {
    currentUser.value = await fetch('/api/me').then((r) => r.json())
  }

  return { dateRange, currentUser, loadUser }
})
```

```ts
// composables/useSalesWidget.ts
export function useSalesWidget() {
  const store = useDashboardStore()

  const url = computed(
    () =>
      `/api/dashboard/sales?from=${store.dateRange.from.toISOString()}&to=${store.dateRange.to.toISOString()}`
  )

  const { data, error, isLoading, refresh } = useFetchData<SalesData>(url)

  return { data, error, isLoading, refresh }
}
```

عندما يغير المستخدم نطاق التاريخ في المخزن، كل ويدجت تعتمد عليه تعيد الجلب تلقائيًا من خلال URL المحسوب.

## الحفاظ على حداثة البيانات

تحتاج الودجت إلى استراتيجية تحديث. ثلاثة خيارات حسب حالة الاستخدام:

```ts
// الخيار 1: زر تحديث يدوي (موضح أعلاه)

// الخيار 2: استقصاء دوري
export function useSalesWidget() {
  const { data, error, isLoading, refresh } = useFetchData<SalesData>(
    '/api/dashboard/sales'
  )

  const interval = setInterval(refresh, 30_000)
  onUnmounted(() => clearInterval(interval))

  return { data, error, isLoading, refresh }
}

// الخيار 3: WebSocket للتحديثات الفورية
export function useActivityFeed() {
  const activities = ref<Activity[]>([])

  const ws = new WebSocket('wss://api.example.com/activity')
  ws.onmessage = (event) => {
    activities.value.unshift(JSON.parse(event.data))
  }
  onUnmounted(() => ws.close())

  return { activities }
}
```

## بديل Suspense

بدلاً من إدارة كل ويدجت لحالة التحميل الخاصة بها، يمكنك استخدام `Suspense` مع إعداد async:

```vue
<!-- DashboardPage.vue -->
<template>
  <div class="dashboard-grid">
    <Suspense v-for="Widget in widgets" :key="Widget.name">
      <component :is="Widget" />
      <template #fallback>
        <WidgetSkeleton />
      </template>
    </Suspense>
  </div>
</template>
```

<PlaygroundLink code="<template>
  <div class=&quot;dashboard-grid&quot;>
    <Suspense v-for=&quot;Widget in widgets&quot; :key=&quot;Widget.name&quot;>
      <component :is=&quot;Widget&quot; />
      <template #fallback>
        <WidgetSkeleton />
      </template>
    </Suspense>
  </div>
</template>" />

كل حد `Suspense` مستقل، لذا الودجت لا تزال تحمل بوتيرتها الخاصة. يظهر الهيكل العظمي بينما يتم حل الإعداد async.

## ملخص قرارات البنية

| القرار              | بيانات الودجت فقط                     | البيانات المشتركة                     |
| ------------------- | ------------------------------------- | ------------------------------------- |
| مكان التخزين        | ref محلي في composable                | مخزن Pinia                            |
| من يقوم بالجلب     | Composable الودجت                     | إجراء المخزن                          |
| عمق التفاعل         | `shallowRef` (استبدال كامل)           | `ref` أو `shallowRef`                |
| استراتيجية التحديث  | لكل ويدجت (استقصاء، يدوي، WebSocket)  | إجراء المخزن يشغل كل التابعين         |
| معالجة الأخطاء      | لكل ويدجت (حالة خطأ محلية)            | على مستوى المخزن أو لكل ويدجت         |

انظر أيضًا: [ما هي المكونات غير المتزامنة؟](/ar/q/async-components) · [كيف يعمل provide/inject؟](/ar/q/provide-inject) · [ما هي المكونات الديناميكية و KeepAlive؟](/ar/q/dynamic-components-keepalive)

## المراجع

- [defineAsyncComponent()](https://vuejs.org/api/general.html#defineasynccomponent) - وثائق Vue.js
- [Provide / Inject](https://vuejs.org/guide/components/provide-inject.html) - وثائق Vue.js
- [المكونات الديناميكية](https://vuejs.org/guide/essentials/component-basics.html#dynamic-components) - وثائق Vue.js
