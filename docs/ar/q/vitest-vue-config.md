---
order: 115
title: 'كيف تهيئ Vitest لمشروع Vue؟'
difficulty: 'intermediate'
tags: ['testing', 'tooling', 'pinia', 'vite', 'vitest', 'provide-inject']
summary: 'Vitest يعيد استخدام إعدادات Vite الخاصة بك. أضف @vue/test-utils + jsdom/happy-dom. هيئ في vitest.config.ts أو داخل vite.config.ts تحت test.'
---

Vitest هو مشغل اختبارات مبني على Vite. يفهم ملفات `.vue` و TypeScript و JSX مباشرة لأنه يعيد استخدام إعدادات Vite الخاصة بك. بالاشتراك مع `@vue/test-utils` لتركيب المكونات و `jsdom` أو `happy-dom` لمحاكاة DOM، فهو الإعداد القياسي للاختبارات في مشاريع Vue 3.

## التثبيت

```bash
npm install -D vitest @vue/test-utils happy-dom
```

## الإعداد

Vitest يمكنه القراءة من `vite.config.ts` مباشرة. أضف كتلة `test`:

```ts
// vite.config.ts
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()],
  test: {
    environment: 'happy-dom',
    globals: true
  }
})
```

أو استخدم `vitest.config.ts` منفصل إذا أردت إبقاء الأمور معزولة:

```ts
// vitest.config.ts
import { defineConfig, mergeConfig } from 'vitest/config'
import viteConfig from './vite.config'

export default mergeConfig(
  viteConfig,
  defineConfig({
    test: {
      environment: 'happy-dom',
      globals: true,
      include: ['src/**/*.{test,spec}.{ts,tsx}']
    }
  })
)
```

مع `globals: true`، لست بحاجة لاستيراد `describe`، `it`، `expect` في كل ملف اختبار. أضف الأنواع إلى tsconfig الخاص بك:

```json
{
  "compilerOptions": {
    "types": ["vitest/globals"]
  }
}
```

## كتابة اختبار مكون

```ts
// src/components/__tests__/Counter.test.ts
import { mount } from '@vue/test-utils'
import Counter from '../Counter.vue'

describe('Counter', () => {
  it('يعرض العدد الأولي', () => {
    const wrapper = mount(Counter, {
      props: { initial: 5 }
    })
    expect(wrapper.text()).toContain('5')
  })

  it('يزيد عند النقر', async () => {
    const wrapper = mount(Counter)
    await wrapper.find('button').trigger('click')
    expect(wrapper.text()).toContain('1')
  })

  it('يصدر حدث التحديث', async () => {
    const wrapper = mount(Counter)
    await wrapper.find('button').trigger('click')
    expect(wrapper.emitted('update')).toHaveLength(1)
    expect(wrapper.emitted('update')![0]).toEqual([1])
  })
})
```

## اختبار composable

الـ Composables لا تحتاج إلى مكون. استخدم `withSetup` أو اختبرها مباشرة:

```ts
// composables/__tests__/useCounter.test.ts
import { useCounter } from '../useCounter'

describe('useCounter', () => {
  it('يبدأ بالقيمة الأولية', () => {
    const { count } = useCounter(10)
    expect(count.value).toBe(10)
  })

  it('يزيد', () => {
    const { count, increment } = useCounter()
    increment()
    expect(count.value).toBe(1)
  })
})
```

إذا كان composable يستخدم خطافات دورة الحياة أو provide/inject، قم بتركيبه داخل مكون غلاف:

```ts
import { mount } from '@vue/test-utils'
import { useRoute } from 'vue-router'

function withSetup<T>(composable: () => T) {
  let result: T
  mount({
    setup() {
      result = composable()
      return () => {}
    }
  })
  return result!
}
```

## الاختبار مع Pinia

أنشئ نسخة Pinia جديدة لكل اختبار:

```ts
import { setActivePinia, createPinia } from 'pinia'
import { useCartStore } from '../stores/cart'

describe('مخزن السلة', () => {
  beforeEach(() => {
    setActivePinia(createPinia())
  })

  it('يبدأ فارغًا', () => {
    const cart = useCartStore()
    expect(cart.items).toEqual([])
    expect(cart.total).toBe(0)
  })

  it('يضيف عنصرًا', () => {
    const cart = useCartStore()
    cart.addItem({ id: '1', name: 'قميص', price: 25, qty: 1 })
    expect(cart.items).toHaveLength(1)
    expect(cart.total).toBe(25)
  })
})
```

## تشغيل الاختبارات

```bash
# تشغيل مرة واحدة
npx vitest run

# وضع المراقبة (إعادة التشغيل عند تغيير الملفات)
npx vitest

# مع تغطية
npx vitest run --coverage

# ملف واحد
npx vitest run src/components/__tests__/Counter.test.ts
```

أضف نصوصًا إلى `package.json`:

```json
{
  "scripts": {
    "test": "vitest",
    "test:run": "vitest run",
    "test:coverage": "vitest run --coverage"
  }
}
```

## happy-dom مقابل jsdom

|               | happy-dom                   | jsdom                                   |
| ------------- | --------------------------- | --------------------------------------- |
| السرعة        | أسرع                        | أبطأ                                    |
| التوافق       | يغطي معظم حالات الاستخدام   | واجهة برمجة DOM أكثر اكتمالاً            |
| الأفضل لـ     | اختبارات الوحدة، اختبارات المكونات | اختبارات تحتاج دقة كاملة لواجهة برمجة المتصفح |

ابدأ بـ `happy-dom`. انتقل إلى `jsdom` فقط إذا واجهت واجهة برمجة مفقودة.

## خيارات الإعداد الرئيسية

```ts
test: {
  environment: 'happy-dom',       // تنفيذ DOM
  globals: true,                   // لا حاجة لاستيراد describe/it/expect
  include: ['src/**/*.test.ts'],   // أنماط ملفات الاختبار
  coverage: {
    provider: 'v8',                // أو 'istanbul'
    include: ['src/**/*.{ts,vue}'],
    exclude: ['src/**/*.test.ts']
  },
  setupFiles: ['./src/test/setup.ts'] // إعداد عام (مثل المطابقات المخصصة)
}
```

انظر أيضًا: [كيف تختبر مكونات Vue باستخدام Vitest؟](/ar/q/testing-with-vitest) · [ما هو Vite؟](/ar/q/what-is-vite) · [كيف تساعد Vue DevTools في التصحيح؟](/ar/q/vue-devtools)

## المراجع

- [إعداد Vitest](https://vitest.dev/config/) - وثائق Vitest
- [الاختبارات](https://vuejs.org/guide/scaling-up/testing.html) - وثائق Vue.js
- [Vue Test Utils](https://test-utils.vuejs.org/) - وثائق Vue Test Utils
