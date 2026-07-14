---
order: 114
title: 'كيف تختبر مكونات Vue باستخدام Vitest؟'
difficulty: 'intermediate'
tags: ['testing', 'vitest', 'v-model']
summary: 'Vitest + @vue/test-utils: mount() لاختبارات التكامل مع الأطفال، shallowMount() لاختبارات المكونات الأصلية المعزولة. يعمل في jsdom أو happy-dom.'
---

يدير Vitest اختبارات مكونات Vue باستخدام `@vue/test-utils` لتثبيت المكونات وواجهة التأكيد الخاصة بـ Vitest. تُنفذ الاختبارات في بيئة DOM محاكاة (jsdom أو happy-dom)، وليس متصفحاً حقيقياً، مما يحافظ على سرعة حلقة التغذية الراجعة. المقابل هو أن واجهات برمجة المتصفح المحددة مُحاكاة. للسلوك الفعلي للمتصفح، فكر في Playwright أو Cypress.

## تثبيت مكون

`@vue/test-utils` يعطيك استراتيجيتين للتثبيت. `mount` يعرض شجرة المكون الكاملة بما في ذلك الأطفال، وهو جيد لاختبارات نمط التكامل حيث سلوك الطفل مهم. `shallowMount` يستبدل المكونات الفرعية بنماذج بديلة، وهو مفيد عندما تريد اختبار مكون أصلي بشكل معزول دون جلب أطفال معقدين.

```ts
import { describe, it, expect } from 'vitest'
import { mount, shallowMount } from '@vue/test-utils'
import TodoList from '../TodoList.vue'

describe('TodoList', () => {
  it('renders the list items', () => {
    // mount renders child components (integration)
    const wrapper = mount(TodoList, {
      props: { items: ['Buy milk', 'Walk the dog'] }
    })

    const items = wrapper.findAll('li')
    expect(items).toHaveLength(2)
    expect(items[0].text()).toBe('Buy milk')
  })

  it('renders empty state when no items', () => {
    // shallowMount stubs children (unit)
    const wrapper = shallowMount(TodoList, {
      props: { items: [] }
    })

    expect(wrapper.find('[data-testid="empty"]').exists()).toBe(true)
    expect(wrapper.text()).toContain('No tasks')
  })
})
```

استخدم `wrapper.find()` لتحديد موقع عنصر واحد و `wrapper.findAll()` لعناصر متعددة. فضّل سمات `data-testid` على كلاسات CSS أو وسوم العناصر. إنها تعبر عن القصد ومقاومة لإعادة هيكلة الأنماط.

## اختبار تفاعلات المستخدم

تفاعلات DOM غير متزامنة في Vue لأن الإطار يجمّع تحديثات DOM. دائماً استخدم `await` مع استدعاءات `trigger()` و `setValue()`، ثم اختبر ضد الحالة المحدّثة.

```ts
import { describe, it, expect } from 'vitest'
import { mount } from '@vue/test-utils'
import Counter from '../Counter.vue'

describe('Counter', () => {
  it('increments when the button is clicked', async () => {
    const wrapper = mount(Counter)

    expect(wrapper.find('[data-testid="count"]').text()).toBe('0')

    await wrapper.find('button').trigger('click')

    expect(wrapper.find('[data-testid="count"]').text()).toBe('1')
  })

  it('updates from text input', async () => {
    const wrapper = mount(Counter)

    await wrapper.find('input').setValue('hello')

    // setValue triggers the input event and updates the value
    expect(wrapper.find('[data-testid="output"]').text()).toBe('hello')
  })
})
```

إذا كنت بحاجة إلى انتظار شيء يتجاوز دورة العرض التالية، استخدم الأداة المناسبة. لتحديثات Vue DOM المعلقة، استخدم `await nextTick()`. لحلول Promise المعلقة (مثل استدعاءات API)، استخدم `await flushPromises()` من `@vue/test-utils`. للمؤقتات (`setTimeout`)، استخدم المؤقتات الوهمية في Vitest (`vi.useFakeTimers()`).

## اختبار الخصائص والأحداث المُرسلة

المكونات تتواصل للخارج عبر emits. `wrapper.emitted()` يعيد كائنًا حيث كل مفتاح هو اسم الحدث والقيمة هي مصفوفة من المصفوفات (مصفوفة داخلية لكل إرسال، كل منها يحمل الوسائط التي مُررت في ذلك الوقت).

```ts
import { describe, it, expect } from 'vitest'
import { mount } from '@vue/test-utils'
import CheckboxItem from '../CheckboxItem.vue'

describe('CheckboxItem', () => {
  it('emits update:modelValue with the new value when toggled', async () => {
    const wrapper = mount(CheckboxItem, {
      props: {
        label: 'Accept terms',
        modelValue: false
      }
    })

    await wrapper.find('input[type="checkbox"]').setValue(true)

    // emitted() returns { 'update:modelValue': [[true]] }
    // outer array = emissions, inner array = arguments per emission
    const emissions = wrapper.emitted('update:modelValue')
    expect(emissions).toBeTruthy()
    expect(emissions![0]).toEqual([true])
  })
})
```

## اختبار composables

الـ composables هي دوال عادية. اختبرها باستدعائها مباشرة والتأكيد على المراجع المُعادة. لا حاجة لتثبيت مكون، مما يجعل هذه الاختبارات الأبسط في الكتابة.

```ts
import { it, expect } from 'vitest'
import { useCounter } from '../composables/useCounter'

it('starts at zero and increments', () => {
  const { count, increment } = useCounter()

  expect(count.value).toBe(0)
  increment()
  expect(count.value).toBe(1)
})
```

تحذير واحد: الـ composables التي تستخدم خطافات دورة الحياة (`onMounted`، `onUnmounted`) تحتاج إلى العمل داخل سياق مكون. لفها في مكون مضيف ضئيل باستخدام `mount` مع دالة `setup`، أو استخدم نمط المساعد `withSetup` الموثق في دليل اختبار Vue.

## المحاكاة

استخدم `vi.fn()` لإنشاء استدعاء وهمي يمكنك تمريره كخاصية والتأكيد عليه. استخدم `vi.mock()` لاستبدال وحدة كاملة، وهو مفيد لمحاكاة استدعاءات API أو خدمات طرف ثالث.

```ts
import { describe, it, expect, vi } from 'vitest'
import { mount, flushPromises } from '@vue/test-utils'
import UserProfile from '../UserProfile.vue'
import * as api from '../api/users'

// Replace the entire module — the mock is hoisted to the top of the file
vi.mock('../api/users')

describe('UserProfile', () => {
  it('displays the user name after loading', async () => {
    vi.mocked(api.getUser).mockResolvedValue({ id: 1, name: 'Ana García' })

    const wrapper = mount(UserProfile, { props: { userId: 1 } })

    await flushPromises() // wait for the async call to resolve

    expect(wrapper.find('[data-testid="name"]').text()).toBe('Ana García')
  })

  it('calls the onSave callback prop when the form is submitted', async () => {
    const onSave = vi.fn()
    const wrapper = mount(UserProfile, {
      props: { userId: 1, onSave }
    })

    await wrapper.find('form').trigger('submit')

    expect(onSave).toHaveBeenCalledOnce()
  })
})
```

## ما يجب اختباره

ركّز على السلوك الملاحظ من الخارج: ما يراه المستخدم أو ما يتواصل به المكون مع والده.

| الاختبار | مثال |
| ------------------------ | ---------------------------------------------------------- |
| العرض بناءً على الخصائص | المكون يُظهر "حالة فارغة" عندما `items=[]` |
| تفاعلات المستخدم | الضغط على زر ← العداد يزيد |
| الأحداث المُرسلة | تبديل checkbox ← يُرسل `update:modelValue` بالقيمة الجديدة |
| السلوك المحسوب | القائمة المصفاة تُظهر العناصر المطابقة فقط |
| الحالات الحدية | إدخال فارغ، قيم حدية، خصائص null/undefined |

ما لا يجب اختباره: تفاصيل التنفيذ مثل الشكل الداخلي للحالة التفاعلية (اختبار أن `count` مخزنة كـ `ref` مقابل `reactive`)، سلوك الإطار (`v-if` يعمل بشكل صحيح هو مسؤولية Vue، وليس مسؤوليتك)، أو تنسيق CSS.

المبدأ التوجيهي: إذا كان يمكنك إعادة هيكلة التنفيذ دون تغيير السلوك المواجه للمستخدم، يجب أن يظل الاختبار ناجحاً.

---

انظر أيضاً: [كيف تُعدّل Vitest لمشروع Vue؟](/ar/q/vitest-vue-config) · [ما هي الأنماط المضادة الشائعة في قواعد Vue الكبيرة؟](/ar/q/vue-anti-patterns) · [كيف تساعد أدوات Vue DevTools في التصحيح؟](/ar/q/vue-devtools)

## المراجع

- [Testing](https://vuejs.org/guide/scaling-up/testing.html) - توثيق Vue.js
- [Vue Test Utils](https://test-utils.vuejs.org/) - توثيق Vue Test Utils
- [Vitest](https://vitest.dev/) - توثيق Vitest
