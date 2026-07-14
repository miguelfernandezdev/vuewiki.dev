---
order: 132
title: 'كيف تتعامل مع التدويل (i18n) في Vue؟'
difficulty: 'intermediate'
tags: ['architecture', 'v-model']
summary: 'استخدم vue-i18n لتطبيقات Vue أو @nuxtjs/i18n لـ Nuxt. توفر هذه المكتبات تبديل اللغة بشكل تفاعلي، واستيفاء النصوص، وصيغ الجمع، وترجمات التحميل البطيء.'
---

الحل القياسي هو `vue-i18n` لتطبيقات Vue و `@nuxtjs/i18n` لـ Nuxt. توفر تبديل اللغة بشكل تفاعلي، واستيفاء الرسائل، وصيغ الجمع، وتنسيق التاريخ/الأرقام، وترجمات التحميل البطيء. للاحتياجات البسيطة، يمكنك بناء نظام i18n خفيف باستخدام composable وملفات JSON.

## إعداد vue-i18n

```bash
npm install vue-i18n
```

```ts
// i18n/index.ts
import { createI18n } from 'vue-i18n'
import en from './locales/en.json'
import es from './locales/es.json'

export const i18n = createI18n({
  locale: 'en',
  fallbackLocale: 'en',
  messages: { en, es }
})
```

```json
// i18n/locales/en.json
{
  "greeting": "Hello, {name}!",
  "items": "No items | One item | {count} items",
  "nav": {
    "home": "Home",
    "about": "About"
  }
}
```

```json
// i18n/locales/es.json
{
  "greeting": "¡Hola, {name}!",
  "items": "Sin elementos | Un elemento | {count} elementos",
  "nav": {
    "home": "Inicio",
    "about": "Acerca de"
  }
}
```

```ts
// main.ts
import { i18n } from './i18n'

const app = createApp(App)
app.use(i18n)
app.mount('#app')
```

## استخدام الترجمات في المكونات

```vue
<script setup>
import { useI18n } from 'vue-i18n'

const { t, locale } = useI18n()
</script>

<template>
  <p>{{ t('greeting', { name: 'ميغيل' }) }}</p>
  <p>{{ t('items', 5) }}</p>

  <nav>
    <a href="/">{{ t('nav.home') }}</a>
    <a href="/about">{{ t('nav.about') }}</a>
  </nav>

  <select v-model="locale">
    <option value="en">English</option>
    <option value="es">Español</option>
  </select>
</template>
```

<PlaygroundLink code="<script setup>
import { useI18n } from 'vue-i18n'
&#10;const { t, locale } = useI18n()
</script>
&#10;<template>
  <p>{{ t('greeting', { name: 'Miguel' }) }}</p>
  <p>{{ t('items', 5) }}</p>
&#10;  <nav>
    <a href=&quot;/&quot;>{{ t('nav.home') }}</a>
    <a href=&quot;/about&quot;>{{ t('nav.about') }}</a>
  </nav>
&#10;  <select v-model=&quot;locale&quot;>
    <option value=&quot;en&quot;>English</option>
    <option value=&quot;es&quot;>Español</option>
  </select>
</template>" />

تغيير `locale` يبدّل جميع الترجمات عبر التطبيق بشكل تفاعلي.

## صيغ الجمع (Pluralization)

يستخدم vue-i18n صيغًا مفصولة بالأنبوب: صفر | واحد | كثير.

```json
{
  "messages": "لا توجد رسائل | رسالة واحدة | {count} رسائل"
}
```

```vue
<p>{{ t('messages', 0) }}</p>
<!-- لا توجد رسائل -->
<p>{{ t('messages', 1) }}</p>
<!-- رسالة واحدة -->
<p>{{ t('messages', 42) }}</p>
<!-- 42 رسائل -->
```

<PlaygroundLink code="<p>{{ t('messages', 0) }}</p>
&#10;<p>{{ t('messages', 1) }}</p>
&#10;<p>{{ t('messages', 42) }}</p>" />

## تنسيق التاريخ والأرقام

```ts
const i18n = createI18n({
  locale: 'en',
  datetimeFormats: {
    en: {
      short: { year: 'numeric', month: 'short', day: 'numeric' }
    },
    es: {
      short: { year: 'numeric', month: 'short', day: 'numeric' }
    }
  },
  numberFormats: {
    en: {
      currency: { style: 'currency', currency: 'USD' }
    },
    es: {
      currency: { style: 'currency', currency: 'EUR' }
    }
  }
})
```

```vue
<p>{{ d(new Date(), 'short') }}</p>
<!-- Jun 1, 2026 / 1 jun 2026 -->
<p>{{ n(99.99, 'currency') }}</p>
<!-- $99.99 / 99,99 € -->
```

<PlaygroundLink code="<p>{{ d(new Date(), 'short') }}</p>
&#10;<p>{{ n(99.99, 'currency') }}</p>" />

## التحميل البطيء للترجمات

للتطبيقات التي تحتوي على العديد من اللغات، حمل الترجمات عند الطلب بدلاً من تضمينها جميعًا:

```ts
async function loadLocale(locale: string) {
  const messages = await import(`./locales/${locale}.json`)
  i18n.global.setLocaleMessage(locale, messages.default)
  i18n.global.locale.value = locale
}
```

```vue
<select @change="loadLocale(($event.target as HTMLSelectElement).value)">
  <option value="en">English</option>
  <option value="es">Español</option>
  <option value="fr">Français</option>
</select>
```

<PlaygroundLink code="<select @change=&quot;loadLocale(($event.target as HTMLSelectElement).value)&quot;>
  <option value=&quot;en&quot;>English</option>
  <option value=&quot;es&quot;>Español</option>
  <option value=&quot;fr&quot;>Français</option>
</select>" />

فقط اللغة النشطة موجودة في الحزمة. البقية تُحمل عند الاختيار.

## Nuxt i18n

`@nuxtjs/i18n` يضيف التوجيه، تحسين محركات البحث (SEO)، ودعم SSR فوق vue-i18n:

```bash
npx nuxi module add i18n
```

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  modules: ['@nuxtjs/i18n'],
  i18n: {
    locales: [
      { code: 'en', file: 'en.json', name: 'English' },
      { code: 'es', file: 'es.json', name: 'Español' }
    ],
    defaultLocale: 'en',
    lazy: true,
    langDir: 'locales/',
    strategy: 'prefix_except_default'
  }
})
```

يمنحك هذا:

- `/about` للإنجليزية، `/es/about` للإسبانية
- `<html lang="es">` يُضبط تلقائيًا
- `useLocalePath()` للروابط الواعية باللغة
- ترجمات محملة ببطء لكل مسار

```vue
<script setup>
const localePath = useLocalePath()
const { locale, setLocale } = useI18n()
</script>

<template>
  <NuxtLink :to="localePath('/about')">{{ $t('nav.about') }}</NuxtLink>
  <button @click="setLocale('es')">Español</button>
</template>
```

<PlaygroundLink code="<script setup>
const localePath = useLocalePath()
const { locale, setLocale } = useI18n()
</script>
&#10;<template>
  <NuxtLink :to=&quot;localePath('/about')&quot;>{{ $t('nav.about') }}</NuxtLink>
  <button @click=&quot;setLocale('es')&quot;>Español</button>
</template>" />

## نهج DIY خفيف

للتطبيقات الصغيرة التي لا تحتاج إلى صيغ الجمع أو التنسيق، يعمل composable مع ملفات JSON:

```ts
// composables/useI18n.ts
const locale = ref('en')
const messages: Record<string, Record<string, string>> = {}

export function useI18n() {
  function t(key: string): string {
    return messages[locale.value]?.[key] ?? key
  }

  async function setLocale(lang: string) {
    if (!messages[lang]) {
      const mod = await import(`../locales/${lang}.json`)
      messages[lang] = mod.default
    }
    locale.value = lang
  }

  return { t, locale, setLocale }
}
```

هذا أبسط لكنه يفتقر إلى صيغ الجمع، والاستيفاء، وتنسيق التاريخ، ودعم النظام البيئي لـ vue-i18n.

## متى تستخدم ماذا

| الاحتياج                                           | الحل                           |
| -------------------------------------------------- | ------------------------------ |
| i18n كامل مع صيغ الجمع والتنسيق والأدوات            | vue-i18n                       |
| Nuxt مع مسارات مترجمة وتحسين محركات البحث           | @nuxtjs/i18n                   |
| تطبيق صغير، نصوص قليلة، لا قواعد جمع                 | composable DIY                 |
| موقع ثابت ببضع صفحات لكل لغة                       | ملفات markdown منفصلة لكل لغة |

انظر أيضًا: [كيف يعمل نظام الإضافات في Vue؟](/ar/q/plugin-system) · [ما هو composable؟](/ar/q/what-is-a-composable) · [كيف يعمل التوجيه القائم على الملفات في Nuxt؟](/ar/q/nuxt-file-based-routing)

## المراجع

- [vue-i18n](https://vue-i18n.intlify.dev/) - توثيق vue-i18n
- [@nuxtjs/i18n](https://i18n.nuxtjs.org/) - توثيق Nuxt i18n
- [Intl API](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl) - MDN
