---
order: 122
title: 'كيف تحسن أداء تطبيق Vue؟'
difficulty: 'advanced'
tags: ['performance', 'vite', 'watchers', 'slots']
summary: 'قس أولاً، ثم أصلح: التحميل البطيء، v-once/v-memo، shallowRef للبيانات الكبيرة، القوائم الافتراضية، تقسيم الكود. لا تحسن أبدًا بدون تحديد.'
---

تحسين الأداء ليس قائمة حيل تطبقها مقدمًا. إنه دورة: **قس → حدد الاختناق → أصلحه → قس مرة أخرى**. استخدم Vue DevTools وعلامة التبويب Performance في المتصفح و Lighthouse لتجد أين يذهب الوقت الفعلي قبل تغيير أي كود.

## تحسينات التقديم

نظام التفاعل في Vue فعال بطبيعته، لكنه لا يستطيع معرفة أي أجزاء من شجرة المكونات الخاصة بك ديناميكية حقًا وأيها ليست كذلك. هذه التوجيهات و APIs تعطي المحول البرمجي ووقت التشغيل تلميحات لتخطي العمل غير الضروري.

### `v-once` للمحتوى الثابت

`v-once` يعرض العنصر أو المكون مرة واحدة بالضبط ثم يزيله تمامًا من تتبع تفاعل Vue. DOM الافتراضي لن يفرقه أبدًا مرة أخرى. استخدمه للمحتوى الثابت حقًا طوال عمر الصفحة: تذييلات قانونية، نص صفحات عن، أيقونات.

```vue
<template>
  <!-- يُعرض مرة واحدة، لا يُفرق مرة أخرى -->
  <footer v-once>
    <p>© 2024 Acme Corp. جميع الحقوق محفوظة.</p>
  </footer>
</template>
```

<PlaygroundLink code="<template>
&#10;  <footer v-once>
    <p>© 2024 Acme Corp. All rights reserved.</p>
  </footer>
</template>" />

### `v-memo` لعناصر القائمة التي نادرًا ما تتغير

`v-memo` يقبل مصفوفة تبعيات، بنفس طريقة عمل `useMemo` في React. Vue يتخطى إعادة تقديم الشجرة الفرعية عندما تكون كل قيمة في تلك المصفوفة هي نفسها كما في آخر تقديم. هذا مفيد بشكل خاص داخل حلقات `v-for` حيث يتغير جزء صغير فقط من العناصر في كل تحديث.

```vue
<script setup lang="ts">
interface Item {
  id: number
  label: string
}

defineProps<{
  items: Item[]
  selectedId: number
}>()
</script>

<template>
  <ul>
    <li v-for="item in items" :key="item.id" v-memo="[item.id === selectedId]">
      {{ item.label }}
    </li>
  </ul>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
interface Item {
  id: number
  label: string
}
&#10;defineProps<{
  items: Item[]
  selectedId: number
}>()
</script>
&#10;<template>
  <ul>
    <li v-for=&quot;item in items&quot; :key=&quot;item.id&quot; v-memo=&quot;[item.id === selectedId]&quot;>
      {{ item.label }}
    </li>
  </ul>
</template>" />

مع 1,000 عنصر في القائمة، اختيار صف مختلف يؤدي إلى إعادة تقديم Vue فقط للصفين اللذين تغيرت قيمة `v-memo` الخاصة بهما، وليس كل 1,000.

### `shallowRef` و `shallowReactive` للكائنات الكبيرة

افتراضيًا، `ref()` و `reactive()` يجعلان كل خاصية متداخلة تفاعلية. لكائن إعدادات بمئات المفاتيح، أو هيكل بيانات يقرأ بكثافة تستقبله من API ولا تطوّره بعمق أبدًا، هذا هدر لأن Vue يجتاز الكائن بأكمله عند التهيئة لإرفاق التتبع. `shallowRef` و `shallowReactive` يجعلان فقط المستوى الأعلى تفاعليًا، وهو كافٍ عندما تستبدل الكائن بالكامل بدلاً من طفرة الخصائص المتداخلة.

```vue
<script setup lang="ts">
import { shallowRef } from 'vue'

interface Config {
  theme: string
  locale: string
  featureFlags: Record<string, boolean>
  // ... ربما مئات المفاتيح الأخرى
}

const config = shallowRef<Config>({
  theme: 'dark',
  locale: 'ar',
  featureFlags: {}
})

function updateConfig(next: Config) {
  // استبدال الـ ref على المستوى الأعلى يُ trigger التفاعل بشكل صحيح
  config.value = next
}
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
import { shallowRef } from 'vue'
&#10;interface Config {
  theme: string
  locale: string
  featureFlags: Record<string, boolean>
  // ... potentially hundreds more keys
}
&#10;const config = shallowRef<Config>({
  theme: 'dark',
  locale: 'en',
  featureFlags: {}
})
&#10;function updateConfig(next: Config) {
  // Replacing the top-level ref triggers reactivity correctly
  config.value = next
}
</script>" />

### تخزين computed مقابل استدعاء دالة بشكل متكرر

خاصية `computed` مخزنة: Vue يُقيّم الدالة مرة واحدة ويعيد النتيجة المخزنة في كل وصول لاحق حتى تتغير إحدى تبعياتها التفاعلية. استدعاء الدالة ليس له تخزين مؤقت؛ يعمل في كل تقديم. إذا كان لديك عملية ترشيح أو فرز مكلفة لا تحتاج إلى العمل في كل ضغطة مفتاح، اجعلها `computed`، وليس دالة.

```vue
<script setup lang="ts">
import { ref, computed } from 'vue'

const items = ref<string[]>(['موز', 'تفاح', 'كرز'])

// يعمل مرة واحدة، مخزن حتى تتغير `items`
const sortedItems = computed(() => [...items.value].sort())

// يعمل في كل تقديم — لا تخزين
function getSortedItems() {
  return [...items.value].sort()
}
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
import { ref, computed } from 'vue'
&#10;const items = ref<string[]>(['banana', 'apple', 'cherry'])
&#10;// Runs once, cached until `items` changes
const sortedItems = computed(() => [...items.value].sort())
&#10;// Runs on every render — no caching
function getSortedItems() {
  return [...items.value].sort()
}
</script>" />

## تحسينات التحميل

أداء التقديم مهم فقط بمجرد أن يكون التطبيق في المتصفح. الوصول إليه بشكل أسرع عن طريق شحن كود JavaScript أقل في المسار الحرج غالبًا ما يكون حيث تأتي أكبر المكاسب.

### تقسيم الكود على مستوى المسار

كل مسار ليس مسار الدخول يمكن تحميله بتكاسل. Vite (و webpack) يقسم هذه إلى أجزاء منفصلة يتم جلبها فقط عندما ينتقل المستخدم إلى ذلك المسار. بناء الجملة هو استيراد ديناميكي يعيد مكونًا.

```ts
// router/index.ts
import { createRouter, createWebHistory } from 'vue-router'

const router = createRouter({
  history: createWebHistory(),
  routes: [
    {
      path: '/',
      component: () => import('@/views/HomeView.vue')
    },
    {
      path: '/dashboard',
      // هذا الجزء يُجلب فقط عندما ينتقل المستخدم إلى /dashboard
      component: () => import('@/views/DashboardView.vue')
    },
    {
      path: '/settings',
      component: () => import('@/views/SettingsView.vue')
    }
  ]
})

export default router
```

### `defineAsyncComponent` للمكونات الثقيلة

يمكنك تطبيق نفس نمط التحميل البطيء على المكونات الفردية، وليس فقط المسارات. محرر نصوص منسق أو عارض PDF أو مكتبة رسوم بيانية قد تضيف مئات الكيلوبايتات إلى حزمة الخاص بك. `defineAsyncComponent` يؤجل التحميل حتى يتم عرض المكون فعليًا.

```vue
<script setup lang="ts">
import { defineAsyncComponent } from 'vue'

const RichTextEditor = defineAsyncComponent(
  () => import('@/components/RichTextEditor.vue')
)

const ChartWidget = defineAsyncComponent({
  loader: () => import('@/components/ChartWidget.vue'),
  loadingComponent: LoadingSpinner,
  errorComponent: ErrorDisplay,
  delay: 200, // إظهار مؤشر التحميل فقط بعد 200ms
  timeout: 5000
})
</script>

<template>
  <RichTextEditor v-if="isEditing" />
  <ChartWidget />
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
import { defineAsyncComponent } from 'vue'
&#10;const RichTextEditor = defineAsyncComponent(
  () => import('@/components/RichTextEditor.vue')
)
&#10;const ChartWidget = defineAsyncComponent({
  loader: () => import('@/components/ChartWidget.vue'),
  loadingComponent: LoadingSpinner,
  errorComponent: ErrorDisplay,
  delay: 200, // Show loading spinner only after 200ms
  timeout: 5000
})
</script>
&#10;<template>
  <RichTextEditor v-if=&quot;isEditing&quot; />
  <ChartWidget />
</template>" />

### التhydration البطيء في Nuxt

في Nuxt، إضافة بادئة `Lazy` للمكون تؤجل JavaScript الخاص به حتى يدخل المكون نطاق الرؤية (أو عند الحاجة). المكون لا يزال مقدَّمًا من الخادم كـ HTML، لكن التhydration من جانب العميل (وهو ما يجعله تفاعليًا) يتم تأجيله. هذا يحسن بشكل مباشر وقت التفاعل في الصفحات ذات المحتوى الثقيل.

```vue
<template>
  <!-- يتم التhydration فورًا -->
  <HeroSection />

  <!-- يتم تأجيل التhydration حتى الحاجة للمكون -->
  <LazyCommentSection />
  <LazyRecommendedArticles />
</template>
```

<PlaygroundLink code="<template>
&#10;  <HeroSection />
&#10;  <LazyCommentSection />
  <LazyRecommendedArticles />
</template>" />

## أداء القائمة

القوائم الطويلة هي واحدة من أكثر مشاكل الأداء توقعًا في تطبيقات الواجهة الأمامية. إذا عرضت 1,000 عنصر `<li>` في DOM، يجب على المتصفح تخطيط وطلاء كل 1,000، حتى تلك خارج الشاشة. التمرير الافتراضي يصلح هذا عن طريق عرض فقط الصفوف المرئية في نافذة الرؤية في أي وقت (عادة 20-50 عنصرًا)، مع إعادة تدوير عُقد DOM أثناء تمرير المستخدم.

بالنسبة لـ Vue، [vue-virtual-scroller](https://github.com/Akryum/vue-virtual-scroller) و [@tanstack/virtual](https://tanstack.com/virtual/latest) هما الخياران الشائعان. المبدأ هو نفسه: تمرر مصفوفة البيانات الكاملة، المكتبة تحسب أي شريحة مرئية، وتلك العناصر فقط موجودة في DOM.

```vue
<script setup lang="ts">
import { RecycleScroller } from 'vue-virtual-scroller'
import 'vue-virtual-scroller/dist/vue-virtual-scroller.css'

interface User {
  id: number
  name: string
  email: string
}

defineProps<{ users: User[] }>()
</script>

<template>
  <RecycleScroller
    :items="users"
    :item-size="56"
    key-field="id"
    v-slot="{ item }"
  >
    <UserRow :user="item" />
  </RecycleScroller>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
import { RecycleScroller } from 'vue-virtual-scroller'
import 'vue-virtual-scroller/dist/vue-virtual-scroller.css'
&#10;interface User {
  id: number
  name: string
  email: string
}
&#10;defineProps<{ users: User[] }>()
</script>
&#10;<template>
  <RecycleScroller
    :items=&quot;users&quot;
    :item-size=&quot;56&quot;
    key-field=&quot;id&quot;
    v-slot=&quot;{ item }&quot;
  >
    <UserRow :user=&quot;item&quot; />
  </RecycleScroller>
</template>" />

**استقرار الخصائص** هو نمط ذو صلة. عندما تمرر قيمًا محسوبة إلى عنصر قائمة تتغير في كل إعادة تقديم للأصل، كل عنصر يعيد التقديم أيضًا، حتى عندما لم تتغير بياناته الخاصة. فضّل تمرير القيمة المنطقية المشتقة مباشرة:

```vue
<!-- غير مستقر: تغييرات خاصية `activeId` تسبب إعادة تقديم جميع العناصر -->
<UserRow
  v-for="user in users"
  :key="user.id"
  :user="user"
  :active-id="activeId"
/>

<!-- مستقر: فقط العنصر الذي تتغير قيمة `active` الخاصة به يعيد التقديم -->
<UserRow
  v-for="user in users"
  :key="user.id"
  :user="user"
  :active="user.id === activeId"
/>
```

<PlaygroundLink code="<UserRow
  v-for=&quot;user in users&quot;
  :key=&quot;user.id&quot;
  :user=&quot;user&quot;
  :active-id=&quot;activeId&quot;
/>
&#10;<UserRow
  v-for=&quot;user in users&quot;
  :key=&quot;user.id&quot;
  :user=&quot;user&quot;
  :active=&quot;user.id === activeId&quot;
/>" />

## أداء التفاعل

نظام التفاعل في Vue له تكلفة تتناسب مع عدد التبعيات التفاعلية التي تنشئها ومدى تكرار تغيرها. بعض الإرشادات:

**فضّل `computed` على `watch`.** `watch` يشغل تأثيرات جانبية ويصعب على Vue تحسينه. `computed` هو قيمة مشتقة بحتة يُعاد حسابها فقط عندما تتغير مدخلاتها. معظم تحويلات البيانات تنتمي إلى `computed`.

**لا تجعل كل شيء تفاعليًا.** البيانات التي تقرأها فقط ولا تطوّرها أبدًا (جداول بحث، خرائط تعداد، ترجمات ثابتة) لا تحتاج إلى أن تكون تفاعلية على الإطلاق. أعلنها كـ `const` عادي، أو جمدها باستخدام `Object.freeze` للإشارة إلى تلك النية ومنع المراقبة العميقة العرضية.

```ts
// لا حمل تفاعلي — Vue لن يحاول مراقبة هذا
const STATUS_LABELS = Object.freeze({
  pending: 'قيد المراجعة',
  approved: 'تمت الموافقة',
  rejected: 'مرفوض'
} as const)
```

**تجنب المراقبين العميقين على الكائنات الكبيرة.** `watch(bigObject, handler, { deep: true })` يجتاز الكائن بأكمله عند كل تغيير للتحقق من الطفرات. إذا كنت بحاجة إلى التفاعل مع حقل متداخل، راقب فقط ذلك الحقل: `watch(() => bigObject.value.nestedField, handler)`.

## أدوات القياس

لا يكتمل أي جهد تحسين بدون قياس. هذه هي الأدوات التي يجب أن تلجأ إليها أولاً:

| الأداة                         | ما تظهره                            |
| ---------------------------- | ---------------------------------------- |
| علامة التبويب Performance في Vue DevTools | أوقات تقديم المكون، أعداد إعادة التقديم |
| علامة التبويب Performance في المتصفح      | مخطط اللهب، المهام الطويلة، تغييرات التخطيط   |
| Lighthouse                   | نتائج Core Web Vitals                   |
| vite-bundle-visualizer       | تكوين الحزمة وأحجامها             |
| علامة التبويب Network                  | الطلبات الزائدة، الأحمال الكبيرة       |

علامة التبويب Performance في Vue DevTools هي نقطة البداية الأكثر فائدة لمشاكل وقت التشغيل. تُظهر لك أي مكون يعيد التقديم، وكم مرة، ولمدة كم. علامة التبويب Performance في المتصفح تتعمق أكثر في الخيط الرئيسي، وتظهر تنفيذ JavaScript جنبًا إلى جنب مع التخطيط والطلاء. Lighthouse يعطيك نتيجة ملخص ومقاييس CWV محددة (LCP، CLS، INP) تعكس ما يختبره المستخدمون الحقيقيون. `vite-bundle-visualizer` (`npx vite-bundle-visualizer`) يصور أجزاء الإخراج الخاصة بك كخريطة شجرية، مما يوضح متى يكون تبعية واحدة هي المسيطرة على حزمتك.

## الأخطاء الشائعة

- **التحسين قبل القياس.** التحسين المبكر ليس مجرد إهدار. يمكن أن يجعل الكود أسوأ بدون فائدة حقيقية.
- **جعل كل شيء تفاعليًا.** البيانات الثابتة والثوابت وخرائط البحث لا تحتاج إلى أن تكون داخل `ref` أو `reactive`.
- **عدم تقسيم كود المسارات.** رسم بياني استيراد متزامن واحد للتطبيق بأكمله يعني أن المستخدم ينزل كل شيء قبل أن يُعرض أي شيء.
- **المراقبة العميقة للكائنات الكبيرة.** `{ deep: true }` على كائن معقد يجتاز كل مفتاح عند كل تغيير. استخدم مُحصل مستهدف بدلاً من ذلك.
- **تجاهل استقرار الخصائص في القوائم.** تمرير قيم مشتقة غير مستقرة كخصائص يسبب إعادة تقديم قوائم كاملة عندما تغير عنصر واحد فقط.

---

انظر أيضًا: [كيف تشخص صفحة بطيئة؟](/ar/q/diagnose-slow-page) · [ما هما v-once و v-memo؟](/ar/q/v-once-v-memo) · [كيف تظلل قائمة؟](/ar/q/list-virtualization) · [كيف تعمل تحسينات استقرار الخصائص؟](/ar/q/perf-props-stability)

## المراجع

- [الأداء](https://vuejs.org/guide/best-practices/performance.html) - وثائق Vue.js
- [آلية التقديم](https://vuejs.org/guide/extras/rendering-mechanism.html) - وثائق Vue.js
- [Lighthouse](https://developer.chrome.com/docs/lighthouse/) - وثائق Chrome
