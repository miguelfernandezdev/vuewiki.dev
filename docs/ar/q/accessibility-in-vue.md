---
order: 169
title: 'كيف تتعامل مع إمكانية الوصول في Vue؟'
difficulty: 'intermediate'
tags: ['accessibility', 'components', 'teleport']
summary: 'استخدم HTML الدلالي، أضف ARIA فقط عندما لا تكون الدلالات الأصلية كافية، أدر التركيز عند تغيير المسارات، واختبر باستخدام قارئات الشاشة.'
---

ابدأ بعناصر HTML الدلالية بدلاً من divs. أضف سمات ARIA فقط عندما لا تكون الدلالات الأصلية كافية. أدر التركيز بشكل صريح عند تغيير المسارات والمحتوى الديناميكي. Vue لا يضيف أي عوائق لإمكانية الوصول، لكنه لا يضيف أي حواجز حماية أيضًا. الأمر متروك لك.

## HTML الدلالي أولاً

أهم قرار يؤثر على إمكانية الوصول لا علاقة له بـ Vue:

```vue
<!-- BAD: div soup with ARIA band-aids -->
<template>
  <div role="navigation">
    <div role="list">
      <div role="listitem" @click="navigate">Home</div>
    </div>
  </div>
</template>

<!-- GOOD: native elements that work out of the box -->
<template>
  <nav aria-label="Main navigation">
    <ul>
      <li><RouterLink to="/">Home</RouterLink></li>
    </ul>
  </nav>
</template>
```

<PlaygroundLink code="<template>
  <div role=&quot;navigation&quot;>
    <div role=&quot;list&quot;>
      <div role=&quot;listitem&quot; @click=&quot;navigate&quot;>Home</div>
    </div>
  </div>
</template>
&#10;<template>
  <nav aria-label=&quot;Main navigation&quot;>
    <ul>
      <li><RouterLink to=&quot;/&quot;>Home</RouterLink></li>
    </ul>
  </nav>
</template>" />

العناصر الأصلية تمنحك دعم لوحة المفاتيح وإعلانات قارئ الشاشة وسلوك التركيز مجانًا. ARIA لا يمكنها إضافة وظائف، يمكنها فقط وصف ما هو موجود بالفعل.

## سمات ARIA في قوالب Vue

اربط سمات ARIA بشكل ديناميكي عندما تتحكم الحالة في واجهة المستخدم:

```vue
<script setup>
const isExpanded = ref(false)
const panelId = useId()
</script>

<template>
  <button
    :aria-expanded="isExpanded"
    :aria-controls="panelId"
    @click="isExpanded = !isExpanded"
  >
    Details
  </button>
  <div v-show="isExpanded" :id="panelId" role="region">Panel content</div>
</template>
```

<PlaygroundLink code="<script setup>
const isExpanded = ref(false)
const panelId = useId()
</script>
&#10;<template>
  <button
    :aria-expanded=&quot;isExpanded&quot;
    :aria-controls=&quot;panelId&quot;
    @click=&quot;isExpanded = !isExpanded&quot;
  >
    Details
  </button>
  <div v-show=&quot;isExpanded&quot; :id=&quot;panelId&quot; role=&quot;region&quot;>Panel content</div>
</template>" />

`useId()` (Vue 3.5+) يُنشئ معرفًا فريدًا لكل نسخة من المكون، متجنبًا المعرفات المكررة عند إعادة استخدام المكون.

## إدارة التركيز

تطبيقات الصفحة الواحدة تكسر سلوك المتصفح الافتراضي حيث ينقل التنقل بين الصفحات التركيز إلى أعلى الصفحة الجديدة. تحتاج إلى معالجة هذا يدويًا:

```ts
// router/index.ts
router.afterEach((to, from) => {
  if (to.path !== from.path) {
    nextTick(() => {
      const heading = document.querySelector('h1')
      if (heading instanceof HTMLElement) {
        heading.setAttribute('tabindex', '-1')
        heading.focus()
      }
    })
  }
})
```

للنوافذ المنبثقة ومربعات الحوار، احصر التركيز داخل العنصر وأعده عند إغلاق النافذة المنبثقة:

```vue
<script setup>
const triggerRef = ref<HTMLElement>()
const dialogRef = ref<HTMLElement>()

function openModal() {
  isOpen.value = true
  nextTick(() => dialogRef.value?.focus())
}

function closeModal() {
  isOpen.value = false
  triggerRef.value?.focus()
}
</script>

<template>
  <button ref="triggerRef" @click="openModal">Open</button>

  <dialog
    v-if="isOpen"
    ref="dialogRef"
    tabindex="-1"
    @keydown.escape="closeModal"
  >
    <h2>Dialog title</h2>
    <p>Content here</p>
    <button @click="closeModal">Close</button>
  </dialog>
</template>
```

<PlaygroundLink code="<script setup>
const triggerRef = ref<HTMLElement>()
const dialogRef = ref<HTMLElement>()
&#10;function openModal() {
  isOpen.value = true
  nextTick(() => dialogRef.value?.focus())
}
&#10;function closeModal() {
  isOpen.value = false
  triggerRef.value?.focus()
}
</script>
&#10;<template>
  <button ref=&quot;triggerRef&quot; @click=&quot;openModal&quot;>Open</button>
&#10;  <dialog
    v-if=&quot;isOpen&quot;
    ref=&quot;dialogRef&quot;
    tabindex=&quot;-1&quot;
    @keydown.escape=&quot;closeModal&quot;
  >
    <h2>Dialog title</h2>
    <p>Content here</p>
    <button @click=&quot;closeModal&quot;>Close</button>
  </dialog>
</template>" />

استخدام عنصر `<dialog>` الأصلي يتعامل مع حصر التركيز تلقائيًا عند فتحه بـ `showModal()`.

## المناطق الحية للمحتوى الديناميكي

عندما يتم تحديث المحتوى دون إعادة تحميل الصفحة، لن تعلن قارئات الشاشة عنه ما لم تستخدم منطقة حية:

```vue
<script setup>
const notification = ref('')

async function save() {
  await submitForm()
  notification.value = 'Changes saved successfully'
}
</script>

<template>
  <form @submit.prevent="save">
    <!-- form fields -->
    <button type="submit">Save</button>
  </form>

  <div aria-live="polite" role="status" class="sr-only">
    {{ notification }}
  </div>
</template>
```

<PlaygroundLink code="<script setup>
const notification = ref('')
&#10;async function save() {
  await submitForm()
  notification.value = 'Changes saved successfully'
}
</script>
&#10;<template>
  <form @submit.prevent=&quot;save&quot;>
&#10;    <button type=&quot;submit&quot;>Save</button>
  </form>
&#10;  <div aria-live=&quot;polite&quot; role=&quot;status&quot; class=&quot;sr-only&quot;>
    {{ notification }}
  </div>
</template>" />

`aria-live="polite"` تنتظر حتى ينهي قارئ الشاشة إعلانه الحالي. استخدم `aria-live="assertive"` فقط للرسائل العاجلة مثل الأخطاء.

## مخفي بصريًا ولكن متاح

محتوى يجب أن يكون متاحًا لقارئات الشاشة ولكن غير مرئي على الشاشة:

```css
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border-width: 0;
}
```

```vue
<template>
  <button @click="removeItem(item)">
    <TrashIcon />
    <span class="sr-only">Remove {{ item.name }}</span>
  </button>
</template>
```

<PlaygroundLink code="<template>
  <button @click=&quot;removeItem(item)&quot;>
    <TrashIcon />
    <span class=&quot;sr-only&quot;>Remove {{ item.name }}</span>
  </button>
</template>" />

بدون النص المخفي بصريًا، سيعلن قارئ الشاشة فقط "زر" دون أي إشارة إلى وظيفته.

## قائمة التحقق

| المجال           | ما يجب فعله                                                                    |
| -------------- | ----------------------------------------------------------------------------- |
| HTML الدلالي  | استخدم `nav`، `main`، `button`، `ul`، `dialog` بدلاً من divs                   |
| ARIA           | أضف فقط عندما لا تكون الدلالات الأصلية كافية. اربط ديناميكيًا بـ `:aria-*` |
| التركيز          | أدر عند تغيير المسارات والنوافذ المنبثقة والمحتوى الديناميكي                          |
| المناطق الحية   | أعلن تغييرات المحتوى الديناميكي باستخدام `aria-live`                             |
| لوحة المفاتيح       | تأكد من أن جميع العناصر التفاعلية قابلة للوصول والتشغيل بلوحة المفاتيح      |
| تباين الألوان | الحد الأدنى 4.5:1 للنص، 3:1 للنص الكبير (WCAG AA)                          |
| التسميات         | كل إدخال نموذج يحتاج إلى `<label>` مرئي أو `aria-label`                    |

انظر أيضًا: [كيف تتعامل مع النماذج المعقدة؟](/ar/q/complex-forms) · [كيف يعمل Teleport؟](/ar/q/teleport-fragments-suspense) · [كيف تعمل مراجع القالب؟](/ar/q/template-refs)

## المراجع

- [Accessibility](https://vuejs.org/guide/best-practices/accessibility.html) - Vue.js docs
- [WAI-ARIA Practices](https://www.w3.org/WAI/ARIA/apg/) - W3C
- [Vue A11y](https://vue-a11y.com/) - Vue accessibility community resources
