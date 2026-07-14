---
order: 135
title: 'ما هو نمط المكونات المركبة في Vue؟'
difficulty: 'advanced'
tags: ['architecture', 'components', 'vite', 'provide-inject']
summary: 'مكونات تشارك حالة ضمنية عبر provide/inject. المكون الأب يدير الحالة، والمكونات الفرعية تستهلكها. أمثلة كلاسيكية: علامات التبويب، الأكورديون، القوائم المنسدلة.'
---

المكونات المركبة هي مجموعة من المكونات التي تعمل معًا وتشارك حالة ضمنية من خلال provide/inject. المكون الأب يدير الحالة، والمكونات الفرعية تستهلكها. المستهلك يرتب المكونات الفرعية بحرية دون توصيل الخصائص أو الأحداث بينها يدويًا.

المثال الكلاسيكي هو الأكورديون أو علامات التبويب أو القائمة المنسدلة حيث يتتبع المكون الأب أي عنصر نشط والمكونات الفرعية تسجل نفسها.

<img src="/diagrams/en/compound-components-pattern.svg" alt="مخطط شجري يظهر المكون الأب يوفر السياق والمكونات الفرعية تستهلك عبر inject" style="max-width: 100%;" />

## مثال: علامات التبويب

```vue
<!-- components/Tabs.vue -->
<script setup lang="ts">
const activeTab = ref(0)
const tabs = ref<string[]>([])

function register(label: string) {
  tabs.value.push(label)
  return tabs.value.length - 1
}

function select(index: number) {
  activeTab.value = index
}

provide('tabs', {
  activeTab: readonly(activeTab),
  register,
  select
})
</script>

<template>
  <div class="tabs">
    <div class="tabs-header">
      <button
        v-for="(label, i) in tabs"
        :key="i"
        :class="{ active: activeTab === i }"
        @click="select(i)"
      >
        {{ label }}
      </button>
    </div>
    <div class="tabs-body">
      <slot />
    </div>
  </div>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const activeTab = ref(0)
const tabs = ref<string[]>([])
&#10;function register(label: string) {
  tabs.value.push(label)
  return tabs.value.length - 1
}
&#10;function select(index: number) {
  activeTab.value = index
}
&#10;provide('tabs', {
  activeTab: readonly(activeTab),
  register,
  select
})
</script>
&#10;<template>
  <div class=&quot;tabs&quot;>
    <div class=&quot;tabs-header&quot;>
      <button
        v-for=&quot;(label, i) in tabs&quot;
        :key=&quot;i&quot;
        :class=&quot;{ active: activeTab === i }&quot;
        @click=&quot;select(i)&quot;
      >
        {{ label }}
      </button>
    </div>
    <div class=&quot;tabs-body&quot;>
      <slot />
    </div>
  </div>
</template>" />

```vue
<!-- components/Tab.vue -->
<script setup lang="ts">
const props = defineProps<{ label: string }>()

const { activeTab, register } = inject('tabs')!
const index = register(props.label)

const isActive = computed(() => activeTab.value === index)
</script>

<template>
  <div v-show="isActive">
    <slot />
  </div>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const props = defineProps<{ label: string }>()
&#10;const { activeTab, register } = inject('tabs')!
const index = register(props.label)
&#10;const isActive = computed(() => activeTab.value === index)
</script>
&#10;<template>
  <div v-show=&quot;isActive&quot;>
    <slot />
  </div>
</template>" />

### الاستخدام

```vue
<template>
  <Tabs>
    <Tab label="Profile">
      <UserProfile />
    </Tab>
    <Tab label="Settings">
      <UserSettings />
    </Tab>
    <Tab label="Billing">
      <BillingInfo />
    </Tab>
  </Tabs>
</template>
```

<PlaygroundLink code="<template>
  <Tabs>
    <Tab label=&quot;Profile&quot;>
      <UserProfile />
    </Tab>
    <Tab label=&quot;Settings&quot;>
      <UserSettings />
    </Tab>
    <Tab label=&quot;Billing&quot;>
      <BillingInfo />
    </Tab>
  </Tabs>
</template>" />

المستهلك لا يدير الحالة النشطة، لا يوصل معالجات النقر، لا يمرر المؤشرات. مكونا `Tabs` و `Tab` يتنسقان داخليًا من خلال provide/inject.

## provide/inject آمن للأنواع

استخدم `InjectionKey` لتجنب المفاتيح النصية والحصول على كتابة كاملة:

```ts
// composables/useTabs.ts
import type { InjectionKey, Ref } from 'vue'

interface TabsContext {
  activeTab: Readonly<Ref<number>>
  register: (label: string) => number
  select: (index: number) => void
}

export const TABS_KEY: InjectionKey<TabsContext> = Symbol('tabs')
```

```vue
<!-- Tabs.vue -->
<script setup>
import { TABS_KEY } from '@/composables/useTabs'
provide(TABS_KEY, { activeTab: readonly(activeTab), register, select })
</script>
```

<PlaygroundLink code="<script setup>
import { TABS_KEY } from '@/composables/useTabs'
provide(TABS_KEY, { activeTab: readonly(activeTab), register, select })
</script>" />

```vue
<!-- Tab.vue -->
<script setup>
import { TABS_KEY } from '@/composables/useTabs'
const ctx = inject(TABS_KEY)
if (!ctx) throw new Error('Tab must be used inside Tabs')
</script>
```

<PlaygroundLink code="<script setup>
import { TABS_KEY } from '@/composables/useTabs'
const ctx = inject(TABS_KEY)
if (!ctx) throw new Error('Tab must be used inside Tabs')
</script>" />

## مثال: الأكورديون

```vue
<!-- components/Accordion.vue -->
<script setup lang="ts">
const openItems = ref<Set<string>>(new Set())

function toggle(id: string) {
  if (openItems.value.has(id)) {
    openItems.value.delete(id)
  } else {
    openItems.value.add(id)
  }
}

function isOpen(id: string) {
  return openItems.value.has(id)
}

provide('accordion', { toggle, isOpen })
</script>

<template>
  <div class="accordion">
    <slot />
  </div>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const openItems = ref<Set<string>>(new Set())
&#10;function toggle(id: string) {
  if (openItems.value.has(id)) {
    openItems.value.delete(id)
  } else {
    openItems.value.add(id)
  }
}
&#10;function isOpen(id: string) {
  return openItems.value.has(id)
}
&#10;provide('accordion', { toggle, isOpen })
</script>
&#10;<template>
  <div class=&quot;accordion&quot;>
    <slot />
  </div>
</template>" />

```vue
<!-- components/AccordionItem.vue -->
<script setup lang="ts">
const props = defineProps<{ id: string; title: string }>()
const { toggle, isOpen } = inject('accordion')!
</script>

<template>
  <div class="accordion-item">
    <button @click="toggle(id)">
      {{ title }}
      <span>{{ isOpen(id) ? '−' : '+' }}</span>
    </button>
    <div v-show="isOpen(id)">
      <slot />
    </div>
  </div>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const props = defineProps<{ id: string; title: string }>()
const { toggle, isOpen } = inject('accordion')!
</script>
&#10;<template>
  <div class=&quot;accordion-item&quot;>
    <button @click=&quot;toggle(id)&quot;>
      {{ title }}
      <span>{{ isOpen(id) ? '−' : '+' }}</span>
    </button>
    <div v-show=&quot;isOpen(id)&quot;>
      <slot />
    </div>
  </div>
</template>" />

```vue
<template>
  <Accordion>
    <AccordionItem id="faq-1" title="What is Vue?">
      <p>A progressive JavaScript framework.</p>
    </AccordionItem>
    <AccordionItem id="faq-2" title="What is Vite?">
      <p>A build tool for modern web projects.</p>
    </AccordionItem>
  </Accordion>
</template>
```

<PlaygroundLink code="<template>
  <Accordion>
    <AccordionItem id=&quot;faq-1&quot; title=&quot;What is Vue?&quot;>
      <p>A progressive JavaScript framework.</p>
    </AccordionItem>
    <AccordionItem id=&quot;faq-2&quot; title=&quot;What is Vite?&quot;>
      <p>A build tool for modern web projects.</p>
    </AccordionItem>
  </Accordion>
</template>" />

## متى تستخدم المكونات المركبة

| الموقف                                                                | هل تستخدم المكونات المركبة؟       |
| ------------------------------------------------------------------------ | ------------------------------ |
| مجموعة من عناصر واجهة المستخدم تشارك حالة (علامات تبويب، أكورديون، قائمة منسدلة، خطوات) | نعم                            |
| مكونات تُستخدم دائمًا معًا في علاقة أب-ابن           | نعم                            |
| مكونات مستقلة تتفاعل أحيانًا                                           | لا، استخدم props/emits أو متجر |
| علاقة أب-ابن بسيطة مع 1-2 خاصية                                       | لا، إفراط في الهندسة           |

## المكونات المركبة مقابل نهج الخصائص فقط

نهج الخصائص فقط يمرر كل البيانات إلى مكون واحد:

```vue
<!-- Props-only: less flexible, simpler for small cases -->
<Tabs
  :items="[
    { label: 'Profile', content: '...' },
    { label: 'Settings', content: '...' }
  ]"
/>

<!-- Compound: more flexible, consumer controls layout -->
<Tabs>
  <Tab label="Profile"><UserProfile /></Tab>
  <Tab label="Settings"><UserSettings /></Tab>
</Tabs>
```

<PlaygroundLink code="<Tabs
  :items=&quot;[
    { label: 'Profile', content: '...' },
    { label: 'Settings', content: '...' }
  ]&quot;
/>
&#10;<Tabs>
  <Tab label=&quot;Profile&quot;><UserProfile /></Tab>
  <Tab label=&quot;Settings&quot;><UserSettings /></Tab>
</Tabs>" />

المكونات المركبة تفوز عندما يكون للمكونات الفرعية محتوى معقد (مكونات، فتحات، منطق شرطي) لا يتناسب بشكل نظيف مع مصفوفة بيانات.

انظر أيضًا: [كيف يعمل provide/inject؟](/ar/q/provide-inject) · [ما هي الفتحات؟](/ar/q/slots) · [ما هو نمط الحاوية-العرض؟](/ar/q/container-presentational-pattern)

## المراجع

- [Provide / Inject](https://vuejs.org/guide/components/provide-inject.html) - Vue.js docs
- [Slots](https://vuejs.org/guide/components/slots.html) - Vue.js docs
