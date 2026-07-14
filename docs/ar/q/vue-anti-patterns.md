---
order: 140
title: 'ما هي الأنماط المعاكسة الشائعة في قواعد بيانات Vue الكبيرة؟'
difficulty: 'advanced'
tags: ['architecture', 'pinia', 'watchers', 'provide-inject']
summary: 'مكونات ضخمة، كل شيء في المخازن، مراقبون بدلاً من computed، تمرير الخصائص بدون provide/inject، وارتباط وثيق بالمكتبات الخارجية.'
---

الأنماط المعاكسة الأكثر ضررًا في مشاريع Vue ليست أخطاء نحوية. إنها قرارات هيكلية تشعر بالإنتاجية في البداية لكنها تخلق مشاكل متراكمة مع نمو قاعدة الكود. إليك تلك التي تظهر مرارًا في كود الإنتاج الحقيقي.

## 1. المكونات الضخمة

مكونات تفعل كل شيء: تجلب البيانات، تدير الحالة، تتعامل مع منطق الأعمال، وتعرض قالبًا معقدًا. تنمو إلى 500+ سطر وتصبح من المستحيل اختبارها أو إعادة استخدامها.

```vue
<!-- سيئ: UserDashboard.vue يفعل كل شيء -->
<script setup>
const users = ref([])
const searchQuery = ref('')
const sortBy = ref('name')
const isLoading = ref(false)
const error = ref(null)
const selectedUser = ref(null)
const isModalOpen = ref(false)

onMounted(async () => {
  isLoading.value = true
  try {
    users.value = await $fetch('/api/users')
  } catch (e) {
    error.value = e.message
  } finally {
    isLoading.value = false
  }
})

const filteredUsers = computed(() => {
  /* 30 سطر من التصفية والفرز */
})

function selectUser(user) {
  /* ... */
}
function deleteUser(id) {
  /* ... */
}
function exportToCsv() {
  /* ... */
}
function sendInvitation(email) {
  /* ... */
}
</script>

<template>
  <!-- 200 سطر من القالب -->
</template>
```

<PlaygroundLink code="<script setup>
const users = ref([])
const searchQuery = ref('')
const sortBy = ref('name')
const isLoading = ref(false)
const error = ref(null)
const selectedUser = ref(null)
const isModalOpen = ref(false)
&#10;onMounted(async () => {
  isLoading.value = true
  try {
    users.value = await $fetch('/api/users')
  } catch (e) {
    error.value = e.message
  } finally {
    isLoading.value = false
  }
})
&#10;const filteredUsers = computed(() => {
  /* 30 lines of filtering and sorting */
})
&#10;function selectUser(user) {
  /* ... */
}
function deleteUser(id) {
  /* ... */
}
function exportToCsv() {
  /* ... */
}
function sendInvitation(email) {
  /* ... */
}
</script>
&#10;<template>
&#10;</template>" />

الحل: استخرج جلب البيانات إلى composable، قسم إلى مكونات حاوية وعرض، انقل منطق الأعمال خارج المكون بالكامل.

## 2. وضع كل شيء في Pinia

إنشاء مخزن لحالة يستخدمها مكون واحد فقط، أو لبيانات يمكن أن تكون خاصية:

```ts
// نمط معاكس: مخزن لحالة نافذة منبثقة
export const useModalStore = defineStore('modal', () => {
  const isOpen = ref(false)
  return { isOpen }
})
```

إذا كان مكون واحد فقط يقرأ ويكتب الحالة، يجب أن يكون `ref` محليًا. المخازن مخصصة للحالة المشتركة عبر مكونات غير مرتبطة يجب أن تبقى بعد التنقل.

## 3. مراقبون يجب أن يكونوا computed

استخدام `watch` لاشتقاق قيم يتعامل معها `computed` تلقائيًا:

```ts
// سيئ: مزامنة حالة مشتقة يدويًا
const firstName = ref('John')
const lastName = ref('Doe')
const fullName = ref('')

watch(
  [firstName, lastName],
  ([f, l]) => {
    fullName.value = `${f} ${l}`
  },
  { immediate: true }
)

// جيد: دع نظام التفاعل يقوم بعمله
const fullName = computed(() => `${firstName.value} ${lastName.value}`)
```

كل مراقب غير ضروري هو خطأ مزامنة ينتظر الحدوث.

## 4. المراقبة العميقة عندما لا تحتاجها

```ts
// سيئ: مراقبة عميقة لكائن كبير لاكتشاف تغيير خاصية واحدة
watch(
  user,
  (newUser) => {
    updateHeader(newUser.name)
  },
  { deep: true }
)

// جيد: راقب فقط ما تحتاجه
watch(
  () => user.value.name,
  (newName) => {
    updateHeader(newName)
  }
)
```

`deep: true` يجتاز كل خاصية متداخلة عند كل تغيير. للكائنات الكبيرة، هذا مكلف ويشغل المراقب عند كل تغيير لأي خاصية، وليس فقط التي تهمك.

## 5. تغيير الخصائص

تعديل خاصية مباشرة أو تغيير محتويات كائن/مصفوفة خاصية من مكون ابن:

```ts
// سيئ: تغيير كائن الخاصية
props.user.name = 'اسم جديد' // يعمل لكنه ينتهك تدفق البيانات أحادي الاتجاه

// جيد: أصدر حدثًا ودع المكون الأب يتعامل معه
emit('update:user', { ...props.user, name: 'اسم جديد' })
```

خصائص الكائن تُمرر بالمرجع، لذا التغييرات "تعمل" بدون تحذيرات، لكنها تنشئ تدفق بيانات غير مرئي يستحيل تتبعه في تطبيق كبير.

## 6. منطق الأعمال في المكونات

وضع استدعاءات API، وتحويل البيانات، وقواعد التحقق، وقرارات الأعمال مباشرة في كتل `<script setup>` للمكونات. عندما تحتاج نفس المنطق في مكان آخر، يتم نسخه ولصقه.

```ts
// سيئ: قاعدة عمل مضمنة في مكون
if (order.total > 100 && user.tier === 'gold') {
  discount = order.total * 0.15
} else if (order.total > 50) {
  discount = order.total * 0.05
}

// جيد: استخرج إلى دالة نقية
// utils/pricing.ts
export function calculateDiscount(total: number, tier: string): number {
  if (total > 100 && tier === 'gold') return total * 0.15
  if (total > 50) return total * 0.05
  return 0
}
```

الدوال النقية سهلة الاختبار وإعادة الاستخدام. المكونات يجب أن تنسق، لا تحسب.

## 7. ناقل الأحداث لكل شيء

استبدال تدفق البيانات المنظم (خصائص، emit، provide/inject، مخازن) بناقل أحداث عام:

```ts
// نمط معاكس: أحداث تطير في كل مكان
eventBus.emit('user-updated', user)
eventBus.emit('cart-cleared')
eventBus.emit('notification-show', { message: 'تم' })
```

ناقلات الأحداث تنشئ تبعيات غير مرئية. عندما ينكسر شيء، عليك البحث في قاعدة الكود بأكملها لتعرف من يصدر ومن يستمع. في Vue 3، تم إزالة هذا النمط عمدًا من المكتبة الأساسية.

## 8. تصميم واجهة مكون غير متناسق

مكونات بعشرات الخصائص تتحكم في كل شيء، بدون تسمية متناسقة، وسلوك يتغير بناءً على تركيبات الخصائص:

```vue
<!-- نمط معاكس: سباغيتي مدفوعة بالخصائص -->
<DataTable
  :data="items"
  :columns="cols"
  :sortable="true"
  :filterable="true"
  :paginated="true"
  :page-size="20"
  :show-header="true"
  :show-footer="false"
  :selectable="true"
  :selection-mode="'multi'"
  :row-click-action="'expand'"
  :expandable="true"
  :export-csv="true"
  :loading="isLoading"
/>
```

<PlaygroundLink code="<DataTable
  :data=&quot;items&quot;
  :columns=&quot;cols&quot;
  :sortable=&quot;true&quot;
  :filterable=&quot;true&quot;
  :paginated=&quot;true&quot;
  :page-size=&quot;20&quot;
  :show-header=&quot;true&quot;
  :show-footer=&quot;false&quot;
  :selectable=&quot;true&quot;
  :selection-mode=&quot;'multi'&quot;
  :row-click-action=&quot;'expand'&quot;
  :expandable=&quot;true&quot;
  :export-csv=&quot;true&quot;
  :loading=&quot;isLoading&quot;
/>" />

فضل المكونات القابلة للتأليف على المكونات القابلة للتكوين: استخدم slots للتخصيص، ومكونات أصغر مركزة بدلاً من مكون واحد ضخم، والتأليف على التكوين.

## ملخص

| النمط المعاكس                 | الإصلاح                                                        |
| ---------------------------- | ---------------------------------------------------------- |
| المكونات الضخمة               | قسم إلى حاوية + عرض، استخرج composables                    |
| كل شيء في Pinia              | ref محلي للحالة المحلية، composable للمنطق القابل لإعادة الاستخدام |
| Watch بدلاً من computed      | استخدم computed للقيم المشتقة                              |
| deep: true في كل مكان        | راقب خصائص محددة باستخدام getter                           |
| تغيير الخصائص                | أصدر أحداثًا، دع المكون الأب يدير التغييرات                  |
| منطق الأعمال في المكونات     | استخرج إلى دوال نقية أو composables                          |
| ناقل الأحداث                 | استخدم props/emit، provide/inject، أو Pinia                 |
| مكونات التكوين الضخمة        | التأليف مع slots ومكونات أصغر                               |

انظر أيضًا: [كيف تنظم مشروع Vue كبير؟](/ar/q/large-project-structure) · [كيف تصمم تطبيق Vue 3 ليتوسع عبر فرق متعددة؟](/ar/q/scale-vue-multiple-teams) · [ما هو composable؟](/ar/q/what-is-a-composable)

## المراجع

- [دليل الأسلوب](https://vuejs.org/style-guide/) - وثائق Vue.js
- [أسئلة شائعة عن Composition API](https://vuejs.org/guide/extras/composition-api-faq.html) - وثائق Vue.js
- [الأداء](https://vuejs.org/guide/best-practices/performance.html) - وثائق Vue.js
