---
order: 6
title: 'ما هو Vite وكيف يعمل؟'
difficulty: 'beginner'
tags: ['tooling', 'vite']
summary: 'أداة بناء تخدم الكود عبر وحدات ES الأصلية في التطوير (بدء فوري) وتجمعه مع Rollup للإنتاج. أنشأها Evan You.'
---

Vite هي أداة بناء أنشأها Evan You (أيضًا منشئ Vue). تخدم كودك أثناء التطوير باستخدام وحدات ES الأصلية، مما يجعل خادم التطوير يبدأ فورًا بغض النظر عن حجم المشروع. للإنتاج، تجمع مع Rollup.

## لماذا Vite سريع في التطوير

أدوات البناء التقليدية (Webpack) تجمع تطبيقك بالكامل قبل أن يبدأ خادم التطوير. كلما كان المشروع أكبر، كلما انتظرت أطول.

Vite تأخذ نهجًا مختلفًا:

1. خادم التطوير يبدأ فورًا، قبل معالجة أي كود
2. عندما يطلب المتصفح ملفًا، Vite تحوله عند الطلب
3. تعليمات `import` الأصلية للمتصفح تتعامل مع حل الوحدات

```
أداة البناء التقليدية:
  كل الملفات → تجميع → خدمة → متصفح

Vite:
  خدمة فورية → المتصفح يطلب ملفًا → تحويل عند الطلب
```

هذا يعني أن إضافة المزيد من الملفات إلى مشروعك لا يبطئ بدء تشغيل خادم التطوير.

## وحدات ES الأصلية

Vite تخدم ملفات المصدر كوحدات ES مباشرة إلى المتصفح:

```ts
// المتصفح يرى تعليمات import فعلية
import { ref } from '/node_modules/.vite/deps/vue.js'
import MyComponent from '/src/components/MyComponent.vue'
```

Vite تجمع التبعيات مسبقًا (مثل `vue`، `lodash`) باستخدام esbuild، وهو مكتوب بلغة Go ويعالجها في أجزاء من الثانية. ملفات المصدر الخاصة بك تُخدم بشكل فردي وتُحول أثناء الطيران.

## الاستبدال السريع للوحدات (HMR)

عندما تحفظ ملفًا، Vite تستبدل فقط تلك الوحدة في المتصفح دون إعادة تحميل كاملة للصفحة:

- عدّل قالب أو أنماط مكون Vue، وترى التغيير فورًا
- حالة المكون محفوظة أثناء التحديثات
- HMR سريع بغض النظر عن حجم التطبيق لأنه يعالج فقط الملف المتغير، وليس شجرة التبعيات بأكملها

## بناء الإنتاج

للإنتاج، Vite تستخدم Rollup لإنشاء حزم محسّنة:

```bash
vite build
```

Rollup ينتج:

- أجزاء مقسمة الكود (الاستيرادات الديناميكية تصبح ملفات منفصلة)
- مخرجات مهزوزة الشجرة (الصادرات غير المستخدمة تُزال)
- JavaScript و CSS مصغران
- أسماء ملفات مع تجزئة لكسر التخزين المؤقت

## إعداد مشروع Vue مع Vite

```bash
npm create vue@latest
```

هذا يستخدم `create-vue`، الذي يبني مشروع Vue مدعومًا بـ Vite. ملف الإعداد بسيط:

```ts
// vite.config.ts
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()]
})
```

هذا كل ما تحتاجه. `@vitejs/plugin-vue` يتعامل مع ملفات `.vue` ذات المكون الواحد.

## خيارات إعداد Vite الشائعة

```ts
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()],
  resolve: {
    alias: {
      '@': '/src'
    }
  },
  server: {
    port: 3000,
    proxy: {
      '/api': 'http://localhost:8080'
    }
  },
  build: {
    target: 'es2020',
    sourcemap: true
  }
})
```

## Vite مقابل Webpack

|                    | Vite                                   | Webpack                               |
| ------------------ | -------------------------------------- | ------------------------------------- |
| بدء خادم التطوير   | فوري (بدون تجميع)                     | بطيء (يجمع كل شيء أولاً)             |
| سرعة HMR           | ثابتة (يعالج فقط الملف المتغير)        | تتدهور مع حجم المشروع                 |
| الإعداد            | بسيط افتراضيًا                        | مطول، يتطلب محملات وإضافات           |
| أداة بناء الإنتاج  | Rollup                                 | Webpack                               |
| وحدات ES           | أصلية في التطوير                      | مجمعة في التطوير                      |
| النظام البيئي      | متنامٍ، إضافات متوافقة مع Rollup      | ضخم، ناضج                            |

## Nuxt و Vite

Nuxt 3 يستخدم Vite افتراضيًا. لا تهيئ Vite مباشرة في معظم الحالات. إعداد Nuxt يلف Vite تحت الغطاء:

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  vite: {
    css: {
      preprocessorOptions: {
        scss: { additionalData: '@use "~/assets/scss/vars" as *;' }
      }
    }
  }
})
```

انظر أيضًا: [ما هو هز الشجرة؟](/ar/q/tree-shaking-vue3) · [كيف تنفذ التحميل البطيء وتقسيم الكود؟](/ar/q/lazy-loading-code-splitting) · [كيف تنشئ مشروع Vue؟](/ar/q/create-vue-project)

## المراجع

- [البدء](https://vite.dev/guide/) - وثائق Vite
- [لماذا Vite](https://vite.dev/guide/why.html) - وثائق Vite
- [الأدوات](https://vuejs.org/guide/scaling-up/tooling.html) - وثائق Vue.js
