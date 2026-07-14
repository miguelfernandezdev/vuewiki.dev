---
order: 137
title: 'كيف تهيكل micro-frontend مع Vue؟'
difficulty: 'advanced'
tags: ['architecture', 'pinia', 'vite', 'provide-inject']
summary: 'قسّم الواجهة الأمامية إلى تطبيقات مستقلة باستخدام Module Federation أو Web Components أو iframes. كل فريق ينشر بشكل مستقل.'
---

Micro-frontends تقسم واجهة أمامية كبيرة إلى تطبيقات مستقلة تُطوّر وتُنشر وتُشغّل بشكل منفصل. كل فريق يمتلك ميزة ويصدرها دون تنسيق الإصدارات مع الآخرين. في Vue، النهج الرئيسية هي Module Federation و Web Components والتركيب القائم على iframe.

<img src="/diagrams/en/micro-frontends-vue.svg" alt="مخطط معماري يظهر التطبيق الصدفي مع micro-frontends عن بعد عبر Module Federation" style="max-width: 100%;" />

## Module Federation (Vite/Webpack)

Module Federation يتيح لتطبيق تحميل مكونات من تطبيق آخر في وقت التشغيل. كل micro-frontend هو بناء Vite/Webpack منفصل يعرض وحدات محددة.

**التطبيق البعيد** (micro-frontend الذي يعرض المكونات):

```ts
// vite.config.ts (remote: checkout-app)
import federation from '@originjs/vite-plugin-federation'

export default defineConfig({
  plugins: [
    vue(),
    federation({
      name: 'checkout',
      filename: 'remoteEntry.js',
      exposes: {
        './CheckoutForm': './src/components/CheckoutForm.vue',
        './CartSummary': './src/components/CartSummary.vue'
      },
      shared: ['vue', 'pinia']
    })
  ]
})
```

**التطبيق المضيف** (الصدفة التي تستهلك micro-frontends):

```ts
// vite.config.ts (host: shell-app)
import federation from '@originjs/vite-plugin-federation'

export default defineConfig({
  plugins: [
    vue(),
    federation({
      name: 'shell',
      remotes: {
        checkout: 'http://checkout.example.com/assets/remoteEntry.js'
      },
      shared: ['vue', 'pinia']
    })
  ]
})
```

```vue
<!-- في التطبيق الصدفي -->
<script setup>
import CheckoutForm from 'checkout/CheckoutForm'
</script>

<template>
  <CheckoutForm />
</template>
```

<PlaygroundLink code="<script setup>
import CheckoutForm from 'checkout/CheckoutForm'
</script>
&#10;<template>
  <CheckoutForm />
</template>" />

إعداد `shared` يضمن أن كلا التطبيقين يستخدمان نفس نسخة Vue، لذلك تعمل التفاعلية و provide/inject عبر الحدود.

## نهج Web Components

كل micro-frontend يُصدَر كعنصر مخصص. التطبيق الصدفي لا يحتاج لمعرفة أنه Vue:

**Micro-frontend:**

```ts
// checkout-element/main.ts
import { defineCustomElement } from 'vue'
import CheckoutForm from './CheckoutForm.ce.vue'

const CheckoutElement = defineCustomElement(CheckoutForm)
customElements.define('checkout-form', CheckoutElement)
```

**التطبيق الصدفي (أي إطار عمل، أو HTML عادي):**

```vue
<template>
  <checkout-form :cart-id="cartId" @order-placed="handleOrder" />
</template>
```

<PlaygroundLink code="<template>
  <checkout-form :cart-id=&quot;cartId&quot; @order-placed=&quot;handleOrder&quot; />
</template>" />

الإيجابيات: مستقل عن الإطار، عزل حقيقي. السلبيات: لا سياق Vue مشترك (provide/inject، أدوات المطورين)، عزل CSS قد يكون صعبًا.

## التواصل بين micro-frontends

Micro-frontends معزولة، لذا تحتاج قنوات اتصال صريحة:

**الأحداث المخصصة (ربط فضفاض):**

```ts
// Micro-frontend A يرسل
window.dispatchEvent(
  new CustomEvent('cart:updated', {
    detail: { itemCount: 3 }
  })
)

// Micro-frontend B يستمع
window.addEventListener('cart:updated', (e: CustomEvent) => {
  badgeCount.value = e.detail.itemCount
})
```

**ناقل أحداث مشترك:**

```ts
// shared/event-bus.ts
type EventMap = {
  'cart:updated': { itemCount: number }
  'user:logged-in': { userId: string }
}

const listeners = new Map<string, Set<Function>>()

export function emit<K extends keyof EventMap>(event: K, data: EventMap[K]) {
  listeners.get(event)?.forEach((fn) => fn(data))
}

export function on<K extends keyof EventMap>(
  event: K,
  fn: (data: EventMap[K]) => void
) {
  if (!listeners.has(event)) listeners.set(event, new Set())
  listeners.get(event)!.add(fn)
  return () => listeners.get(event)!.delete(fn)
}
```

**Pinia store مشترك (Module Federation فقط):**

إذا كان كلا التطبيقين يشاركان نفس نسخ Vue و Pinia عبر Module Federation، يمكنهما استخدام نفس الـ store مباشرة. هذا أبسط لكنه يربط الـ micro-frontends بشكل أكثر إحكامًا.

## هيكل الدليل

```
apps/
├── shell/               ← التطبيق المضيف (التوجيه، التخطيط، التنقل)
│   ├── src/
│   │   ├── App.vue
│   │   └── router/
│   └── vite.config.ts
├── checkout/            ← micro-frontend (فريق الدفع)
│   ├── src/
│   │   ├── components/
│   │   └── stores/
│   └── vite.config.ts
├── catalog/             ← micro-frontend (فريق الكتالوج)
│   ├── src/
│   └── vite.config.ts
└── shared/              ← الأنواع المشتركة، ناقل الأحداث، رموز التصميم
    ├── types/
    └── event-bus.ts
```

## متى تستخدم micro-frontends

| الموقف                                                 | استخدم micro-frontends؟                      |
| --------------------------------------------------------- | ----------------------------------------- |
| فرق متعددة تعمل على ميزات منفصلة بشكل مستقل | نعم                                       |
| تحتاج لنشر ميزات دون إصدار التطبيق بالكامل          | نعم                                       |
| فريق واحد، تطبيق متوسط الحجم                             | لا، استخدم تطبيقًا واحدًا بهندسة جيدة |
| الأداء حرج (أقل كلفة إضافية)                | على الأرجح لا، يضيف تعقيد تحميل      |
| خلط Vue مع React أو Angular في صفحة واحدة              | نعم، نهج Web Components              |

## المقايضات

Micro-frontends تضيف تعقيدًا: إدارة التبعيات المشتركة، التواصل بين التطبيقات، تنسيق التوجيه، نظام تصميم متسق، وتنسيق النشر. لمعظم الفرق، تطبيق واحد جيد الهيكل مع مسارات محملة ببطء وحدود وحدات واضحة أبسط وأداؤه أفضل. Micro-frontends منطقية عندما يفوق التوسع التنظيمي (فرق متعددة، نشر مستقل) الكلفة التقنية.

انظر أيضًا: [كيف تهيكل تطبيق Vue 3 ليتوسع عبر فرق متعددة؟](/ar/q/scale-vue-multiple-teams) · [كيف تهيكل مشروع Vue كبير؟](/ar/q/large-project-structure) · [ما هي طبقات Nuxt؟](/ar/q/nuxt-layers)

## المراجع

- [مكونات الويب](https://vuejs.org/guide/extras/web-components.html) - توثيق Vue.js
- [Module Federation](https://module-federation.io/) - توثيق Module Federation
- [Micro Frontends](https://micro-frontends.org/) - micro-frontends.org
