---
order: 61
title: 'ما هو getCurrentInstance() ولماذا يجب تجنبه؟'
difficulty: 'advanced'
tags: ['composition-api', 'pinia', 'vueuse', 'provide-inject']
summary: "getCurrentInstance() يعرض الحالة الداخلية للمكون. إنها API داخلية لمؤلفي المكتبات، وليس لكود التطبيق، لأنها قد تنكسر بين الإصدارات."
---

[`getCurrentInstance()`](https://vuejs.org/api/composition-api-setup.html#getcurrentinstance) يُرجع مثيل المكون الداخلي أثناء `setup()`. يعرض الداخل مثل `$el`، `$parent`، `$refs`، `$emit`، proxy المكون، والحالة الداخلية بأكملها. إنها مخرج طوارئ لمؤلفي المكتبات، وليس كود التطبيق. فريق Vue يحددها صراحة كـ API داخلية، مما يعني أنها يمكن أن تتغير بين الإصدارات الثانوية دون تحذير. إذا استخدمتها في تطبيقك، فأنت تقترن بتفاصيل تنفيذ قد تنكسر مع أي تحديث لـ Vue.

## ما تعيده

```ts
import { getCurrentInstance } from 'vue'

const instance = getCurrentInstance()

// instance.proxy — الواجهة العامة (مثل `this` في Options API)
// instance.type — تعريف/خيارات المكون
// instance.parent — مثيل المكون الأب
// instance.appContext — سياق مستوى التطبيق (الإضافات، التوجيهات، provides)
// instance.emit — دالة emit
// instance.props — props الحالية
```

تعمل فقط داخل `setup()` أو خطافات دورة الحياة. استدعاؤها في `setTimeout` أو `Promise.then` أو أي رد اتصال غير متزامن بعد اكتمال `setup` يُرجع `null`:

```ts
onMounted(() => {
  const instance = getCurrentInstance() // يعمل

  setTimeout(() => {
    const instance = getCurrentInstance() // null
  }, 1000)
})
```

## لماذا يلجأ الناس إليها

معظم الاستخدامات تقع في ثلاث فئات، جميعها لديها بدائل مناسبة:

### 1. الوصول إلى عنصر DOM للمكون

```ts
// سيء: استخدام getCurrentInstance
const instance = getCurrentInstance()
const el = instance?.proxy?.$el

// جيد: مرجع قالب
const elementRef = ref<HTMLElement>()
onMounted(() => {
  elementRef.value // عنصر DOM
})
```

### 2. الوصول إلى سياق مستوى التطبيق (router، i18n، إضافات مخصصة)

```ts
// سيء: التنقيب في appContext
const instance = getCurrentInstance()
const router = instance?.appContext.config.globalProperties.$router

// جيد: استخدم composable الذي توفره المكتبة
const router = useRouter()
const i18n = useI18n()
```

### 3. الوصول إلى مثيلات الأب/الطفل

```ts
// سيء: اجتياز شجرة المكونات
const instance = getCurrentInstance()
const parentData = instance?.parent?.proxy?.someData

// جيد: props، emit، provide/inject
const someData = inject<string>('someData')
```

## عندما يستخدمها مؤلفو المكتبات بشكل مشروع

المكتبات مثل VueUse و Vue Router و Pinia تستخدم `getCurrentInstance` داخليًا لأنها تحتاج:

- الربط بدورة حياة المكون من خارج `<script setup>`
- الوصول إلى سياق التطبيق لتسجيل الإضافات
- قراءة شجرة المكونات لتكامل أدوات المطورين

على سبيل المثال، `useRouter()` داخليًا تستدعي `getCurrentInstance()` للوصول إلى مثيل الموجه الذي تم تثبيته عبر `app.use(router)`. لكن المكتبة تغلف هذا في API عامة مستقرة بحيث لا يلمس كودك المثيل مباشرة أبدًا.

## المخاطر

1. **لا سلامة أنواع**: نوع المثيل الداخلي ليس جزءًا من API العامة لـ TypeScript في Vue. ستقوم بالتحويل إلى `any` في كل مكان.

2. **ينكسر عند التحديثات**: هيكل المكون الداخلي لـ Vue تغير بين 3.0 و 3.2 و 3.3 و 3.4. الكود الذي وصل إلى `instance.setupState` أو `instance.ctx` انكسر عبر الإصدارات.

3. **لا يعمل في سياقات غير متزامنة**: إذا كان composable الخاص بك يفعل أي شيء غير متزامن، `getCurrentInstance()` يُرجع `null` بعد أول `await`، مما يؤدي إلى أخطاء متقطعة.

4. **اختلافات SSR**: هيكل المثيل يختلف بين تقديم العميل والخادم، لذا الكود الذي يعمل في المتصفح قد ينهار أثناء SSR.

## ملخص

| الاحتياج                      | استخدم بدلاً من ذلك                              |
| ----------------------------- | ----------------------------------------------- |
| عنصر DOM                      | مرجع قالب                                       |
| Router، i18n، إضافات مخصصة    | composables الخاصة بها (`useRouter`, `useI18n`) |
| بيانات المكون الأب            | `inject()`                                      |
| إصدار emit من composable      | مرر `emit` كمعامل                               |
| سياق التطبيق في مكتبة         | `getCurrentInstance()` مقبول (لفّه)             |
| كود التطبيق                   | لا تستخدم `getCurrentInstance()` أبدًا          |

انظر أيضًا: [ما هو Provide/Inject؟](/ar/q/provide-inject) · [كيف تعمل مراجع القوالب؟](/ar/q/template-refs)

## المراجع

- [getCurrentInstance](https://vuejs.org/api/composition-api-setup.html#getcurrentinstance) - وثائق Vue.js
- [provide](https://vuejs.org/api/composition-api-dependency-injection.html#provide) - وثائق Vue.js
- [مراجع القوالب](https://vuejs.org/guide/essentials/template-refs.html) - وثائق Vue.js
