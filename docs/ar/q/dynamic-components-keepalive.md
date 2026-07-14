---
order: 34
title: 'ما هي المكونات الديناميكية وكيف يعمل KeepAlive؟'
difficulty: 'intermediate'
tags: ['components', 'performance', 'slots', 'suspense', 'teleport']
summary: '<component :is> يبدّل المكونات في وقت التشغيل. <KeepAlive> يخزن المثيلات في الذاكرة بدلاً من تدميرها مع كل تبديل.'
---

المكونات الديناميكية تسمح لك بالتبديل بين المكونات في وقت التشغيل باستخدام العنصر المدمج `<component>` مع الخاصية `:is`. افتراضيًا، يقوم Vue بتدمير المكون القديم وإنشاء جديد مع كل تبديل. `<KeepAlive>` يغيّر هذا السلوك بتخزين المثيلات في الذاكرة.

## المكونات الديناميكية

```vue
<script setup>
import { ref, shallowRef } from 'vue'
import TabHome from './TabHome.vue'
import TabSettings from './TabSettings.vue'
import TabProfile from './TabProfile.vue'

const tabs = { TabHome, TabSettings, TabProfile }
const currentTab = shallowRef(TabHome)
</script>

<template>
  <button v-for="(comp, name) in tabs" :key="name" @click="currentTab = comp">
    {{ name }}
  </button>

  <!-- يُدمّر ويُعاد إنشاؤه مع كل تبديل -->
  <component :is="currentTab" />
</template>
```

<PlaygroundLink code="<script setup>
import { ref, shallowRef } from 'vue'
import TabHome from './TabHome.vue'
import TabSettings from './TabSettings.vue'
import TabProfile from './TabProfile.vue'
&#10;const tabs = { TabHome, TabSettings, TabProfile }
const currentTab = shallowRef(TabHome)
</script>
&#10;<template>
  <button v-for=&quot;(comp, name) in tabs&quot; :key=&quot;name&quot; @click=&quot;currentTab = comp&quot;>
    {{ name }}
  </button>
&#10;  <component :is=&quot;currentTab&quot; />
</template>" />

بدون `KeepAlive`، أي حالة محلية في `TabSettings` (إدخالات النموذج، موضع التمرير، الأقسام الموسّعة) تُعاد تعيينها كل مرة تبتعد عنها وتعود إليها.

<img src="/diagrams/en/dynamic-components-keepalive.svg" alt="مخطط مقارنة: بدون KeepAlive يتم تدمير المكونات عند التبديل، مع KeepAlive يتم تخزينها مؤقتًا" style="max-width: 100%;" />

## إضافة KeepAlive

لفّ `<component>` في `<KeepAlive>` لتخزين المثيلات مؤقتًا بدلاً من تدميرها.

```vue
<template>
  <KeepAlive>
    <component :is="currentTab" />
  </KeepAlive>
</template>
```

<PlaygroundLink code="<template>
  <KeepAlive>
    <component :is=&quot;currentTab&quot; />
  </KeepAlive>
</template>" />

الآن تبديل علامات التبويب يحافظ على الحالة الكاملة لكل مكون.

## التحكم في ما يتم تخزينه

استخدم `include` و `exclude` و `max` لتحديد التخزين المؤقت.

```vue
<template>
  <!-- خزّن فقط هذين -->
  <KeepAlive include="TabHome,TabSettings">
    <component :is="currentTab" />
  </KeepAlive>

  <!-- خزّن كل شيء ما عدا هذا -->
  <KeepAlive exclude="TabProfile">
    <component :is="currentTab" />
  </KeepAlive>

  <!-- خزّن 5 مثيلات كحد أقصى (إخلاء LRU) -->
  <KeepAlive :max="5">
    <component :is="currentTab" />
  </KeepAlive>
</template>
```

<PlaygroundLink code="<template>
&#10;  <KeepAlive include=&quot;TabHome,TabSettings&quot;>
    <component :is=&quot;currentTab&quot; />
  </KeepAlive>
&#10;  <KeepAlive exclude=&quot;TabProfile&quot;>
    <component :is=&quot;currentTab&quot; />
  </KeepAlive>
&#10;  <KeepAlive :max=&quot;5&quot;>
    <component :is=&quot;currentTab&quot; />
  </KeepAlive>
</template>" />

`include` و `exclude` تطابق اسم المكون. عيّنه بشكل صريح باستخدام `defineOptions`:

```vue
<script setup>
defineOptions({ name: 'TabSettings' })
</script>
```

<PlaygroundLink code="<script setup>
defineOptions({ name: 'TabSettings' })
</script>" />

## خطافات دورة الحياة للمكونات المخزنة مؤقتًا

المكونات المخزنة مؤقتًا لا تُشغّل `onMounted`/`onUnmounted` عند التبديل. استخدم `onActivated` و `onDeactivated` بدلاً من ذلك.

```vue
<script setup>
import { onActivated, onDeactivated } from 'vue'

onActivated(() => {
  // المكون أصبح مرئيًا مرة أخرى، حدّث البيانات إذا لزم الأمر
  refreshData()
})

onDeactivated(() => {
  // المكون مخفي لكنه لا يزال حيًا، أوقف العمل في الخلفية
  pausePolling()
})
</script>
```

<PlaygroundLink code="<script setup>
import { onActivated, onDeactivated } from 'vue'
&#10;onActivated(() => {
  // Component became visible again, refresh data if needed
  refreshData()
})
&#10;onDeactivated(() => {
  // Component hidden but still alive, pause background work
  pausePolling()
})
</script>" />

دورة الحياة الكاملة لمكون مخزّن مؤقتًا:

```
onMounted → onActivated → (المستخدم يبتعد) → onDeactivated
         → (المستخدم يعود) → onActivated → ...
         → (تم إخلاء التخزين المؤقت أو تدمير المكون الأب) → onUnmounted
```

## KeepAlive مع Vue Router

```vue
<template>
  <router-view v-slot="{ Component, route }">
    <KeepAlive>
      <component :is="Component" :key="route.fullPath" />
    </KeepAlive>
  </router-view>
</template>
```

<PlaygroundLink code="<template>
  <router-view v-slot=&quot;{ Component, route }&quot;>
    <KeepAlive>
      <component :is=&quot;Component&quot; :key=&quot;route.fullPath&quot; />
    </KeepAlive>
  </router-view>
</template>" />

استخدام `route.fullPath` كمفتاح يعني `/users/1` و `/users/2` يُخزنان بشكل منفصل.

## متى لا تستخدم KeepAlive

| السيناريو                                      | لماذا                              |
| ---------------------------------------------- | ---------------------------------- |
| مكونات ثقيلة في الذاكرة (خرائط، جداول كبيرة)   | المثيلات المخزنة تبقى في الذاكرة   |
| بيانات حساسة (نماذج مصادقة، تدفقات دفع)        | يجب مسح البيانات عند الخروج        |
| مكونات بمؤقتات خلفية لا يمكنك إيقافها          | تستمر في العمل أثناء الإخفاء       |
| صفحات حيث يتوقع المستخدم نتائج جديدة            | البيانات المخزنة القديمة تربك المستخدم |

انظر أيضًا: [ما هي المكونات غير المتزامنة؟](/ar/q/async-components) · [ما هي Teleport و Fragments و Suspense؟](/ar/q/teleport-fragments-suspense) · [كيف تعمل الخاصية `is`؟](/ar/q/is-attribute-dynamic-rendering)

## المراجع

- [المكونات الديناميكية](https://vuejs.org/guide/essentials/component-basics.html#dynamic-components) - وثائق Vue.js
- [KeepAlive](https://vuejs.org/guide/built-ins/keep-alive.html) - وثائق Vue.js
