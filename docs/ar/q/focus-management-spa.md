---
order: 170
title: 'كيف تدير التركيز (focus) في تطبيقات Vue ذات الصفحة الواحدة؟'
difficulty: 'advanced'
tags: ['accessibility', 'vue-router', 'watchers', 'suspense']
summary: 'انقل التركيز إلى العنوان الرئيسي بعد تغيير المسار، احتجز التركيز داخل النوافذ المنبثقة، وأعد التركيز عند إغلاق المحتوى الديناميكي.'
---

في موقع ويب تقليدي، ينقل المتصفح التركيز إلى أعلى الصفحة مع كل تنقل. تطبيقات SPA تكسر هذا لأن الصفحة لا تُحمّل أبدًا. بعد تغيير مسار من جانب العميل، يبقى التركيز حيث كان، مما يعني أن مستخدم قارئ الشاشة لا يعلم أن الصفحة تغيرت. تحتاج نقل التركيز يدويًا عند تغييرات المسار، احتجازه داخل النوافذ المنبثقة، وإعادته عند إغلاق المحتوى الديناميكي.

## التركيز عند تغييرات المسار

انقل التركيز إلى العنوان الرئيسي بعد كل تنقل:

```ts
// router/index.ts
router.afterEach((to, from) => {
  if (to.path === from.path) return

  nextTick(() => {
    const heading = document.querySelector('h1')
    if (heading instanceof HTMLElement) {
      heading.setAttribute('tabindex', '-1')
      heading.focus({ preventScroll: false })
    }
  })
})
```

`tabindex="-1"` يجعل العنوان قابلاً للتركيز برمجيًا دون إضافته إلى ترتيب التبويب. `nextTick` يضمن أن الصفحة الجديدة قد تم تقديمها قبل محاولة التركيز.

بديل هو معلن المسار الذي يقرأ عنوان الصفحة دون تحريك التركيز المرئي:

```vue
<!-- App.vue -->
<script setup>
const route = useRoute()
const announcement = ref('')

watch(
  () => route.path,
  () => {
    nextTick(() => {
      announcement.value = document.title
    })
  }
)
</script>

<template>
  <div aria-live="assertive" aria-atomic="true" class="sr-only">
    {{ announcement }}
  </div>
  <RouterView />
</template>
```

<PlaygroundLink code="<script setup>
const route = useRoute()
const announcement = ref('')
&#10;watch(
  () => route.path,
  () => {
    nextTick(() => {
      announcement.value = document.title
    })
  }
)
</script>
&#10;<template>
  <div aria-live=&quot;assertive&quot; aria-atomic=&quot;true&quot; class=&quot;sr-only&quot;>
    {{ announcement }}
  </div>
  <RouterView />
</template>" />

هذا يعلن عنوان الصفحة الجديد لقارئات الشاشة دون إزعاج التركيز البصري، والذي يمكن أن يكون أفضل لمستخدمي لوحة المفاتيح المبصرين الذين لا يريدون أن تقفز صفحتهم.

## احتجاز التركيز في النوافذ المنبثقة

عند فتح نافذة منبثقة، يجب أن يبقى التركيز داخلها حتى تُغلق. العنصر الأصلي `<dialog>` مع `showModal()` يتعامل مع هذا تلقائيًا:

```vue
<script setup>
const dialogRef = ref<HTMLDialogElement>()
const triggerRef = ref<HTMLElement>()

function open() {
  dialogRef.value?.showModal()
}

function close() {
  dialogRef.value?.close()
  triggerRef.value?.focus()
}
</script>

<template>
  <button ref="triggerRef" @click="open">إعدادات</button>

  <dialog ref="dialogRef" @close="triggerRef?.focus()">
    <h2>إعدادات</h2>
    <label>
      الاسم
      <input type="text" />
    </label>
    <button @click="close">تم</button>
  </dialog>
</template>
```

<PlaygroundLink code="<script setup>
const dialogRef = ref<HTMLDialogElement>()
const triggerRef = ref<HTMLElement>()
&#10;function open() {
  dialogRef.value?.showModal()
}
&#10;function close() {
  dialogRef.value?.close()
  triggerRef.value?.focus()
}
</script>
&#10;<template>
  <button ref=&quot;triggerRef&quot; @click=&quot;open&quot;>Settings</button>
&#10;  <dialog ref=&quot;dialogRef&quot; @close=&quot;triggerRef?.focus()&quot;>
    <h2>Settings</h2>
    <label>
      Name
      <input type=&quot;text&quot; />
    </label>
    <button @click=&quot;close&quot;>Done</button>
  </dialog>
</template>" />

`showModal()` تفعل ثلاثة أشياء يتعامل معها المتصفح نيابة عنك: تنقل التركيز إلى أول عنصر قابل للتركيز داخله، تحتجز دورة التبويب داخل الحوار، وتستعيد التركيز عند إغلاق الحوار عبر مفتاح Escape.

إذا كنت تحتاج نافذة منبثقة مخصصة بدون `<dialog>`، عليك تنفيذ الاحتجاز بنفسك:

```ts
// composables/useFocusTrap.ts
export function useFocusTrap(containerRef: Ref<HTMLElement | undefined>) {
  function handleKeydown(e: KeyboardEvent) {
    if (e.key !== 'Tab') return
    const container = containerRef.value
    if (!container) return

    const focusable = container.querySelectorAll<HTMLElement>(
      'a[href], button:not([disabled]), input:not([disabled]), textarea:not([disabled]), select:not([disabled]), [tabindex]:not([tabindex="-1"])'
    )
    const first = focusable[0]
    const last = focusable[focusable.length - 1]

    if (e.shiftKey && document.activeElement === first) {
      e.preventDefault()
      last.focus()
    } else if (!e.shiftKey && document.activeElement === last) {
      e.preventDefault()
      first.focus()
    }
  }

  onMounted(() => document.addEventListener('keydown', handleKeydown))
  onUnmounted(() => document.removeEventListener('keydown', handleKeydown))
}
```

## التركيز بعد المحتوى الديناميكي

عندما يظهر المحتوى أو يختفي ديناميكيًا، انقل التركيز إلى حيث يحتاج المستخدم أن يكون:

```vue
<script setup>
const items = ref([...])
const listRef = ref<HTMLElement>()

async function deleteItem(id: number) {
  const index = items.value.findIndex(i => i.id === id)
  items.value = items.value.filter(i => i.id !== id)

  await nextTick()

  if (items.value.length === 0) {
    listRef.value?.focus()
  }
}
</script>

<template>
  <ul ref="listRef" tabindex="-1" aria-label="العناصر">
    <li v-for="item in items" :key="item.id">
      {{ item.name }}
      <button @click="deleteItem(item.id)">حذف</button>
    </li>
  </ul>
  <p v-if="items.length === 0">لا توجد عناصر متبقية.</p>
</template>
```

<PlaygroundLink code="<script setup>
const items = ref([...])
const listRef = ref<HTMLElement>()
&#10;async function deleteItem(id: number) {
  const index = items.value.findIndex(i => i.id === id)
  items.value = items.value.filter(i => i.id !== id)
&#10;  await nextTick()
&#10;  if (items.value.length === 0) {
    listRef.value?.focus()
  }
}
</script>
&#10;<template>
  <ul ref=&quot;listRef&quot; tabindex=&quot;-1&quot; aria-label=&quot;Items&quot;>
    <li v-for=&quot;item in items&quot; :key=&quot;item.id&quot;>
      {{ item.name }}
      <button @click=&quot;deleteItem(item.id)&quot;>Delete</button>
    </li>
  </ul>
  <p v-if=&quot;items.length === 0&quot;>No items remaining.</p>
</template>" />

بدون هذا، حذف العنصر المركز يترك تركيز المستخدم في طي النسيان، وهو أمر مربك.

## روابط التخطي

دع مستخدمي لوحة المفاتيح يتجاوزون التنقل المتكرر:

```vue
<!-- App.vue -->
<template>
  <a href="#main-content" class="skip-link">تخطي إلى المحتوى</a>
  <TheNavbar />
  <main id="main-content" tabindex="-1">
    <RouterView />
  </main>
</template>

<style>
.skip-link {
  position: absolute;
  top: -100%;
  left: 0;
  z-index: 100;
  padding: 0.5rem 1rem;
  background: white;
}
.skip-link:focus {
  top: 0;
}
</style>
```

<PlaygroundLink code="<template>
  <a href=&quot;#main-content&quot; class=&quot;skip-link&quot;>Skip to content</a>
  <TheNavbar />
  <main id=&quot;main-content&quot; tabindex=&quot;-1&quot;>
    <RouterView />
  </main>
</template>
&#10;<style>
.skip-link {
  position: absolute;
  top: -100%;
  left: 0;
  z-index: 100;
  padding: 0.5rem 1rem;
  background: white;
}
.skip-link:focus {
  top: 0;
}
</style>" />

الرابط مخفي حتى يتلقى التركيز، ثم يقفز إلى أعلى الشاشة.

## ملخص

| السيناريو        | الإجراء                                                    |
| --------------- | --------------------------------------------------------- |
| تغيير المسار    | انقل التركيز إلى `h1` أو أعلن عنوان الصفحة عبر live region |
| فتح نافذة منبثقة | استخدم `<dialog>` مع `showModal()`، أو احتجز التركيز يدويًا |
| إغلاق نافذة منبثقة | أعد التركيز إلى العنصر الذي شغلها                      |
| حذف عنصر        | انقل التركيز إلى العنصر التالي أو حاوية القائمة           |
| تحميل محتوى     | ركز على المحتوى الجديد أو أعلنه باستخدام `aria-live`      |
| تخطي التنقل      | وفر رابط تخطي كأول عنصر قابل للتركيز                      |

انظر أيضًا: [كيف تتعامل مع إمكانية الوصول في Vue؟](/ar/q/accessibility-in-vue) · [كيف يعمل Vue Router؟](/ar/q/vue-router-navigation-guards) · [ما هي Teleport و Fragments و Suspense؟](/ar/q/teleport-fragments-suspense)

## المراجع

- [ممارسات WAI-ARIA](https://www.w3.org/WAI/ARIA/apg/) - W3C
- [إدارة التركيز في تطبيقات الصفحة الواحدة](https://developer.mozilla.org/en-US/docs/Web/Accessibility/Guides/Focus_management) - MDN
- [عنصر dialog](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/dialog) - MDN
