---
order: 131
title: 'ما هو نمط الحاوية-العرض في Vue؟'
difficulty: 'intermediate'
tags: ['architecture', 'components', 'vueuse']
summary: 'الحاويات تتعامل مع المنطق وجلب البيانات؛ مكونات العرض تستقبل الخصائص وتصدر الأحداث. في Vue 3، غالبًا ما تحل composables محل الحاويات.'
---

نمط الحاوية-العرض يفصل المكونات إلى دورين: الحاويات تتعامل مع المنطق والبيانات، مكونات العرض تتعامل مع واجهة المستخدم. الحاويات تجلب البيانات وتدير الحالة وتستدعي واجهات البرمجة. مكونات العرض تستقبل كل شيء عبر الخصائص وتصدر الأحداث. لا تعرف من أين تأتي البيانات.

<img src="/diagrams/en/container-presentational-pattern.svg" alt="مخطط طبقي يظهر مكون الحاوية يمرر الخصائص إلى مكون العرض الذي يصدر الأحداث لأعلى" style="max-width: 100%;" />

## مكون العرض (واجهة مستخدم نقية)

```vue
<!-- components/UserCard.vue -->
<script setup lang="ts">
defineProps<{
  name: string
  email: string
  avatar: string
}>()

defineEmits<{
  edit: []
  delete: []
}>()
</script>

<template>
  <div class="user-card">
    <img :src="avatar" :alt="name" />
    <h3>{{ name }}</h3>
    <p>{{ email }}</p>
    <button @click="$emit('edit')">Edit</button>
    <button @click="$emit('delete')">Delete</button>
  </div>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
defineProps<{
  name: string
  email: string
  avatar: string
}>()
&#10;defineEmits<{
  edit: []
  delete: []
}>()
</script>
&#10;<template>
  <div class=&quot;user-card&quot;>
    <img :src=&quot;avatar&quot; :alt=&quot;name&quot; />
    <h3>{{ name }}</h3>
    <p>{{ email }}</p>
    <button @click=&quot;$emit('edit')&quot;>Edit</button>
    <button @click=&quot;$emit('delete')&quot;>Delete</button>
  </div>
</template>" />

هذا المكون قابل لإعادة الاستخدام في أي مكان. لا يجلب بيانات، لا يصل إلى متاجر، لا يستدعي واجهات برمجة. يمكنك اختباره بتمرير الخصائص مباشرة.

## مكون الحاوية (منطق وبيانات)

```vue
<!-- views/UserListView.vue -->
<script setup lang="ts">
const { data: users, refresh } = await useFetch('/api/users')

async function handleDelete(userId: string) {
  await $fetch(`/api/users/${userId}`, { method: 'DELETE' })
  refresh()
}

function handleEdit(userId: string) {
  navigateTo(`/users/${userId}/edit`)
}
</script>

<template>
  <div>
    <h1>Users</h1>
    <UserCard
      v-for="user in users"
      :key="user.id"
      :name="user.name"
      :email="user.email"
      :avatar="user.avatar"
      @edit="handleEdit(user.id)"
      @delete="handleDelete(user.id)"
    />
  </div>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
const { data: users, refresh } = await useFetch('/api/users')
&#10;async function handleDelete(userId: string) {
  await $fetch(`/api/users/${userId}`, { method: 'DELETE' })
  refresh()
}
&#10;function handleEdit(userId: string) {
  navigateTo(`/users/${userId}/edit`)
}
</script>
&#10;<template>
  <div>
    <h1>Users</h1>
    <UserCard
      v-for=&quot;user in users&quot;
      :key=&quot;user.id&quot;
      :name=&quot;user.name&quot;
      :email=&quot;user.email&quot;
      :avatar=&quot;user.avatar&quot;
      @edit=&quot;handleEdit(user.id)&quot;
      @delete=&quot;handleDelete(user.id)&quot;
    />
  </div>
</template>" />

الحاوية تعرف عن واجهة البرمجة والتوجيه وما يحدث عند إجراءات المستخدم. `UserCard` لا يعرف شيئًا من هذا.

## لماذا هذا مهم

**قابلية الاختبار.** مكونات العرض سهلة الاختبار: ثبت مع خصائص، تحقق من الناتج، شغّل الأحداث. لا حاجة لمحاكاة واجهات برمجة أو متاجر.

**قابلية إعادة الاستخدام.** نفس `UserCard` يعمل في قائمة، نافذة منبثقة، نتيجة بحث، أو صفحة Storybook. لا يهتم بالسياق.

**سهولة القراءة.** عندما تفتح مكون عرض، تفهم فورًا ما يعرضه. عندما تفتح حاوية، تفهم فورًا ما البيانات التي يديرها.

## مع composables (نهج Vue الحديث)

في Vue 3، غالبًا ما تحل composables محل الحاويات. بدلاً من مكون حاوية، encapsulate composable المنطق:

```ts
// composables/useUsers.ts
export function useUsers() {
  const { data: users, refresh } = useFetch('/api/users')

  async function deleteUser(id: string) {
    await $fetch(`/api/users/${id}`, { method: 'DELETE' })
    refresh()
  }

  return { users, deleteUser }
}
```

```vue
<!-- views/UserListView.vue -->
<script setup>
const { users, deleteUser } = useUsers()
</script>

<template>
  <UserCard
    v-for="user in users"
    :key="user.id"
    v-bind="user"
    @delete="deleteUser(user.id)"
  />
</template>
```

<PlaygroundLink code="<script setup>
const { users, deleteUser } = useUsers()
</script>
&#10;<template>
  <UserCard
    v-for=&quot;user in users&quot;
    :key=&quot;user.id&quot;
    v-bind=&quot;user&quot;
    @delete=&quot;deleteUser(user.id)&quot;
  />
</template>" />

مكون الصفحة أصبح أنحف لأن composable يملك المنطق. مكون العرض يبقى كما هو.

## متى تطبق هذا النمط

| الموقف                                      | هل تطبق النمط؟                        |
| ---------------------------------------------- | ------------------------------------- |
| المكون يُعاد استخدامه في أماكن متعددة         | نعم                                   |
| المكون يجلب بياناته الخاصة ويعرضها  | قسمه إلى حاوية + عرض |
| مكون بسيط لمرة واحدة                       | لا يستحق التكلفة الإضافية                |
| مكون على مستوى صفحة مع منطق خاص بالمسار | الصفحة هي الحاوية             |

لا تقسم كل مكون. طبق النمط عندما يخلط مكون جلب البيانات مع عرض واجهة المستخدم وتريد إعادة استخدام جزء واجهة المستخدم أو اختباره بشكل مستقل.

انظر أيضًا: [ما هو composable؟](/ar/q/what-is-a-composable) · [ما هو نمط المكونات المركبة؟](/ar/q/compound-components-pattern) · [ما هو رفع الحالة؟](/ar/q/lifting-state-up)

## المراجع

- [Composables](https://vuejs.org/guide/reusability/composables.html) - Vue.js docs
- [Props](https://vuejs.org/guide/components/props.html) - Vue.js docs
