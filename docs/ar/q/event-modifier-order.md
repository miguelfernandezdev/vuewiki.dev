---
order: 18
title: 'ما هي معدّلات الأحداث ولماذا الترتيب مهم؟'
difficulty: 'intermediate'
tags: ['directives']
summary: 'المعدّلات تُترجم من اليسار إلى اليمين. .prevent.self و .self.prevent ينتجان سلوكًا مختلفًا. الترتيب مهم لأن كل معدّل يحول سلسلة المعالج.'
---

معدّلات الأحداث هي لواحق على `v-on` (أو `@`) تتعامل مع أنماط الأحداث الشائعة بشكل تصريحي. يقوم Vue بترجمتها إلى JavaScript بالترتيب الذي تكتبه بالضبط، وهذا الترتيب يغيّر السلوك.

## الترتيب مهم

يقوم Vue بتوليد كود لكل معدّل من اليسار إلى اليمين. `.prevent.self` و `.self.prevent` ينتجان نتائج مختلفة:

```ts
// @click.prevent.self يُترجم إلى:
event.preventDefault() // يُشغّل أولاً، على كل النقرات
if (event.target !== event.currentTarget) return
handler()

// @click.self.prevent يُترجم إلى:
if (event.target !== event.currentTarget) return // تحقق أولاً
event.preventDefault() // يُشغّل فقط إذا كانت النقرة على العنصر نفسه
handler()
```

عمليًا:

```vue
<template>
  <!-- .prevent.self: يمنع الافتراضي على الأطفال أيضًا -->
  <div @click.prevent.self="handleClick">
    <a href="/page">رابط</a>
    <!-- تم منع الافتراضي حتى لو كانت النقرة على الطفل -->
  </div>

  <!-- .self.prevent: يمنع الافتراضي فقط على الـ div نفسه -->
  <div @click.self.prevent="handleClick">
    <a href="/page">رابط</a>
    <!-- التنقل يعمل بشكل طبيعي -->
  </div>
</template>
```

<PlaygroundLink code="<template>
&#10;  <div @click.prevent.self=&quot;handleClick&quot;>
    <a href=&quot;/page&quot;>Link</a>
&#10;  </div>
&#10;  <div @click.self.prevent=&quot;handleClick&quot;>
    <a href=&quot;/page&quot;>Link</a>
&#10;  </div>
</template>" />

## جميع معدّلات الأحداث

| المعدّل   | ما يفعله                                                             |
| --------- | -------------------------------------------------------------------- |
| `.prevent`| يستدعي `event.preventDefault()`                                      |
| `.stop`   | يستدعي `event.stopPropagation()`                                     |
| `.self`   | يُشغّل فقط إذا `event.target === event.currentTarget`                |
| `.once`   | يزيل المستمع بعد أول تشغيل                                           |
| `.capture`| يستخدم مرحلة الالتقاط بدلاً من الفقاعات                              |
| `.passive`| يضبط `{ passive: true }` على المستمع (يحسّن أداء التمرير)           |

## التركيبات الشائعة

```vue
<template>
  <!-- إيقاف الانتشار ومنع الافتراضي (الترتيب لا يهم هنا) -->
  <a @click.stop.prevent="handleClick">رابط</a>

  <!-- يُشغّل مرة واحدة فقط، في مرحلة الالتقاط -->
  <div @click.capture.once="handleOnce">...</div>

  <!-- يُشغّل فقط إذا كان Ctrl مضغوطًا بالضبط (بدون Shift، بدون Alt) -->
  <button @click.ctrl.exact="onCtrlClick">Ctrl+Click</button>

  <!-- منع إرسال النموذج، معالجته في JavaScript -->
  <form @submit.prevent="onSubmit">...</form>
</template>
```

<PlaygroundLink code="<template>
&#10;  <a @click.stop.prevent=&quot;handleClick&quot;>Link</a>
&#10;  <div @click.capture.once=&quot;handleOnce&quot;>...</div>
&#10;  <button @click.ctrl.exact=&quot;onCtrlClick&quot;>Ctrl+Click</button>
&#10;  <form @submit.prevent=&quot;onSubmit&quot;>...</form>
</template>" />

## عندما لا يهم الترتيب

معظم التركيبات، الترتيب غير مهم. `.stop.prevent` و `.prevent.stop` كلاهما يستدعيان `stopPropagation()` و `preventDefault()` بدون شرط.

الترتيب مهم فقط عندما يكون أحد المعدّلين شرطيًا (`.self`) والآخر له آثار جانبية (`.prevent`، `.stop`). في هذه الحالات، فكر فيما إذا كان يجب أن يحدث التأثير الجانبي قبل أو بعد التحقق من الشرط.

## متى تستخدم معالجات منفصلة بدلاً من ذلك

إذا أصبحت سلسلة المعدّلات مربكة، قسم المنطق إلى معالجات صريحة:

```vue
<template>
  <div @click.self="handleSelfClick">
    <button @click.prevent="handleChildClick">طفل</button>
  </div>
</template>
```

<PlaygroundLink code="<template>
  <div @click.self=&quot;handleSelfClick&quot;>
    <button @click.prevent=&quot;handleChildClick&quot;>Child</button>
  </div>
</template>" />

الوضوح أفضل من الذكاء.

انظر أيضًا: [كيف تحقن HTML خام في Vue؟](/ar/q/v-html-xss) · [لماذا لا يمكنك استخدام v-if و v-for على نفس العنصر؟](/ar/q/v-if-with-v-for) · [لماذا لا يعمل v-show على عناصر القالب؟](/ar/q/v-show-template-limitation)

## المراجع

- [معدّلات الأحداث](https://vuejs.org/guide/essentials/event-handling.html#event-modifiers) - وثائق Vue.js
- [معدّلات المفاتيح](https://vuejs.org/guide/essentials/event-handling.html#key-modifiers) - وثائق Vue.js
- [معالجة الأحداث](https://vuejs.org/guide/essentials/event-handling.html) - وثائق Vue.js
