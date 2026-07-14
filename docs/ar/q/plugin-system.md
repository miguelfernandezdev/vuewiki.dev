---
order: 130
title: 'كيف يعمل نظام الإضافات في Vue؟'
difficulty: 'intermediate'
tags: ['architecture', 'provide-inject']
summary: 'الإضافات تضيف وظائف على مستوى التطبيق عبر app.use(). داخل install()، يمكنك تسجيل مكونات عامة، توجيهات، قيم provide، أو إضافة خصائص.'
---

الإضافة هي طريقة لإضافة وظائف على مستوى التطبيق إلى Vue. تقوم بتثبيتها باستخدام `app.use()`، وداخل دالة `install` الخاصة بالإضافة يمكنك تسجيل مكونات عامة، توجيهات، قيم provide للحقن، أو إضافة خصائص عامة.

## هيكل الإضافة

الإضافة إما كائن بطريقة `install` أو دالة عادية:

```ts
import type { App } from 'vue'

// شكل الكائن
const myPlugin = {
  install(app: App, options?: { debug: boolean }) {
    // سجل الأشياء هنا
  }
}

// شكل الدالة
function myPlugin(app: App, options?: { debug: boolean }) {
  // سجل الأشياء هنا
}

// الاستخدام
app.use(myPlugin, { debug: true })
```

## ما يمكنك فعله داخل install

```ts
import type { App } from 'vue'

const uiPlugin = {
  install(app: App) {
    // مكون عام (متاح في جميع القوالب)
    app.component('AppButton', AppButton)

    // توجيه عام
    app.directive('focus', { mounted: (el) => el.focus() })

    // Provide خدمة لـ inject()
    app.provide(httpKey, axiosInstance)

    // خاصية عامة (متاحة كـ this.$http في Options API)
    app.config.globalProperties.$http = axiosInstance
  }
}
```

## مفاتيح الحقن ذات النوع

المفاتيح النصية مثل `'http'` يمكن أن تتصادم بين الإضافات. استخدم رموز `InjectionKey<T>` للأمان من حيث النوع والتفرد:

```ts
import type { InjectionKey } from 'vue'
import type { AxiosInstance } from 'axios'

export const httpKey: InjectionKey<AxiosInstance> = Symbol('http')
export const configKey: InjectionKey<AppConfig> = Symbol('appConfig')

const apiPlugin = {
  install(app: App, options: AppConfig) {
    app.provide(httpKey, axios.create({ baseURL: options.apiUrl }))
    app.provide(configKey, options)
  }
}
```

## استهلاك قيم الإضافة باستخدام composable

قم بلف `inject` في composable يلقي خطأ واضحًا إذا لم يتم تثبيت الإضافة:

```ts
import { inject } from 'vue'
import { httpKey } from '@/plugins/api'

export function useHttp() {
  const http = inject(httpKey)
  if (!http) {
    throw new Error(
      'API plugin not installed. Did you forget app.use(apiPlugin)?'
    )
  }
  return http
}
```

المكونات تستخدم composable دون معرفة مفتاح الحقن:

```vue
<script setup>
const http = useHttp()

const { data } = await http.get('/users')
</script>
```

<PlaygroundLink code="<script setup>
const http = useHttp()
&#10;const { data } = await http.get('/users')
</script>" />

## إضافة مع خيارات (مع تحديد النوع)

```ts
import type { App, Plugin } from 'vue'

interface I18nOptions {
  locale: string
  messages: Record<string, Record<string, string>>
}

const i18nPlugin: Plugin<[I18nOptions]> = {
  install(app: App, options: I18nOptions) {
    const t = (key: string) => options.messages[options.locale]?.[key] ?? key

    app.provide(i18nKey, { t, locale: options.locale })
    app.config.globalProperties.$t = t
  }
}

// main.ts
app.use(i18nPlugin, {
  locale: 'en',
  messages: {
    en: { greeting: 'Hello' },
    es: { greeting: 'Hola' }
  }
})
```

## متى تكتب إضافة مقابل composable

| الاحتياج                                                 | الاستخدام                                       |
| -------------------------------------------------------- | ----------------------------------------------- |
| إعداد على مستوى التطبيق يعمل مرة واحدة عند بدء التشغيل    | إضافة                                           |
| مكونات عامة، توجيهات، أو خصائص                            | إضافة                                           |
| منطق قابل لإعادة الاستخدام تستهلكه مكونات فردية            | Composable                                      |
| تكامل مكتبات خارجية (تحليلات، i18n، HTTP)                 | إضافة تقوم بـ provide، composable يستهلك         |

انظر أيضًا: [ما هو composable؟](/ar/q/what-is-a-composable) · [كيف تتعامل مع i18n في Vue؟](/ar/q/i18n-vue) · [كيف تنظم مشروع Vue كبير؟](/ar/q/large-project-structure)

## المراجع

- [الإضافات](https://vuejs.org/guide/reusability/plugins.html) - وثائق Vue.js
- [app.use()](https://vuejs.org/api/application.html#app-use) - وثائق Vue.js
- [Provide / Inject](https://vuejs.org/guide/components/provide-inject.html) - وثائق Vue.js
