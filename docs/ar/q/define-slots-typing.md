---
order: 107
title: 'كيف تكتب أنواع الخانات (slots) باستخدام defineSlots؟'
difficulty: 'intermediate'
tags: ['typescript', 'components', 'slots']
summary: 'defineSlots (Vue 3.3+) يعلن عقد النوع لخانات المكون، مما يعطي المستهلكين إكمال تلقائي وتحقق من الأنواع على الخانات النطاقية.'
---

`defineSlots` هو ماكرو مترجم (Vue 3.3+) يعلن عقد النوع لخانات المكون الخاص بك. بدونه، تكون خصائص الخانة النطاقية غير معنونة ولا يحصل المستهلكون على إكمال تلقائي أو تحقق من الأنواع. معه، يعرف القالب الأب بالضبط أي الخصائص تعرضها كل خانة.

## الاستخدام الأساسي

```vue
<!-- DataList.vue -->
<script setup lang="ts">
interface Item {
  id: number
  label: string
}

defineProps<{ items: Item[] }>()

defineSlots<{
  default(props: { item: Item; index: number }): any
  empty(): any
}>()
</script>

<template>
  <ul v-if="items.length">
    <li v-for="(item, index) in items" :key="item.id">
      <slot :item="item" :index="index" />
    </li>
  </ul>
  <slot v-else name="empty" />
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
interface Item {
  id: number
  label: string
}
&#10;defineProps<{ items: Item[] }>()
&#10;defineSlots<{
  default(props: { item: Item; index: number }): any
  empty(): any
}>()
</script>
&#10;<template>
  <ul v-if=&quot;items.length&quot;>
    <li v-for=&quot;(item, index) in items&quot; :key=&quot;item.id&quot;>
      <slot :item=&quot;item&quot; :index=&quot;index&quot; />
    </li>
  </ul>
  <slot v-else name=&quot;empty&quot; />
</template>" />

الآن عندما يستخدم مكون أب هذا المكون، تكون خصائص الخانة معنونة:

```vue
<DataList :items="products">
  <!-- 'item' معنون كـ Item، 'index' كـ number -->
  <template #default="{ item, index }">
    <span>{{ index + 1 }}. {{ item.label }}</span>
  </template>

  <template #empty>
    <p>لم يتم العثور على عناصر.</p>
  </template>
</DataList>
```

<PlaygroundLink code="<DataList :items=&quot;products&quot;>
&#10;  <template #default=&quot;{ item, index }&quot;>
    <span>{{ index + 1 }}. {{ item.label }}</span>
  </template>
&#10;  <template #empty>
    <p>No items found.</p>
  </template>
</DataList>" />

## الصيغة

كل خانة هي توقيع دالة حيث المعامل هو كائن خصائص الخانة ونوع الإرجاع هو `any`:

```ts
defineSlots<{
  slotName(props: { /* خصائص الخانة النطاقية */ }): any
}>()
```

للخانات بدون خصائص نطاقية، استخدم قائمة معاملات فارغة:

```ts
defineSlots<{
  header(): any
  default(): any
  footer(): any
}>()
```

## مثال واقعي: مكون جدول

```vue
<!-- DataTable.vue -->
<script setup lang="ts" generic="T extends { id: string | number }">
defineProps<{
  rows: T[]
  columns: Array<{ key: keyof T; label: string }>
}>()

defineSlots<{
  header(props: { columns: Array<{ key: keyof T; label: string }> }): any
  cell(props: { row: T; column: keyof T; value: T[keyof T] }): any
  empty(): any
}>()
</script>

<template>
  <table>
    <thead>
      <slot name="header" :columns="columns">
        <tr>
          <th v-for="col in columns" :key="String(col.key)">{{ col.label }}</th>
        </tr>
      </slot>
    </thead>
    <tbody>
      <template v-if="rows.length">
        <tr v-for="row in rows" :key="row.id">
          <td v-for="col in columns" :key="String(col.key)">
            <slot
              name="cell"
              :row="row"
              :column="col.key"
              :value="row[col.key]"
            >
              {{ row[col.key] }}
            </slot>
          </td>
        </tr>
      </template>
      <tr v-else>
        <td :colspan="columns.length">
          <slot name="empty">لا توجد بيانات</slot>
        </td>
      </tr>
    </tbody>
  </table>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot; generic=&quot;T extends { id: string | number }&quot;>
defineProps<{
  rows: T[]
  columns: Array<{ key: keyof T; label: string }>
}>()
&#10;defineSlots<{
  header(props: { columns: Array<{ key: keyof T; label: string }> }): any
  cell(props: { row: T; column: keyof T; value: T[keyof T] }): any
  empty(): any
}>()
</script>
&#10;<template>
  <table>
    <thead>
      <slot name=&quot;header&quot; :columns=&quot;columns&quot;>
        <tr>
          <th v-for=&quot;col in columns&quot; :key=&quot;String(col.key)&quot;>{{ col.label }}</th>
        </tr>
      </slot>
    </thead>
    <tbody>
      <template v-if=&quot;rows.length&quot;>
        <tr v-for=&quot;row in rows&quot; :key=&quot;row.id&quot;>
          <td v-for=&quot;col in columns&quot; :key=&quot;String(col.key)&quot;>
            <slot
              name=&quot;cell&quot;
              :row=&quot;row&quot;
              :column=&quot;col.key&quot;
              :value=&quot;row[col.key]&quot;
            >
              {{ row[col.key] }}
            </slot>
          </td>
        </tr>
      </template>
      <tr v-else>
        <td :colspan=&quot;columns.length&quot;>
          <slot name=&quot;empty&quot;>No data</slot>
        </td>
      </tr>
    </tbody>
  </table>
</template>" />

بالدمج مع `generic`، تُستنتج خصائص الخانة من نوع البيانات الفعلي المُمرر إلى المكون.

## تقديم الخانة الشرطي

استخدم `$slots` للتحقق مما إذا كانت الخانة قد تم توفيرها وتجنب تقديم أغلفة فارغة:

```vue
<script setup lang="ts">
defineSlots<{
  header(): any
  default(): any
  footer(): any
}>()
</script>

<template>
  <div class="card">
    <header v-if="$slots.header" class="card-header">
      <slot name="header" />
    </header>
    <div class="card-body">
      <slot />
    </div>
    <footer v-if="$slots.footer" class="card-footer">
      <slot name="footer" />
    </footer>
  </div>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
defineSlots<{
  header(): any
  default(): any
  footer(): any
}>()
</script>
&#10;<template>
  <div class=&quot;card&quot;>
    <header v-if=&quot;$slots.header&quot; class=&quot;card-header&quot;>
      <slot name=&quot;header&quot; />
    </header>
    <div class=&quot;card-body&quot;>
      <slot />
    </div>
    <footer v-if=&quot;$slots.footer&quot; class=&quot;card-footer&quot;>
      <slot name=&quot;footer&quot; />
    </footer>
  </div>
</template>" />

## قبل defineSlots (Vue < 3.3)

كان عليك استخدام `SlotsType` مع `defineComponent`:

```ts
import { defineComponent, type SlotsType } from 'vue'

export default defineComponent({
  slots: Object as SlotsType<{
    default: { item: Item; index: number }
    empty: {}
  }>,
  setup(props, { slots }) {
    // slots.default معنون
  }
})
```

`defineSlots` استبدل هذا بماكرو أنظف في سطر واحد داخل `<script setup>`.

انظر أيضًا: [ما هي الخانات (slots)؟](/ar/q/slots) · [كيف تعمل المكونات العامة؟](/ar/q/generic-components)

## المراجع

- [defineSlots()](https://vuejs.org/api/sfc-script-setup.html#defineslots) - وثائق Vue.js
- [الخانات (Slots)](https://vuejs.org/guide/components/slots.html) - وثائق Vue.js
