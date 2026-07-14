---
order: 162
title: 'ما هي طبقات Nuxt ومتى تستخدمها؟'
difficulty: 'advanced'
tags: ['nuxt', 'architecture']
summary: 'الطبقات هي تطبيقات Nuxt جزئية تقوم بتوسيعها عبر الإعدادات. تشارك المكونات والتركيبات والصفحات والإعدادات عبر المشاريع.'
---

الطبقات تتيح لك مشاركة تطبيقات Nuxt جزئية عبر المشاريع. يمكن أن تتضمن الطبقة مكونات وتركيبات وصفحات وتخطيطات ووسطاء وإضافات ومسارات خادم وإعدادات. اعتبرها نموذج الوراثة في Nuxt: مشروعك يمتد طبقة واحدة أو أكثر، وكل شيء يندمج تلقائيًا.

<img src="/diagrams/en/nuxt-layers.svg" alt="مخطط يوضح مشروعًا يمتد طبقة أساسية وطبقات مشتركة" style="max-width: 100%;" />

## استخدام طبقة

أضفها إلى `extends` في إعداداتك:

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  extends: [
    '@my-org/base-layer', // من npm
    '../shared-layer', // دليل محلي
    'github:user/repo#main' // من git
  ]
})
```

كل ما توفره الطبقة (المكونات، التركيبات، الصفحات، إلخ) يصبح متاحًا في مشروعك بدون أي تكوين إضافي.

## إنشاء طبقة

الطبقة هي مشروع Nuxt صغير مع `nuxt.config.ts`:

```
my-layer/
├── nuxt.config.ts
├── components/
│   ├── BaseButton.vue
│   └── BaseCard.vue
├── composables/
│   └── useTheme.ts
├── layouts/
│   └── default.vue
├── server/
│   └── api/
│       └── health.get.ts
└── package.json
```

```ts
// my-layer/nuxt.config.ts
export default defineNuxtConfig({
  modules: ['@nuxt/ui']
})
```

المشروع المستهلك يحصل على جميع المكونات والتركيبات والتخطيطات ومسارات الخادم من الطبقة، بالإضافة إلى أي وحدات تعلنها.

## تجاوز ملفات الطبقة

مشروعك يفوز دائمًا على الطبقة. إذا كانت الطبقة توفر `components/BaseButton.vue` وأنشأت نفس الملف، فنسختك لها الأولوية.

ترتيب الأولوية (من الأعلى إلى الأدنى):

1. ملفات مشروعك
2. الطبقات الممسوحة ضوئيًا تلقائيًا من دليل `~~/layers` (مرتبة أبجديًا، Z لها أولوية أعلى من A)
3. الطبقات في `extends` (الإدخال الأول يفوز على اللاحقة)

## الطبقات الممسوحة ضوئيًا تلقائيًا

ضع الطبقات في دليل `layers/` وسيكتشفها Nuxt تلقائيًا:

```
my-app/
├── layers/
│   ├── base/
│   │   ├── nuxt.config.ts
│   │   └── components/
│   └── theme/
│       ├── nuxt.config.ts
│       └── composables/
├── nuxt.config.ts
└── pages/
```

لا حاجة لتكوين `extends` لهذه.

## مثال عملي: طبقة سمة

سمة قابلة لإعادة الاستخدام مشتركة عبر تطبيقات متعددة:

```ts
// theme-layer/app.config.ts
export default defineAppConfig({
  theme: {
    primaryColor: '#00dc82',
    darkMode: false
  }
})
```

```ts
// theme-layer/composables/useTheme.ts
export function useTheme() {
  const config = useAppConfig()
  const isDark = useState('dark', () => config.theme.darkMode)
  const toggle = () => (isDark.value = !isDark.value)
  return { isDark, toggle }
}
```

التطبيق المستهلك يتجاوز فقط ما يحتاجه:

```ts
// my-app/app.config.ts
export default defineAppConfig({
  theme: {
    primaryColor: '#ff6347' // تجاوز، darkMode يظل false
  }
})
```

## النشر كحزمة npm

```json
{
  "name": "@my-org/base-layer",
  "version": "1.0.0",
  "type": "module",
  "main": "./nuxt.config.ts",
  "dependencies": {
    "@nuxt/ui": "^3.0.0"
  }
}
```

ثم يمكن لأي مشروع `npm install @my-org/base-layer` وتوسيعه.

## تهيئة طبقة جديدة

```bash
npx nuxi init --template layer my-layer
```

## الطبقات مقابل الوحدات

|             | الطبقة                                                          | الوحدة                                                    |
| ----------- | -------------------------------------------------------------- | --------------------------------------------------------- |
| ما هي  | تطبيق Nuxt جزئي (ملفات وإعدادات)                          | إضافة وقت البناء (كود يعمل أثناء البناء)         |
| يمكن أن توفر | مكونات، صفحات، تخطيطات، تركيبات، مسارات خادم، إعدادات | أي شيء عبر API برمجي @nuxt/kit                   |
| الدمج     | قائم على الملفات، تلقائي                                          | برمجي، صريح                                    |
| التجاوز    | استبدل الملف في مشروعك                               | تكوين عبر خيارات الوحدة                              |
| استخدم عندما | مشاركة تطبيق أساسي، نظام تصميم، أو إعداد مسبق عبر المشاريع   | إضافة قدرة (تحليلات، مصادقة، تحسين صور) |

انظر أيضًا: [كيف تعمل وحدات Nuxt؟](/ar/q/nuxt-modules) · [ما هو هيكل دليل Nuxt؟](/ar/q/nuxt-directory-structure) · [كيف تنشر تطبيق Nuxt؟](/ar/q/nuxt-deployment)

## المراجع

- [الطبقات](https://nuxt.com/docs/getting-started/layers) - وثائق Nuxt
- [توسيع طبقة](https://nuxt.com/docs/guide/going-further/layers) - وثائق Nuxt
- [nuxt.config extends](https://nuxt.com/docs/api/nuxt-config#extends) - وثائق Nuxt
