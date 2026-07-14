---
order: 109
title: 'كيف تكتب معالجات الأحداث في قوالب Vue؟'
difficulty: 'intermediate'
tags: ['typescript', 'components']
summary: 'اكتب معامل الحدث بشكل صريح (e: Event) وحوّل event.target إلى نوع العنصر الصحيح (e.target as HTMLInputElement) للوصول إلى .value أو .checked.'
---

معالجات أحداث DOM في قوالب Vue تستقبل كائن `Event`، لكن TypeScript لا يعرف أي عنصر محدد أثار الحدث. تحتاج إلى كتابة معامل الحدث بشكل صريح وتحويل `event.target` إلى نوع العنصر الصحيح للوصول إلى خصائص مثل `.value` أو `.checked`.

## المشكلة

```ts
// error in strict mode: implicit 'any'
function handleInput(event) {
  console.log(event.target.value)
}

// error: 'value' does not exist on EventTarget
function handleInput(event: Event) {
  console.log(event.target.value)
}
```

`event.target` مكتوب كـ `EventTarget | null`، وليس له خاصية `.value`. تحتاج إلى تأكيد النوع.

## الحل

```vue
<script setup lang="ts">
function handleInput(event: Event) {
  const target = event.target as HTMLInputElement
  console.log(target.value)
}

function handleClick(event: MouseEvent) {
  console.log(event.clientX, event.clientY)
}

function handleKeydown(event: KeyboardEvent) {
  if (event.key === 'Enter') {
    submit()
  }
}

function handleSubmit(event: SubmitEvent) {
  event.preventDefault()
  const form = event.target as HTMLFormElement
  const data = new FormData(form)
}
</script>

<template>
  <input @input="handleInput" />
  <button @click="handleClick">Click</button>
  <input @keydown="handleKeydown" />
  <form @submit="handleSubmit">...</form>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
function handleInput(event: Event) {
  const target = event.target as HTMLInputElement
  console.log(target.value)
}
&#10;function handleClick(event: MouseEvent) {
  console.log(event.clientX, event.clientY)
}
&#10;function handleKeydown(event: KeyboardEvent) {
  if (event.key === 'Enter') {
    submit()
  }
}
&#10;function handleSubmit(event: SubmitEvent) {
  event.preventDefault()
  const form = event.target as HTMLFormElement
  const data = new FormData(form)
}
</script>
&#10;<template>
  <input @input=&quot;handleInput&quot; />
  <button @click=&quot;handleClick&quot;>Click</button>
  <input @keydown=&quot;handleKeydown&quot; />
  <form @submit=&quot;handleSubmit&quot;>...</form>
</template>" />

## مرجع أنواع الأحداث

| حدث القالب | نوع TypeScript | الخصائص الرئيسية |
| -------------------------- | --------------- | --------------------------------- |
| `@click`، `@dblclick` | `MouseEvent` | clientX, clientY, button, ctrlKey |
| `@keydown`، `@keyup` | `KeyboardEvent` | key, code, ctrlKey, shiftKey |
| `@input`، `@change` | `Event` | target (يحتاج تحويل) |
| `@focus`، `@blur` | `FocusEvent` | relatedTarget |
| `@submit` | `SubmitEvent` | submitter |
| `@drag`، `@drop` | `DragEvent` | dataTransfer |
| `@wheel` | `WheelEvent` | deltaX, deltaY |
| `@touchstart`، `@touchend` | `TouchEvent` | touches, changedTouches |

## تأكيدات نوع العنصر

عناصر النموذج المختلفة تحتاج تحويلات مختلفة:

```ts
function handleTextInput(event: Event) {
  const input = event.target as HTMLInputElement
  console.log(input.value)
}

function handleCheckbox(event: Event) {
  const checkbox = event.target as HTMLInputElement
  console.log(checkbox.checked)
}

function handleSelect(event: Event) {
  const select = event.target as HTMLSelectElement
  console.log(select.value, select.selectedIndex)
}

function handleTextarea(event: Event) {
  const textarea = event.target as HTMLTextAreaElement
  console.log(textarea.value)
}
```

## المعالجات المضمنة

للحالات البسيطة، حوّل مباشرة في القالب:

```vue
<template>
  <input @input="name = ($event.target as HTMLInputElement).value" />
</template>
```

<PlaygroundLink code="<template>
  <input @input=&quot;name = ($event.target as HTMLInputElement).value&quot; />
</template>" />

أو استخدم دالة سهم مضمنة:

```vue
<template>
  <input @input="(e: Event) => name = (e.target as HTMLInputElement).value" />
</template>
```

<PlaygroundLink code="<template>
  <input @input=&quot;(e: Event) => name = (e.target as HTMLInputElement).value&quot; />
</template>" />

## أحداث المكونات المخصصة

أحداث مكونات Vue (وليس أحداث DOM) تُكتب من خلال `defineEmits`. لا حاجة للتحويل لأن نوع الحمولة يُعرّف بواسطة المكون الفرعي:

```vue
<!-- ChildComponent.vue -->
<script setup lang="ts">
const emit = defineEmits<{
  select: [item: { id: number; name: string }]
}>()
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const emit = defineEmits<{
  select: [item: { id: number; name: string }]
}>()
</script>" />

```vue
<!-- Parent.vue -->
<script setup lang="ts">
function handleSelect(item: { id: number; name: string }) {
  console.log(item.id) // fully typed
}
</script>

<template>
  <ChildComponent @select="handleSelect" />
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
function handleSelect(item: { id: number; name: string }) {
  console.log(item.id) // fully typed
}
</script>
&#10;<template>
  <ChildComponent @select=&quot;handleSelect&quot; />
</template>" />

## target مقابل currentTarget

```ts
function handleClick(event: MouseEvent) {
  // target: the actual element clicked (could be a child)
  const target = event.target as HTMLElement

  // currentTarget: the element the listener is on
  const button = event.currentTarget as HTMLButtonElement
}
```

إذا كان لديك زر يحتوي على span بداخله، النقر على span يجعل `target` هو span و `currentTarget` هو الزر. استخدم `currentTarget` عندما تريد العنصر الذي المستمع مربوط به.

انظر أيضاً: [كيف تُرسل الأحداث مع TypeScript؟](/ar/q/emit-events-typescript) · [كيف يعمل معالجة الأحداث؟](/ar/q/event-handling)

## المراجع

- [Typing Component Emits](https://vuejs.org/guide/typescript/composition-api.html#typing-component-emits) - توثيق Vue.js
- [Event Handling](https://vuejs.org/guide/essentials/event-handling.html) - توثيق Vue.js
