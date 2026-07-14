---
order: 36
title: 'كيف يعمل Transition و TransitionGroup؟'
difficulty: 'intermediate'
tags: ['components', 'animation']
summary: '<Transition> يُحرّك عنصراً واحداً يدخل/يغادر. <TransitionGroup> يُحرّك عناصر القائمة. كليهما يستخدم كلاسات CSS لمراحل الدخول/الخروج.'
---

يوفر Vue مكونين مدمجين للرسوم المتحركة. `<Transition>` يُحرّك عنصراً واحداً يدخل أو يغادر. `<TransitionGroup>` يُحرّك عناصر في قائمة.

<img src="/diagrams/en/transition-and-transition-group.svg" alt="خط زمني يظهر مراحل كلاسات CSS للانتقال في Vue: v-enter-from إلى v-enter-to للدخول، v-leave-from إلى v-leave-to للخروج" style="max-width: 100%;" />

## Transition

لف عنصراً واحداً (أو مكوناً) يتم تبديله باستخدام `v-if` أو `v-show`. يضيف Vue كلاسات CSS في كل مرحلة من دورة الدخول/الخروج.

```vue
<template>
  <button @click="show = !show">Toggle</button>

  <Transition name="fade">
    <p v-if="show">Hello</p>
  </Transition>
</template>

<style>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
```

<PlaygroundLink code="<template>
  <button @click=&quot;show = !show&quot;>Toggle</button>
&#10;  <Transition name=&quot;fade&quot;>
    <p v-if=&quot;show&quot;>Hello</p>
  </Transition>
</template>
&#10;<style>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}
&#10;.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>" />

نمط تسمية الكلاس مع `name` بقيمة `"fade"`:

```
.fade-enter-from   → .fade-enter-active → .fade-enter-to
.fade-leave-from   → .fade-leave-active → .fade-leave-to
```

## أنماط Transition

عند التبديل بين عنصرين، كلاهما مرئي في نفس الوقت افتراضياً. استخدم `mode="out-in"` لتحريك العنصر القديم للخارج أولاً، ثم الجديد للداخل.

```vue
<template>
  <Transition name="fade" mode="out-in">
    <p v-if="isActive" key="active">Active</p>
    <p v-else key="inactive">Inactive</p>
  </Transition>
</template>
```

<PlaygroundLink code="<template>
  <Transition name=&quot;fade&quot; mode=&quot;out-in&quot;>
    <p v-if=&quot;isActive&quot; key=&quot;active&quot;>Active</p>
    <p v-else key=&quot;inactive&quot;>Inactive</p>
  </Transition>
</template>" />

أضف `key` عند تبديل عناصر من نفس النوع (`<p>` إلى `<p>`)، وإلا سيعيد Vue استخدام عقدة DOM ولن يُشتعل الانتقال.

## نصيحة أداء

التزم بـ `transform` و `opacity`. هذه الخصائص مُسرّعة بواسطة GPU ولا تسبب إعادة حساب التخطيط.

```css
.slide-enter-active,
.slide-leave-active {
  transition:
    transform 0.3s ease,
    opacity 0.3s ease;
}

.slide-enter-from {
  transform: translateX(-12px);
  opacity: 0;
}

.slide-leave-to {
  transform: translateX(12px);
  opacity: 0;
}
```

تجنب تحريك `height` و `width` و `margin` و `top` لأنها تسبب تغييرات تخطيط مكلفة.

## TransitionGroup

للقوائم المُعرّضة باستخدام `v-for`. كل طفل يجب أن يكون له `:key` فريد.

```vue
<template>
  <TransitionGroup name="list" tag="ul">
    <li v-for="item in items" :key="item.id">
      {{ item.name }}
    </li>
  </TransitionGroup>
</template>

<style>
.list-enter-active,
.list-leave-active {
  transition: all 0.3s ease;
}

.list-enter-from,
.list-leave-to {
  opacity: 0;
  transform: translateX(-20px);
}

/* Animate remaining items when one is removed */
.list-move {
  transition: transform 0.3s ease;
}

.list-leave-active {
  position: absolute;
}
</style>
```

<PlaygroundLink code="<template>
  <TransitionGroup name=&quot;list&quot; tag=&quot;ul&quot;>
    <li v-for=&quot;item in items&quot; :key=&quot;item.id&quot;>
      {{ item.name }}
    </li>
  </TransitionGroup>
</template>
&#10;<style>
.list-enter-active,
.list-leave-active {
  transition: all 0.3s ease;
}
&#10;.list-enter-from,
.list-leave-to {
  opacity: 0;
  transform: translateX(-20px);
}
&#10;/* Animate remaining items when one is removed */
.list-move {
  transition: transform 0.3s ease;
}
&#10;.list-leave-active {
  position: absolute;
}
</style>" />

كلاس `.list-move` يُحرّك العناصر التي تغير موضعها عند دخول أو مغادرة عنصر مجاور. وضع `position: absolute` على العنصر المغادر يسمح للعناصر المتبقية بالتدفق إلى مكانها بسلاسة.

## تحريك قائمة متدرج

استخدم خطافات JavaScript مع `data-index` لتأثيرات متتالية:

```vue
<template>
  <TransitionGroup
    tag="ul"
    :css="false"
    @before-enter="onBeforeEnter"
    @enter="onEnter"
  >
    <li v-for="(item, index) in items" :key="item.id" :data-index="index">
      {{ item.name }}
    </li>
  </TransitionGroup>
</template>

<script setup>
function onBeforeEnter(el: HTMLElement) {
  el.style.opacity = '0'
  el.style.transform = 'translateY(12px)'
}

function onEnter(el: HTMLElement, done: () => void) {
  const delay = Number(el.dataset.index) * 80
  setTimeout(() => {
    el.style.transition = 'all 0.25s ease'
    el.style.opacity = '1'
    el.style.transform = 'translateY(0)'
    setTimeout(done, 250)
  }, delay)
}
</script>
```

<PlaygroundLink code="<template>
  <TransitionGroup
    tag=&quot;ul&quot;
    :css=&quot;false&quot;
    @before-enter=&quot;onBeforeEnter&quot;
    @enter=&quot;onEnter&quot;
  >
    <li v-for=&quot;(item, index) in items&quot; :key=&quot;item.id&quot; :data-index=&quot;index&quot;>
      {{ item.name }}
    </li>
  </TransitionGroup>
</template>
&#10;<script setup>
function onBeforeEnter(el: HTMLElement) {
  el.style.opacity = '0'
  el.style.transform = 'translateY(12px)'
}
&#10;function onEnter(el: HTMLElement, done: () => void) {
  const delay = Number(el.dataset.index) * 80
  setTimeout(() => {
    el.style.transition = 'all 0.25s ease'
    el.style.opacity = '1'
    el.style.transform = 'translateY(0)'
    setTimeout(done, 250)
  }, delay)
}
</script>" />

## Transition مقابل TransitionGroup

| | `<Transition>` | `<TransitionGroup>` |
| ------------- | ------------------------------ | ----------------------------------- |
| الأطفال | عنصر أو مكون واحد | متعدد (قائمة v-for) |
| خاصية `mode` | مدعومة (`out-in`، `in-out`) | غير مدعومة |
| كلاس `.move` | لا | نعم (يُحرّك إعادة الترتيب) |
| خاصية `tag` | لا (لا يُنتج غلافاً) | نعم (اختياري، لا غلاف افتراضياً) |

انظر أيضاً: [ما هي المكونات الديناميكية و KeepAlive؟](/ar/q/dynamic-components-keepalive) · [كيف تعمل الأنماط النطاقية؟](/ar/q/css-scoped-modules-dynamic)

## المراجع

- [Transition](https://vuejs.org/guide/built-ins/transition.html) - توثيق Vue.js
- [TransitionGroup](https://vuejs.org/guide/built-ins/transition-group.html) - توثيق Vue.js
