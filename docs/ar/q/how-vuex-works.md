---
order: 97
title: 'كيف يعمل Vuex؟'
difficulty: 'beginner'
tags: ['state-management', 'pinia', 'vuex']
summary: 'Vuex هو تطبيق Flux ذو store واحد: state يحمل البيانات، getters تستخلص القيم، mutations تغير الحالة بشكل متزامن، actions تتعامل مع المنطق غير المتزامن.'
---

[Vuex](https://vuex.vuejs.org/) هي مكتبة إدارة الحالة الرسمية لـ Vue (قبل أن يحل [Pinia](/ar/q/how-pinia-works) محلها). تطبق [نمط Flux](/ar/q/flux-unidirectional-data-flow): store واحد يحمل كل الحالة المشتركة، وتتدفق التغييرات في اتجاه واحد عبر خط أنابيب صارم.

> **ملاحظة:** Vuex في وضع الصيانة. للمشاريع الجديدة، استخدم [Pinia](/ar/q/how-pinia-works). إنه الـ store الموصى به رسميًا لـ Vue 3. فهم Vuex لا يزال مهمًا لأن العديد من التطبيقات الحالية تستخدمه.

## الأجزاء الأربعة

كل Vuex store لديه أربعة مفاهيم، لكل منها دور محدد:

```text
مكون → dispatch(Action) → commit(Mutation) → State → Getters → مكون
```

<img src="/diagrams/en/vuex.svg" alt="مخطط تدفق يوضح خط أنابيب Vuex: مكون → dispatch Action → commit Mutation → State → Getters" style="max-width: 100%;" />

### State

مصدر الحقيقة الوحيد: كائن تفاعلي يحمل كل البيانات المشتركة. المكونات تقرأ منه، لكن لا تكتب إليه مباشرة.

```ts
const store = createStore({
  state: {
    users: [] as User[],
    loading: false
  }
})
```

### Getters

قيم محسوبة مشتقة من state. تخزن نتائجها ولا تعيد الحساب إلا عندما تتغير الحالة الأساسية، نفس مفهوم `computed()` في المكون.

```ts
getters: {
  activeUsers: (state) => state.users.filter(u => u.isActive),
  userCount: (state, getters) => getters.activeUsers.length
}
```

### Mutations

الطريقة الوحيدة لتغيير state. يجب أن تكون mutations **متزامنة**. هذا هو القيد الرئيسي. يضمن أن كل تغيير في الحالة يمكن تتبعه في Vue DevTools (يمكنك رؤية متى وكيف تغيرت الحالة بالضبط).

```ts
mutations: {
  SET_USERS(state, users: User[]) {
    state.users = users
  },
  SET_LOADING(state, value: boolean) {
    state.loading = value
  }
}
```

### Actions

حيث يعيش المنطق غير المتزامن. Actions لا تغير الحالة مباشرة؛ تستدعي mutations عبر `commit()`. هذا الفصل هو السبب في أن Vuex يمكنه تتبع كل تغيير في الحالة: mutations هي عنق الزجاجة، وهي دائمًا متزامنة.

```ts
actions: {
  async fetchUsers({ commit }) {
    commit('SET_LOADING', true)
    const response = await fetch('/api/users')
    const users = await response.json()
    commit('SET_USERS', users)
    commit('SET_LOADING', false)
  }
}
```

## استخدام الـ store في مكون

```vue
<script setup lang="ts">
import { computed } from 'vue'
import { useStore } from 'vuex'

const store = useStore()

const users = computed(() => store.state.users)
const activeUsers = computed(() => store.getters.activeUsers)

function loadUsers() {
  store.dispatch('fetchUsers')
}
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
import { computed } from 'vue'
import { useStore } from 'vuex'
&#10;const store = useStore()
&#10;const users = computed(() => store.state.users)
const activeUsers = computed(() => store.getters.activeUsers)
&#10;function loadUsers() {
  store.dispatch('fetchUsers')
}
</script>" />

لاحظ الواجهة البرمجية القائمة على النصوص: `commit('SET_USERS')`، `dispatch('fetchUsers')`، `store.getters.activeUsers`. هذه النصوص ليست آمنة من حيث الأنواع. الأخطاء الإملائية تصبح أخطاء وقت تشغيل، وليس أخطاء ترجمة. هذا أحد الأسباب الرئيسية التي أدت إلى إنشاء Pinia.

## الوحدات (Modules)

التطبيقات الكبيرة تقسم الـ store إلى [وحدات](https://vuex.vuejs.org/guide/modules.html)، كل منها بحالته، و mutations، و actions، و getters الخاصة به. الوحدات ذات النطاق (namespaced) تمنع تضارب الأسماء:

```ts
const userModule = {
  namespaced: true,
  state: () => ({ list: [] as User[] }),
  mutations: {
    SET_LIST(state, users: User[]) {
      state.list = users
    }
  }
}

// الوصول: store.commit('user/SET_LIST', users)
```

## لماذا استبدل Pinia Vuex

تصميم Vuex (خاصة طبقة mutations والواجهة البرمجية القائمة على النصوص) تم إنشاؤه قبل أن يصبح TypeScript شائعًا في مشاريع Vue. Pinia يحل نقاط الألم: استنتاج TypeScript كامل، لا mutations (actions تغير الحالة مباشرة)، لا مفاتيح نصية، لا وحدات ذات نطاق. إذا كنت تبدأ مشروعًا جديدًا، [استخدم Pinia](/ar/q/how-pinia-works).

انظر أيضًا: [كيف يعمل Pinia؟](/ar/q/how-pinia-works) · [ما هو نمط Flux / تدفق البيانات أحادي الاتجاه؟](/ar/q/flux-unidirectional-data-flow) · [كيف تختبر Pinia store؟](/ar/q/test-pinia-store)

## المراجع

- [ما هو Vuex؟](https://vuex.vuejs.org/) - توثيق Vuex
- [بدء الاستخدام](https://vuex.vuejs.org/guide/) - توثيق Vuex
- [الوحدات](https://vuex.vuejs.org/guide/modules.html) - توثيق Vuex
