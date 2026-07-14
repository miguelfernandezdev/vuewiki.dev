---
order: 153
title: 'كيف تعمل وحدات Nuxt ومتى تنشئ واحدة؟'
difficulty: 'intermediate'
tags: ['nuxt', 'architecture', 'vite']
summary: 'الوحدات هي إضافات وقت البناء التي توسع Nuxt عبر @nuxt/kit. تسجل المكونات والتركيبات ومسارات الخادم وتعدل الإعدادات.'
---

وحدات Nuxt هي إضافات تعمل في وقت البناء وتوسع الإطار. يمكنها تسجيل مكونات وتركيبات ومسارات خادم وإضافات وتعديل إعدادات Nuxt/Vite. النظام البيئي مليء بها: `@nuxt/ui`، `@nuxt/image`، `@nuxtjs/i18n`، `@pinia/nuxt`.

## استخدام الوحدات

ثبّتها وأضفها إلى `nuxt.config.ts`:

```ts
export default defineNuxtConfig({
  modules: [
    '@nuxt/ui',
    '@pinia/nuxt',
    ['@nuxt/image', { provider: 'cloudinary' }]
  ]
})
```

هذا كل شيء. مكونات الوحدة وتركيباتها وإضافاتها تصبح متاحة تلقائيًا.

## إنشاء وحدة

استخدم `defineNuxtModule` مع مساعدات `@nuxt/kit`:

```ts
// modules/analytics/index.ts
import { defineNuxtModule, addPlugin, createResolver } from '@nuxt/kit'

export interface ModuleOptions {
  trackingId: string
  enabled?: boolean
}

export default defineNuxtModule<ModuleOptions>({
  meta: {
    name: 'analytics',
    configKey: 'analytics'
  },
  defaults: {
    enabled: true
  },
  setup(options, nuxt) {
    if (!options.enabled) return

    const { resolve } = createResolver(import.meta.url)

    nuxt.options.runtimeConfig.public.analyticsId = options.trackingId

    addPlugin({
      src: resolve('./runtime/plugin'),
      mode: 'client'
    })
  }
})
```

```ts
// modules/analytics/runtime/plugin.ts
export default defineNuxtPlugin((nuxtApp) => {
  const config = useRuntimeConfig()

  nuxtApp.hook('page:finish', () => {
    trackPageView(config.public.analyticsId)
  })
})
```

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  modules: ['~/modules/analytics'],
  analytics: {
    trackingId: 'UA-123456'
  }
})
```

## ما يمكن للوحدات تسجيله

| مساعد @nuxt/kit   | يسجل                           |
| ------------------ | ----------------------------------- |
| `addComponent`     | مكون عام                  |
| `addComponentsDir` | دليل من المكونات           |
| `addImports`       | تركيبة/أداة مستوردة تلقائيًا |
| `addImportsDir`    | دليل من الاستيرادات التلقائية         |
| `addPlugin`        | إضافة عميل/خادم/عالمية    |
| `addServerHandler` | مسار خادم Nitro                |

```ts
setup(options, nuxt) {
  const { resolve } = createResolver(import.meta.url)

  addComponent({
    name: 'AnalyticsBanner',
    filePath: resolve('./runtime/components/AnalyticsBanner.vue')
  })

  addImports({
    name: 'useTracking',
    from: resolve('./runtime/composables/useTracking')
  })

  addServerHandler({
    route: '/api/analytics',
    handler: resolve('./runtime/server/api/analytics')
  })
}
```

## هيكل دليل الوحدة

```
modules/analytics/
├── index.ts              ← تعريف الوحدة (وقت البناء)
└── runtime/
    ├── components/       ← مكونات Vue
    ├── composables/      ← تركيبات للاستيراد التلقائي
    ├── server/           ← مسارات خادم Nitro
    └── plugin.ts         ← إضافة Nuxt
```

دليل `runtime/` يحتوي على كود يعمل في التطبيق. كل شيء خارجه يعمل فقط في وقت البناء.

## متى تنشئ وحدة مقابل إضافة مقابل تركيبة

| الحاجة                                                      | استخدم                                    |
| --------------------------------------------------------- | -------------------------------------- |
| إضافة إعدادات وقت البناء، تسجيل مكونات/مسارات/إضافات | وحدة                                 |
| تشغيل كود عند بدء التطبيق (عميل أو خادم)                | إضافة                                 |
| منطق قابل لإعادة الاستخدام لمكونات فردية                  | تركيبة                             |
| مشاركة وظائف عبر مشاريع Nuxt متعددة         | وحدة (قابلة للنشر على npm)            |
| تكامل خاص بمشروع واحد                      | إضافة أو تركيبة عادة ما تكون كافية |

انظر أيضًا: [ما هي طبقات Nuxt؟](/ar/q/nuxt-layers) · [كيف تعمل الاستيرادات التلقائية في Nuxt؟](/ar/q/nuxt-auto-imports) · [ما هو هيكل دليل Nuxt؟](/ar/q/nuxt-directory-structure)

## المراجع

- [الوحدات](https://nuxt.com/docs/guide/concepts/modules) - وثائق Nuxt
- [دليل مؤلف الوحدة](https://nuxt.com/docs/guide/going-further/modules) - وثائق Nuxt
- [@nuxt/kit](https://nuxt.com/docs/api/kit) - وثائق Nuxt
