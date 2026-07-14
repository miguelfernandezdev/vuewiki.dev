---
order: 43
title: 'ما الفرق بين المكون والعنصر في Vue؟'
difficulty: 'intermediate'
tags: ['components', 'core']
summary: 'العنصر هو وسم HTML عادي (<div>, <button>). المكون هو وحدة واجهة مستخدم قابلة لإعادة الاستخدام مع حالتها الخاصة ودورة حياتها وخصائصها وإصداراتها.'
---

العنصر هو وسم HTML عادي (`<div>`، `<button>`، `<input>`). المكون هو قطعة قابلة لإعادة الاستخدام من واجهة المستخدم تعرفها أنت (`<UserCard>`، `<Modal>`، `<AppHeader>`). كلاهما يُنتج [VNodes](https://vuejs.org/guide/extras/rendering-mechanism.html#virtual-dom) (عُقد DOM افتراضية) في وقت العرض، لكن Vue يتعامل معهما بشكل مختلف: العناصر تُربط مباشرة بعُقد DOM، بينما المكونات تمر عبر دورة حياة نسخة (خصائص، إعداد، حالة تفاعلية، فتحات، إصدار) قبل أن تُعرض في النهاية شجرة العناصر الخاصة بها.

## في القوالب

```vue
<template>
  <!-- Element: maps to a real <div> in the DOM -->
  <div class="container">
    <!-- Component: Vue creates an instance, runs setup, renders its template -->
    <UserCard :user="user" @click="selectUser" />

    <!-- Element: maps to a real <p> -->
    <p>{{ user.bio }}</p>
  </div>
</template>
```

<PlaygroundLink code="<template>
&#10;  <div class=&quot;container&quot;>
&#10;    <UserCard :user=&quot;user&quot; @click=&quot;selectUser&quot; />
&#10;    <p>{{ user.bio }}</p>
  </div>
</template>" />

مترجم قوالب Vue يتعامل معهما بشكل مختلف. عندما يرى وسمًا بأحرف صغيرة (`div`، `span`، `input`)، ينشئ VNode عنصر. عندما يرى اسمًا PascalCase أو kebab-case مسجلاً (`UserCard`، `user-card`)، ينشئ VNode مكون.

## ما هو VNode

VNode (عقدة افتراضية) هو كائن JavaScript عادي يصف ما يجب عرضه. Vue يبني شجرة من VNodes (DOM الافتراضي)، يقارنها بالشجرة السابقة، ويطبق الحد الأدنى من تغييرات DOM. يمكنك إنشاء VNodes يدويًا باستخدام المُساعد [`h()`](https://vuejs.org/api/render-function.html#h).

```js
import { h } from 'vue'

// Element VNode: describes a <div>
const elementVNode = h('div', { class: 'box' }, 'Hello')
// { type: 'div', props: { class: 'box' }, children: 'Hello' }

// Component VNode: describes a <UserCard> instance
const componentVNode = h(UserCard, { user: someUser })
// { type: UserCard, props: { user: someUser }, children: null }
```

حقل `type` هو الفرق الرئيسي. للعناصر، `type` هو سلسلة نصية (`'div'`). للمكونات، `type` هو كائن تعريف المكون (أو دالة إعداد).

## كيف يعالج Vue كل منهما

**VNode عنصر** (`type: 'div'`):

1. إنشاء أو تحديث عقدة DOM
2. تطبيق السمات ومستمعي الأحداث والأنماط
3. معالجة العناصر الفرعية بشكل متكرر

**VNode مكون** (`type: UserCard`):

1. إنشاء نسخة مكون (سياق تفاعلي، خصائص، فتحات)
2. تشغيل `setup()` أو ما يعادله في Options API
3. عرض قالب المكون في شجرة VNode الخاصة به
4. معالجة تلك الشجرة بشكل متكرر (التي تصل في النهاية إلى VNodes عناصر)

كل مكون، بغض النظر عن تعقيده، ينتهي به الأمر إلى شجرة من VNodes عناصر. المكونات هي طبقة تجريد فوق العناصر.

## رؤيته في دوال العرض

```js
import { h, defineComponent } from 'vue'

const Greeting = defineComponent({
  props: { name: String },
  setup(props) {
    return () => h('p', `Hello, ${props.name}`)
    //          ↑ element VNode ('p')
  }
})

// Using the component produces a component VNode
const app = () => h(Greeting, { name: 'Alice' })
//                 ↑ component VNode (Greeting)
```

عندما يعرض Vue `app`، يواجه VNode مكون `Greeting`، ينشئ نسخة، يستدعي `setup`، يحصل على VNode عنصر `h('p', ...)`، ويعرض ذلك في DOM. DOM النهائي يحتوي فقط على `<p>Hello, Alice</p>`. لا يوجد وسم `<Greeting>`.

## في Vue DevTools

يظهر Vue DevTools كلا المستويين. علامة التبويب Components تعرض شجرة المكونات (`App > Greeting`). علامة التبويب Elements في المتصفح تظهر فقط عناصر DOM (`<div id="app"> <p>Hello, Alice</p> </div>`). حدود المكونات موجودة في DOM الافتراضي لـ Vue، وليس في DOM الحقيقي.

## الفرق العملي

|                     | عنصر                 | مكون                            |
| ------------------- | ----------------------- | ------------------------------------ |
| ما هو          | وسم HTML                | وحدة واجهة مستخدم قابلة لإعادة الاستخدام                     |
| نوع VNode          | سلسلة نصية (`'div'`)        | كائن المكون                     |
| لديه نسخة        | لا                      | نعم (حالة تفاعلية، دورة حياة)      |
| لديه خصائص/إصدارات      | لا (لديه سمات)     | نعم                                  |
| لديه فتحات           | لا                      | نعم                                  |
| يظهر في DOM      | نعم                     | لا (ناتج قالب هو الذي يظهر)        |
| رؤية DevTools | علامة Elements            | علامة Components                       |
| التكلفة                | رخيص (مجرد عقدة DOM) | أعلى (نسخة + إعداد تفاعلية) |

انظر أيضًا: [ما هو DOM الافتراضي وكيف يستخدمه Vue؟](/ar/q/virtual-dom)

## المراجع

- [Rendering Mechanism](https://vuejs.org/guide/extras/rendering-mechanism.html) - Vue.js docs
- [Render Functions & JSX](https://vuejs.org/guide/extras/render-function.html) - Vue.js docs
- [Components Basics](https://vuejs.org/guide/essentials/component-basics.html) - Vue.js docs
