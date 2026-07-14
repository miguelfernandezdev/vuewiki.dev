---
order: 4
title: 'ما هيJavaScript التي تحتاج تعلمها قبل Vue؟'
difficulty: 'beginner'
tags: ['core', 'vueuse', 'watchers']
summary: 'ES Modules، التفكيك، دوال الأسهم، Promises/async-await، دوال المصفوفات (map, filter)، القوالب النصية، وعامل الانتشار.'
---

تحتاج أساسيات متينة في JavaScript الحديثة (ES6+) قبل أن يصبح Vue منطقيًا. نظام التفاعل في Vue، ونموذج المكونات، و Composition API كلها مبنية على مفاهيم JS أساسية.

## المفاهيم الأساسية

### [ES Modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules) (import/export)

كل ملف Vue يستخدم modules. تحتاج فهم التصدير المسمى مقابل الافتراضي، إعادة التصدير، وكيف يحل نظام modules المسارات.

```js
// تصدير مسمى
export function useCounter() {
  /* ... */
}

// تصدير افتراضي
export default { name: 'MyComponent' }

// استيراد
import { useCounter } from './composables/useCounter'
import MyComponent from './components/MyComponent.vue'
```

### [التفكيك (Destructuring)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)

مستخدم في كل مكان في Vue: props، قيم إرجاع composables، حالة تفاعلية.

```js
// تفكيك كائن
const { name, age } = user
const { data, error } = useFetch('/api/users')

// مع قيم افتراضية
const { page = 1, limit = 20 } = options

// تفكيك مصفوفة (أقل شيوعًا في Vue، لكن يستخدم في بعض الأنماط)
const [first, ...rest] = items
```

### [دوال الأسهم (Arrow functions)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions)

معالجات الأحداث، الخصائص المحسوبة، المراقبون، composables كلها تستخدم دوال الأسهم.

```js
const doubled = computed(() => count.value * 2)

watch(source, (newVal, oldVal) => {
  console.log(newVal)
})

const items = users.filter((u) => u.active).map((u) => u.name)
```

فهم ربط `this` مهم أيضًا. دوال الأسهم ليس لديها `this` خاص بها، ولهذا السبب يتجنب Composition API في Vue 3 `this` تمامًا ويستخدم closures بدلاً من ذلك.

### القوالب النصية (Template literals)

تستخدم في النصوص الديناميكية، الرسائل المحسوبة، وربط الفئات.

```js
const greeting = computed(() => `مرحبًا، ${user.value.name}!`)
const apiUrl = `/api/users/${userId}/posts`
```

### عامل الانتشار (Spread) ومعاملات الباقي (Rest)

تمرير الخصائص، دمج الكائنات، وسيطات الدوال.

```js
const defaults = { theme: 'light', lang: 'en' }
const config = { ...defaults, ...userPrefs }

function setup(...args) {
  /* ... */
}

const newItems = [...items, newItem]
```

### [Promises و async/await](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Asynchronous/Promises)

جلب البيانات، استدعاءات API، و `useFetch` في Nuxt كلها تتعامل مع الكود غير المتزامن.

```js
// سلسلة Promise
fetch('/api/users')
  .then((res) => res.json())
  .then((data) => console.log(data))
  .catch((err) => console.error(err))

// async/await (مفضل)
async function loadUsers() {
  try {
    const res = await fetch('/api/users')
    const data = await res.json()
    return data
  } catch (err) {
    console.error(err)
  }
}
```

### دوال المصفوفات

`v-for` يعرض القوائم، لكنك تتعامل معها بدوال المصفوفات: `map`، `filter`، `find`، `some`، `every`، `reduce`، `sort`، `flatMap`.

```js
const activeUsers = users.filter((u) => u.active)
const names = users.map((u) => u.name)
const admin = users.find((u) => u.role === 'admin')
const hasAdmin = users.some((u) => u.role === 'admin')
const total = items.reduce((sum, item) => sum + item.price, 0)
```

### التسلسل الاختياري (Optional chaining) والدمج مع القيم الفارغة (Nullish coalescing)

الوصول الآمن للخصائص عندما تكون البيانات قد تكون فارغة (شائع مع استجابات API).

```js
const city = user?.address?.city
const name = user?.name ?? 'مجهول'
const count = response?.data?.length ?? 0
```

### اختصار الكائنات والخصائص المحسوبة

تستخدم في الكائنات التفاعلية، وخيارات المكونات، وبيانات الأحداث.

```js
const name = 'أحمد'
const age = 30

// اختصار
const user = { name, age }

// أسماء خصائص محسوبة
const field = 'email'
const data = { [field]: 'ahmed@example.com' }

// دوال مختصرة
const store = {
  increment() {
    this.count++
  }
}
```

## مهم لكن ليس عاجلاً

هذه المفاهيم مهمة للعمل المتوسط/المتقدم في Vue، لكن يمكنك تعلمها بالتزامن مع Vue:

### Closures

Composition API مبني على closures. `setup()` يعيد متغيرات تفاعلية تغلق عليها template refs.

```js
function useCounter() {
  const count = ref(0)
  function increment() {
    count.value++ // increment تغلق على count
  }
  return { count, increment }
}
```

### [Proxy](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy)

نظام التفاعل في Vue 3 يستخدم `Proxy` لاعتراض الوصول إلى الخصائص والتعديل. لا تحتاج لكتابة proxies بنفسك، لكن فهم المفهوم يساعد في تصحيح مشكلات التفاعل.

```js
const handler = {
  get(target, key) {
    /* تتبع التبعية */
  },
  set(target, key, value) {
    /* تشغيل التأثيرات */
  }
}
const proxy = new Proxy(target, handler)
```

### Getters و Setters

الخصائص المحسوبة هي أساسًا getters. الخصائص المحسوبة القابلة للكتابة تستخدم كليهما.

```js
const user = {
  firstName: 'أحمد',
  lastName: 'علي',
  get fullName() {
    return `${this.firstName} ${this.lastName}`
  },
  set fullName(value) {
    const [first, last] = value.split(' ')
    this.firstName = first
    this.lastName = last
  }
}
```

### أساسيات TypeScript

ليست مطلوبة للبدء، لكن معظم مشاريع Vue 3 تستخدم TypeScript. الواجهات (Interfaces)، الأنواع العامة (Generics)، وتضييق الأنواع (Type narrowing) تصبح ذات صلة بسرعة.

## ما لا تحتاجه أولاً

- **الفئات (Classes) والـ decorators**: Vue 3 لا يستخدمها. Options API يستخدم كائنات عادية، Composition API يستخدم دوال.
- **المولدات (Generators) والتكرارات (Iterators)**: نادرًا ما تستخدم في كود Vue.
- **WeakMap/WeakSet**: Vue يستخدمها داخليًا، لكنك لن تكتبها بنفسك.
- **واجهة Web Components API**: مكونات Vue ليست مكونات ويب (إلا إذا صدّرتها صراحةً على هذا النحو).

## قائمة التحقق

| المفهوم              | لماذا هو مهم لـ Vue                      |
| -------------------- | ----------------------------------------- |
| ES Modules           | كل ملف يستورد/يصدر                        |
| التفكيك              | Props، قيم إرجاع composables، حالة تفاعلية |
| دوال الأسهم          | Computed، watchers، معالجات الأحداث        |
| القوالب النصية       | نصوص ديناميكية، روابط                     |
| الانتشار/الباقي      | دمج كائنات، تمرير خصائص                   |
| Promises/async-await | جلب البيانات، استدعاءات API               |
| دوال المصفوفات       | عرض القوائم، التصفية، التحويل             |
| التسلسل الاختياري    | وصول آمن لبيانات API                      |
| Closures             | Composition API مبني عليها                |
| Proxy (مفهوم)        | فهم تفاعل Vue                             |

انظر أيضًا: [ما هو Vue وما هي ميزاته الرئيسية؟](/ar/q/what-is-vue)

## المراجع

- [أساسيات JavaScript](https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/JavaScript_basics) - MDN
- [وحدات JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules) - MDN
- [مقدمة](https://vuejs.org/guide/introduction.html) - توثيق Vue.js
