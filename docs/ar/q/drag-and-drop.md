---
order: 42
title: 'كيف تنفذ السحب والإفلات (drag and drop) في Vue؟'
difficulty: 'intermediate'
tags: ['components', 'v-model']
summary: 'استخدم vue-draggable-plus للقوائم القابلة للترتيب، واجهة HTML Drag and Drop الأصلية للحالات البسيطة، أو أحداث المؤشر لسلوك سحب مخصص.'
---

هناك ثلاث طرق: واجهة HTML Drag and Drop الأصلية للحالات البسيطة، مكتبة `vue-draggable-plus` (أو `vuedraggable`) للقوائم القابلة للترتيب، وأحداث المؤشر لسلوك مخصص بالكامل. معظم الحالات الواقعية (القوائم القابلة لإعادة الترتيب، لوحات كانبان) تُخدم بشكل أفضل بواسطة مكتبة.

## واجهة HTML Drag and Drop الأصلية

لسيناريوهات السحب من A إلى B البسيطة:

```vue
<script setup lang="ts">
const items = ref(['العنصر 1', 'العنصر 2', 'العنصر 3'])
const dropped = ref<string[]>([])

function onDragStart(event: DragEvent, item: string) {
  event.dataTransfer!.setData('text/plain', item)
  event.dataTransfer!.effectAllowed = 'move'
}

function onDrop(event: DragEvent) {
  const item = event.dataTransfer!.getData('text/plain')
  if (!dropped.value.includes(item)) {
    dropped.value.push(item)
    items.value = items.value.filter((i) => i !== item)
  }
}

function onDragOver(event: DragEvent) {
  event.preventDefault()
  event.dataTransfer!.dropEffect = 'move'
}
</script>

<template>
  <div class="columns">
    <div class="column">
      <h3>متاح</h3>
      <div
        v-for="item in items"
        :key="item"
        draggable="true"
        @dragstart="onDragStart($event, item)"
        class="drag-item"
      >
        {{ item }}
      </div>
    </div>

    <div class="column drop-zone" @drop="onDrop" @dragover="onDragOver">
      <h3>تم الإفلات</h3>
      <div v-for="item in dropped" :key="item" class="drag-item">
        {{ item }}
      </div>
    </div>
  </div>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const items = ref(['Item 1', 'Item 2', 'Item 3'])
const dropped = ref<string[]>([])
&#10;function onDragStart(event: DragEvent, item: string) {
  event.dataTransfer!.setData('text/plain', item)
  event.dataTransfer!.effectAllowed = 'move'
}
&#10;function onDrop(event: DragEvent) {
  const item = event.dataTransfer!.getData('text/plain')
  if (!dropped.value.includes(item)) {
    dropped.value.push(item)
    items.value = items.value.filter((i) => i !== item)
  }
}
&#10;function onDragOver(event: DragEvent) {
  event.preventDefault()
  event.dataTransfer!.dropEffect = 'move'
}
</script>
&#10;<template>
  <div class=&quot;columns&quot;>
    <div class=&quot;column&quot;>
      <h3>Available</h3>
      <div
        v-for=&quot;item in items&quot;
        :key=&quot;item&quot;
        draggable=&quot;true&quot;
        @dragstart=&quot;onDragStart($event, item)&quot;
        class=&quot;drag-item&quot;
      >
        {{ item }}
      </div>
    </div>
&#10;    <div class=&quot;column drop-zone&quot; @drop=&quot;onDrop&quot; @dragover=&quot;onDragOver&quot;>
      <h3>Dropped</h3>
      <div v-for=&quot;item in dropped&quot; :key=&quot;item&quot; class=&quot;drag-item&quot;>
        {{ item }}
      </div>
    </div>
  </div>
</template>" />

واجهة API الأصلية تعمل لكن بها شوائب: لا دعم للمس افتراضيًا، ردود فعل بصرية محدودة، وإدارة معقدة للفهرس للقوائم القابلة للترتيب.

## vue-draggable-plus (موصى به للقوائم القابلة للترتيب)

هذا غلاف Vue 3 حول SortableJS. يتعامل مع إعادة الترتيب، السحب عبر القوائم، الرسوم المتحركة، والأجهزة اللمسية:

```bash
npm install vue-draggable-plus
```

### قائمة قابلة للترتيب

```vue
<script setup lang="ts">
import { VueDraggable } from 'vue-draggable-plus'

const tasks = ref([
  { id: 1, name: 'تصميم النماذج' },
  { id: 2, name: 'كتابة الاختبارات' },
  { id: 3, name: 'النشر على staging' }
])
</script>

<template>
  <VueDraggable v-model="tasks" animation="150" ghostClass="ghost">
    <div v-for="task in tasks" :key="task.id" class="task-item">
      {{ task.name }}
    </div>
  </VueDraggable>
</template>

<style>
.ghost {
  opacity: 0.4;
}
</style>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
import { VueDraggable } from 'vue-draggable-plus'
&#10;const tasks = ref([
  { id: 1, name: 'Design mockups' },
  { id: 2, name: 'Write tests' },
  { id: 3, name: 'Deploy to staging' }
])
</script>
&#10;<template>
  <VueDraggable v-model=&quot;tasks&quot; animation=&quot;150&quot; ghostClass=&quot;ghost&quot;>
    <div v-for=&quot;task in tasks&quot; :key=&quot;task.id&quot; class=&quot;task-item&quot;>
      {{ task.name }}
    </div>
  </VueDraggable>
</template>
&#10;<style>
.ghost {
  opacity: 0.4;
}
</style>" />

ترتيب المصفوفة يتحدّث تلقائيًا عند سحب العناصر. لا حاجة لتبديل الفهرس يدويًا.

### لوحة كانبان (سحب عبر القوائم)

```vue
<script setup lang="ts">
import { VueDraggable } from 'vue-draggable-plus'

const columns = ref({
  todo: [
    { id: 1, title: 'بحث' },
    { id: 2, title: 'تصميم' }
  ],
  doing: [{ id: 3, title: 'تنفيذ API' }],
  done: [{ id: 4, title: 'كتابة الوثائق' }]
})
</script>

<template>
  <div class="kanban">
    <div v-for="(tasks, status) in columns" :key="status" class="kanban-column">
      <h3>{{ status }}</h3>
      <VueDraggable
        v-model="columns[status]"
        group="kanban"
        animation="150"
        ghostClass="ghost"
      >
        <div v-for="task in tasks" :key="task.id" class="kanban-card">
          {{ task.title }}
        </div>
      </VueDraggable>
    </div>
  </div>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
import { VueDraggable } from 'vue-draggable-plus'
&#10;const columns = ref({
  todo: [
    { id: 1, title: 'Research' },
    { id: 2, title: 'Design' }
  ],
  doing: [{ id: 3, title: 'Implement API' }],
  done: [{ id: 4, title: 'Write docs' }]
})
</script>
&#10;<template>
  <div class=&quot;kanban&quot;>
    <div v-for=&quot;(tasks, status) in columns&quot; :key=&quot;status&quot; class=&quot;kanban-column&quot;>
      <h3>{{ status }}</h3>
      <VueDraggable
        v-model=&quot;columns[status]&quot;
        group=&quot;kanban&quot;
        animation=&quot;150&quot;
        ghostClass=&quot;ghost&quot;
      >
        <div v-for=&quot;task in tasks&quot; :key=&quot;task.id&quot; class=&quot;kanban-card&quot;>
          {{ task.title }}
        </div>
      </VueDraggable>
    </div>
  </div>
</template>" />

الخاصية `group="kanban"` تسمح للعناصر بالتحرك بين القوائم. مصفوفة كل قائمة تتحدّث بشكل مستقل.

### معالجة حدث إعادة الترتيب

```vue
<VueDraggable v-model="tasks" @update="onReorder">
  ...
</VueDraggable>

<script setup>
function onReorder() {
  // مصفوفة tasks محدثة بالفعل بواسطة v-model
  // احفظ الترتيب الجديد على الخادم
  $fetch('/api/tasks/reorder', {
    method: 'POST',
    body: tasks.value.map((t, i) => ({ id: t.id, order: i }))
  })
}
</script>
```

<PlaygroundLink code="<VueDraggable v-model=&quot;tasks&quot; @update=&quot;onReorder&quot;>
  ...
</VueDraggable>
&#10;<script setup>
function onReorder() {
  // tasks array is already updated by v-model
  // persist the new order to the server
  $fetch('/api/tasks/reorder', {
    method: 'POST',
    body: tasks.value.map((t, i) => ({ id: t.id, order: i }))
  })
}
</script>" />

## سحب مخصص مع أحداث المؤشر

لسلوك مخصص بالكامل (مقابض تغيير الحجم، عناصر حرة التموضع، تفاعلات تشبه canvas):

```vue
<script setup lang="ts">
const position = ref({ x: 100, y: 100 })
const isDragging = ref(false)
const offset = ref({ x: 0, y: 0 })

function onPointerDown(event: PointerEvent) {
  isDragging.value = true
  offset.value = {
    x: event.clientX - position.value.x,
    y: event.clientY - position.value.y
  }
  ;(event.target as HTMLElement).setPointerCapture(event.pointerId)
}

function onPointerMove(event: PointerEvent) {
  if (!isDragging.value) return
  position.value = {
    x: event.clientX - offset.value.x,
    y: event.clientY - offset.value.y
  }
}

function onPointerUp() {
  isDragging.value = false
}
</script>

<template>
  <div
    class="draggable-box"
    :style="{ left: position.x + 'px', top: position.y + 'px' }"
    @pointerdown="onPointerDown"
    @pointermove="onPointerMove"
    @pointerup="onPointerUp"
  >
    اسحبني
  </div>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const position = ref({ x: 100, y: 100 })
const isDragging = ref(false)
const offset = ref({ x: 0, y: 0 })
&#10;function onPointerDown(event: PointerEvent) {
  isDragging.value = true
  offset.value = {
    x: event.clientX - position.value.x,
    y: event.clientY - position.value.y
  }
  ;(event.target as HTMLElement).setPointerCapture(event.pointerId)
}
&#10;function onPointerMove(event: PointerEvent) {
  if (!isDragging.value) return
  position.value = {
    x: event.clientX - offset.value.x,
    y: event.clientY - offset.value.y
  }
}
&#10;function onPointerUp() {
  isDragging.value = false
}
</script>
&#10;<template>
  <div
    class=&quot;draggable-box&quot;
    :style=&quot;{ left: position.x + 'px', top: position.y + 'px' }&quot;
    @pointerdown=&quot;onPointerDown&quot;
    @pointermove=&quot;onPointerMove&quot;
    @pointerup=&quot;onPointerUp&quot;
  >
    Drag me
  </div>
</template>" />

أحداث المؤشر تعمل على أجهزة الماوس واللمس دون معالجة إضافية.

## اختيار الطريقة

| الاحتياج                                   | الطريقة                                      |
| ------------------------------------------ | -------------------------------------------- |
| قائمة قابلة لإعادة الترتيب أو لوحة كانبان  | vue-draggable-plus                           |
| سحب عنصر من منطقة A إلى منطقة B            | واجهة API الأصلية أو vue-draggable-plus      |
| سحب حر التموضع (مثل canvas)                | أحداث المؤشر                                 |
| مقابض تغيير الحجم، قيود سحب مخصصة          | أحداث المؤشر                                 |
| إفلات ملف من سطح المكتب                    | واجهة API الأصلية (`@drop` + `dataTransfer.files`) |

انظر أيضًا: [كيف تعمل مراجع القوالب؟](/ar/q/template-refs) · [كيف تعمل معالجة الأحداث؟](/ar/q/event-handling)

## المراجع

- [مراجع القوالب](https://vuejs.org/guide/essentials/template-refs.html) - وثائق Vue.js
- [معالجة الأحداث](https://vuejs.org/guide/essentials/event-handling.html) - وثائق Vue.js
