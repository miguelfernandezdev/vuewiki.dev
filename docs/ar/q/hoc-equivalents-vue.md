---
order: 60
title: 'ما هي مكافئات المكونات عالية المستوى (HOC) في Vue؟'
difficulty: 'advanced'
tags: ['composition-api', 'architecture', 'vueuse', 'watchers', 'slots']
summary: 'لا تستخدم Vue مفهوم HOC. الـ Composables تحل محلها لإعادة استخدام المنطق، والمكونات غير التقديمية (عبر slots) لأنماط المنطق والعرض.'
---

في React، المكون عالي المستوى (HOC) هو دالة تأخذ مكونًا وتعيد مكونًا جديدًا بسلوك مضاف. لا تستخدم Vue هذا النمط لأن [Composition API](https://vuejs.org/guide/extras/composition-api-faq.html) يحل نفس المشكلة بشكل مباشر أكثر. مكافئات Vue هي composables (لإعادة استخدام المنطق) والمكونات غير التقديمية (للمنطق مع عرض قائم على slots). كلاهما يتجنب مشاكل تداخل المغلفات، وتضارب الخصائص، وصعوبة التصحيح التي تسببها HOC.

## ما الذي تحله HOC

الحاجة الأساسية هي مشاركة المنطق عبر المكونات دون تكرار الكود. على سبيل المثال، إضافة سلوك "تحميل + خطأ + بيانات" لأي مكون يجلب البيانات، أو إدخال فحوصات الصلاحيات.

في مكونات React الفئوية (قبل hooks)، كانت HOC هي الطريقة الوحيدة للقيام بذلك. في Vue، كان لدى Options API mixins لنفس الغرض، وكانت لديهم مشاكل مشابهة: تضارب الأسماء، مصادر بيانات غير واضحة، تبعيات ضمنية.

## Composables: البديل الأساسي

الـ composable هو دالة تستخدم واجهات برمجة التفاعل في Vue وتعيد حالة تفاعلية. المكونات تستدعيها مباشرة في `setup()`:

```ts
// composables/useFetch.ts
export function useFetch<T>(url: MaybeRefOrGetter<string>) {
  const data = ref<T | null>(null)
  const error = ref<Error | null>(null)
  const isLoading = ref(false)

  async function execute() {
    isLoading.value = true
    error.value = null
    try {
      const response = await fetch(toValue(url))
      data.value = await response.json()
    } catch (e) {
      error.value = e as Error
    } finally {
      isLoading.value = false
    }
  }

  watch(() => toValue(url), execute, { immediate: true })

  return { data, error, isLoading, execute }
}
```

```vue
<!-- UserList.vue -->
<script setup>
const { data: users, isLoading, error } = useFetch<User[]>('/api/users')
</script>

<template>
  <p v-if="isLoading">جارٍ التحميل...</p>
  <p v-else-if="error">{{ error.message }}</p>
  <ul v-else>
    <li v-for="user in users" :key="user.id">{{ user.name }}</li>
  </ul>
</template>
```

<PlaygroundLink code="<script setup>
const { data: users, isLoading, error } = useFetch<User[]>('/api/users')
</script>
&#10;<template>
  <p v-if=&quot;isLoading&quot;>Loading...</p>
  <p v-else-if=&quot;error&quot;>{{ error.message }}</p>
  <ul v-else>
    <li v-for=&quot;user in users&quot; :key=&quot;user.id&quot;>{{ user.name }}</li>
  </ul>
</template>" />

```vue
<!-- ProductList.vue — نفس composable، مكون مختلف -->
<script setup>
const { data: products, isLoading } = useFetch<Product[]>('/api/products')
</script>
```

<PlaygroundLink code="<script setup>
const { data: products, isLoading } = useFetch<Product[]>('/api/products')
</script>" />

لا يوجد مكون مغلف. لا خصائص مخفية. كل مكون يستدعي `useFetch` بشكل صريح ويقرر ماذا يفعل بالحالة المُعادة.

## المكونات غير التقديمية: المنطق + عرض slot

عندما تحتاج لمشاركة كل من المنطق وهيكل القالب، يوفر المكون غير التقديمي المنطق من خلال scoped slot:

```vue
<!-- FetchProvider.vue -->
<script setup lang="ts" generic="T">
const props = defineProps<{ url: string }>()
const { data, error, isLoading } = useFetch<T>(props.url)
</script>

<template>
  <slot :data="data" :error="error" :is-loading="isLoading" />
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot; generic=&quot;T&quot;>
const props = defineProps<{ url: string }>()
const { data, error, isLoading } = useFetch<T>(props.url)
</script>
&#10;<template>
  <slot :data=&quot;data&quot; :error=&quot;error&quot; :is-loading=&quot;isLoading&quot; />
</template>" />

```vue
<!-- الاستخدام -->
<FetchProvider url="/api/users" v-slot="{ data: users, isLoading }">
  <p v-if="isLoading">جارٍ التحميل...</p>
  <ul v-else>
    <li v-for="user in users" :key="user.id">{{ user.name }}</li>
  </ul>
</FetchProvider>
```

<PlaygroundLink code="<FetchProvider url=&quot;/api/users&quot; v-slot=&quot;{ data: users, isLoading }&quot;>
  <p v-if=&quot;isLoading&quot;>Loading...</p>
  <ul v-else>
    <li v-for=&quot;user in users&quot; :key=&quot;user.id&quot;>{{ user.name }}</li>
  </ul>
</FetchProvider>" />

المكون ليس لديه قالب خاص به. يوفر المنطق من خلال slot، والمستهلك يقرر كيفية العرض. هذا مشابه لنمط render props في React.

## لماذا HOC مشكلة في Vue

يمكنك تقنيًا كتابة HOC في Vue:

```ts
import { h } from 'vue'

function withAuth(WrappedComponent) {
  return defineComponent({
    setup(props, { attrs, slots }) {
      const { isAuthenticated } = useAuth()

      return () => {
        if (!isAuthenticated.value) return h('p', 'غير مصرح')
        return h(WrappedComponent, attrs, slots)
      }
    }
  })
}

const ProtectedDashboard = withAuth(Dashboard)
```

هذا يعمل، لكن لديه مشاكل:

```vue
<!-- شجرة المكونات تظهر ProtectedDashboard > Dashboard -->
<!-- في DevTools، المغلف يخفي المكون الحقيقي -->
<!-- الخصائص يجب أن تمر عبر المغلف يدويًا -->
<!-- TypeScript لا يستطيع استنتاج خصائص المكون المغلف -->
```

<PlaygroundLink code="" />

نسخة composable أبسط وليس لديها أي من هذه المشكلات:

```vue
<script setup>
const { isAuthenticated } = useAuth()
</script>

<template>
  <Dashboard v-if="isAuthenticated" />
  <p v-else>غير مصرح</p>
</template>
```

<PlaygroundLink code="<script setup>
const { isAuthenticated } = useAuth()
</script>
&#10;<template>
  <Dashboard v-if=&quot;isAuthenticated&quot; />
  <p v-else>Not authorized</p>
</template>" />

## Composables مقابل المكونات غير التقديمية مقابل HOC

|               | Composable                | المكون غير التقديمي  | HOC                         |
| ------------- | ------------------------- | --------------------- | --------------------------- |
| يعيد استخدام  | المنطق فقط                | المنطق + قالب slot    | المنطق + التغليف            |
| طريقة الاستهلاك | استدعاء دالة في setup    | `<Component v-slot>`  | يغلف تعريف المكون           |
| الخصائص مرئية | قيم إرجاع صريحة          | خصائص scoped slot     | مخفية، تمرر عبر             |
| TypeScript    | استنتاج كامل              | استنتاج كامل          | استنتاج ضعيف                |
| DevTools      | لا تداخل إضافي            | مكون إضافي واحد       | مكون إضافي واحد لكل HOC    |
| قابلية الدمج | استدعاء composables متعددة | التداخل يصبح مطولًا   | التداخل يصبح عميقًا         |
| أسلوب Vue    | النمط الأساسي             | مفيد للمكتبات         | تجنب                        |

## متى تستخدم كل منها

**Composables** تغطي 90% من حالات إعادة استخدام المنطق. استخدمها لجلب البيانات، التحقق من صحة النماذج، المؤقتات، مستمعي الأحداث، واجهات برمجة المتصفح، إدارة الحالة.

**المكونات غير التقديمية** تعمل بشكل جيد في مكتبات المكونات حيث تريد توفير سلوك مع إمكانية تخصيص العرض. أمثلة: مكتبات واجهات المستخدم بدون تصميم، مزودات جداول البيانات، مغلفات حقول النماذج.

**HOC** ليس لها حالة استخدام موصى بها في Vue 3. إذا كنت قادمًا من React وتفكر في استخدام HOC، استخدم composable بدلاً من ذلك.

انظر أيضًا: [ما هو composable؟](/ar/q/what-is-a-composable) · [ما الفرق بين Composition API و React Hooks؟](/ar/q/composition-api-vs-react-hooks)

## المراجع

- [Composables](https://vuejs.org/guide/reusability/composables.html) - توثيق Vue.js
- [Composition API FAQ](https://vuejs.org/guide/extras/composition-api-faq.html) - توثيق Vue.js
- [Components: Slots](https://vuejs.org/guide/components/slots.html) - توثيق Vue.js
