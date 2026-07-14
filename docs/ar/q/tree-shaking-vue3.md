---
order: 121
title: 'ما هو هز الشجرة (tree-shaking) وكيف يدعمه Vue 3؟'
difficulty: 'intermediate'
tags:
  [
    'performance',
    'tooling',
    'vite',
    'watchers',
    'v-model',
    'provide-inject',
    'suspense',
    'teleport'
  ]
summary: "أدوات التجميع تزيل الصادرات غير المستخدمة في وقت البناء. Vue 3 يستخدم صادرات مسماة (import { ref }) لذا تُشطب واجهات برمجة الاستخدام غير المستخدمة. واجهة برمجة Vue 2 الشاملة منعت هذا."
---

هز الشجرة هو تحسين في وقت البناء حيث يزيل أداة التجميع (Vite/Rollup، webpack) الكود غير المستخدم من المخرجات النهائية. إذا استوردت `ref` و `computed` ولكن لم تستخدم `watch` أبداً، تشطب أداة التجميع `watch` من بناء الإنتاج. أعيدت كتابة Vue 3 خصيصاً لدعم هذا. واجهة برمجة Vue 2 الشاملة (`Vue.component`، `Vue.use`، `Vue.mixin`) جعلت كل شيء استيراداً واحداً، لذا لم تستطع أداة التجميع إزالة أي شيء.

## كيف يعمل

أدوات التجميع تحلل عبارات `import`/`export` لوحدات ES بشكل ثابت. إذا كانت دالة مُصدّرة غير مُستوردة أبداً في أي مكان في رسم التبعية، فهي "كود ميت" وتُزال:

```ts
// Vue exports everything as named exports
import { ref, computed } from 'vue'

// The bundler sees that ref and computed are used
// watch, watchEffect, provide, inject, etc. are NOT imported
// → they get removed from the final bundle
```

هذا يعمل فقط مع وحدات ES (`import`/`export`). CommonJS (`require()`) ديناميكي ولا يمكن تحليله بشكل ثابت، لذا لا ينطبق هز الشجرة.

## Vue 2 مقابل Vue 3

Vue 2 استخدم مفردة شاملة:

```ts
// Vue 2: everything hangs off the Vue constructor
import Vue from 'vue'

Vue.component('MyComponent', { ... })
Vue.use(VueRouter)
Vue.mixin({ ... })
Vue.directive('focus', { ... })
```

استيراد `Vue` يسحب وقت التشغيل بأكمله، بما في ذلك الميزات التي لا تستخدمها أبداً (transition, keep-alive, v-model على المكونات, Suspense). أداة التجميع لا يمكنها معرفة ما قد يصل إليه `Vue.use(SomePlugin)` داخلياً، لذا تبقي كل شيء.

Vue 3 يستخدم صادرات مسماة:

```ts
// Vue 3: import only what you use
import { createApp, ref, computed, watch } from 'vue'
import { createRouter } from 'vue-router'
```

كل واجهة برمجة هي تصدير منفصل يمكن لأداة التجميع تتبعه. إذا كان تطبيقك لا يستخدم `<Transition>` أبداً، يُزال كود وقت تشغيل الانتقال من البناء.

## التأثير على حجم الحزمة

جوهر وقت تشغيل Vue 3 يبلغ حوالي 10 كيلوبايت مضغوطاً عند هز الشجرة (تطبيق ضئيل يستخدم `ref` و `computed` ومُجمّع القوالب؛ الحجم الفعلي يختلف حسب الميزات المستخدمة). وقت تشغيل Vue 2 كان حوالي 23 كيلوبايت مضغوطاً بغض النظر عن الميزات التي استخدمتها (يختلف حسب الإصدار وتكوين البناء).

الميزات الأكثر إزالة بواسطة هز الشجرة:

| الميزة | تُزال إذا غير مستخدمة |
| ---------------------------------------------- | ----------------- |
| `<Transition>` / `<TransitionGroup>` | نعم |
| `<KeepAlive>` | نعم |
| `<Suspense>` | نعم |
| `<Teleport>` | نعم |
| `v-model` على المكونات | نعم |
| توجيه `v-show` | نعم |
| واجهات التفاعلية (`watch`، `watchEffect`، إلخ) | نعم، لكل دالة |
| خطافات دورة الحياة (`onMounted`، إلخ) | نعم، لكل خطاف |

## ما يكسر هز الشجرة

1. **التأثيرات الجانبية على مستوى الوحدة**: كود يُنفّذ عند الاستيراد، حتى لو لم يُستخدم أي تصدير:

```ts
// This runs when the module is imported, even if nothing is used
console.log('module loaded')
window.__INIT__ = true

export function unused() { ... }
```

لا يمكن لأداة التجميع إزالة هذه الوحدة لأن لها تأثيرات جانبية. المكتبات تُعلّم نفسها كخالية من التأثيرات الجانبية في `package.json`:

```json
{
  "sideEffects": false
}
```

2. **الاستيرادات الديناميكية بمتغيرات**: أداة التجميع لا يمكنها حل السلاسل الديناميكية:

```ts
// BAD: bundler can't analyze this
const module = await import(`./modules/${name}.ts`)

// GOOD: explicit paths let the bundler create chunks
const module = await import('./modules/auth.ts')
```

3. **إعادة تصدير كل شيء**: ملفات البرميل التي تُصدّر كل شيء تمنع الإزالة الانتقائية:

```ts
// If index.ts re-exports 50 components and you import 1,
// some bundlers keep all 50 unless each is properly isolated
export * from './ComponentA.vue'
export * from './ComponentB.vue'
// ... 48 more
```

## فحص الحزمة الخاصة بك

استخدم `rollup-plugin-visualizer` (Vite) أو `webpack-bundle-analyzer` لترى ما هو مضمن:

```ts
// vite.config.ts
import { visualizer } from 'rollup-plugin-visualizer'

export default defineConfig({
  plugins: [vue(), visualizer({ open: true })]
})
```

هذا يُنشئ خريطة شجرية تفاعلية تُظهر حجم كل وحدة في الحزمة النهائية، مما يسهل اكتشاف الكود غير المستخدم الذي لم يُهز.

انظر أيضاً: [ما هو Vite؟](/ar/q/what-is-vite) · [كيف تنفذ التحميل البطيء وتقسيم الكود؟](/ar/q/lazy-loading-code-splitting) · [كيف تحسّن الأداء في تطبيق Vue؟](/ar/q/performance-optimization)

## المراجع

- [Tree-shaking](https://vuejs.org/guide/best-practices/performance.html#reduce-bundle-size) - توثيق Vue.js
- [Build Optimizations](https://vite.dev/guide/build.html) - توثيق Vite
- [Tooling](https://vuejs.org/guide/scaling-up/tooling.html) - توثيق Vue.js
