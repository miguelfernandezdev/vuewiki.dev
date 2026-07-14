---
order: 77
title: 'ما هما readonly و shallowReadonly؟'
difficulty: 'intermediate'
tags: ['reactivity', 'provide-inject']
summary: 'readonly() تجعل الكائن غير قابل للتعديل بعمق (الكتابة تحذر في التطوير، تفشل بصمت في الإنتاج). shallowReadonly() تحمي فقط المستوى العلوي.'
---

`readonly()` تنشئ proxy تفاعليًا غير قابل للتعديل بعمق. يمكنك قراءة جميع الخصائص وهي تبقى تفاعلية ([computed](https://vuejs.org/api/reactivity-core.html#computed) والمراقبون ما زالوا يتتبعون التغييرات من المصدر الأصلي)، لكن أي محاولة لتعديلها تشغل تحذيرًا في بيئة التطوير وتفشل بصمت في الإنتاج. `shallowReadonly()` تفعل نفس الشيء لكن فقط للمستوى العلوي: الكائنات المتداخلة تبقى قابلة للتعديل.

## readonly

```ts
import { reactive, readonly } from 'vue'

const state = reactive({ count: 0, nested: { value: 'hello' } })
const readonlyState = readonly(state)

readonlyState.count++ // [Vue warn]: Set operation on key "count" failed: target is readonly
readonlyState.nested.value = 'world' // [Vue warn]: نفس التحذير، للقراءة فقط بعمق

state.count++ // يعمل، و readonlyState.count يعكس التغيير
```

`readonlyState` هي عرض للقراءة فقط لـ `state`. إنها تتبع نفس المصدر التفاعلي، لذا عندما يتغير `state.count`، أي شيء يراقب `readonlyState.count` يعيد التصيير. لكن لا يمكنك الكتابة عبر proxy القراءة فقط.

## shallowReadonly

```ts
import { reactive, shallowReadonly } from 'vue'

const state = reactive({ count: 0, nested: { value: 'hello' } })
const shallow = shallowReadonly(state)

shallow.count++ // [Vue warn]: للقراءة فقط
shallow.nested.value = 'world' // يعمل — الخصائص المتداخلة ليست للقراءة فقط
```

فقط الخصائص الجذرية محمية. الكائنات المتداخلة هي نفس المراجع التفاعلية للأصل، والتعديلات تمر دون تحذيرات.

## حالة الاستخدام الأساسية: عرض حالة المخزن بأمان

الاستخدام الأكثر شيوعًا لـ `readonly` هو في composables أو المخازن حيث تريد للمستهلكين قراءة الحالة ولكن ليس تعديلها مباشرة:

```ts
// composables/useAuth.ts
const user = ref<User | null>(null)
const isAuthenticated = computed(() => user.value !== null)

async function login(credentials: Credentials) {
  user.value = await $fetch('/api/login', {
    method: 'POST',
    body: credentials
  })
}

function logout() {
  user.value = null
}

export function useAuth() {
  return {
    user: readonly(user),
    isAuthenticated,
    login,
    logout
  }
}
```

المكونات يمكنها قراءة `user` وتتبع التغييرات، لكن لا يمكنها فعل `user.value = fakeUser`. يجب أن تمر عبر `login()` و `logout()`، مما يفرض مكانًا واحدًا حيث تحدث التعديلات.

## provide/inject مع readonly

عند تمرير حالة تفاعلية لأسفل شجرة المكونات، لفها في `readonly` لمنع المكونات الابنة من تعديل حالة الأب:

```vue
<!-- Parent.vue -->
<script setup>
const config = reactive({
  theme: 'dark',
  locale: 'en'
})

provide('config', readonly(config))
provide('updateConfig', (patch: Partial<typeof config>) => {
  Object.assign(config, patch)
})
</script>
```

<PlaygroundLink code="<script setup>
const config = reactive({
  theme: 'dark',
  locale: 'en'
})
&#10;provide('config', readonly(config))
provide('updateConfig', (patch: Partial<typeof config>) => {
  Object.assign(config, patch)
})
</script>" />

```vue
<!-- DeepChild.vue -->
<script setup>
const config = inject<Readonly<{ theme: string; locale: string }>>('config')
const updateConfig = inject<(patch: any) => void>('updateConfig')

// config.theme = 'light' // يحذر — للقراءة فقط
updateConfig({ theme: 'light' }) // يعمل — يمر عبر دالة الأب
</script>
```

<PlaygroundLink code="<script setup>
const config = inject<Readonly<{ theme: string; locale: string }>>('config')
const updateConfig = inject<(patch: any) => void>('updateConfig')
&#10;// config.theme = 'light' // warns — readonly
updateConfig({ theme: 'light' }) // works — goes through the parent's function
</script>" />

هذا يفرض تدفق بيانات باتجاه واحد عبر شجرة provide/inject، مشابهًا لكيفية كون props للقراءة فقط.

## متى تستخدم كلًا منهما

| السيناريو                                                | الاستخدام                              |
| ------------------------------------------------------- | -------------------------------------- |
| عرض حالة من composable                                  | `readonly(state)`                      |
| Provide بيانات تفاعلية للسلالة                          | `readonly(state)` عبر `provide`        |
| كائن إعدادات كبير حيث فقط المستوى العلوي مهم             | `shallowReadonly(config)`              |
| كائن طرف ثالث بحالة متداخلة لا يمكنك التحكم بها          | `shallowReadonly(instance)`            |
| بيانات غير قابلة للتعديل لا تتغير أبدًا                  | `Object.freeze` (غير تفاعلي تمامًا)    |

## readonly مقابل Object.freeze

|                            | `readonly`                       | `Object.freeze`                   |
| -------------------------- | -------------------------------- | --------------------------------- |
| تفاعلي                     | نعم، يتتبع المصدر                | لا، يتجاوز التفاعلية تمامًا       |
| منع التعديل                | تحذير في التطوير، فشل صامت في الإنتاج | TypeError في الوضع الصارم     |
| العمق                      | عميق (جميع الخصائص المتداخلة)    | ضحل (يجب التجميد بشكل متكرر)      |
| هل يمكن تعديل المصدر؟      | نعم، عبر الأصل                   | لا، الكائن نفسه مجمد              |
| حالة الاستخدام             | وصول متحكم به لحالة حية          | تحسين البيانات الثابتة            |

الفرق الرئيسي: `readonly` تنشئ عرضًا للقراءة فقط لبيانات يمكن أن تتغير عبر المرجع الأصلي. `Object.freeze` يجعل البيانات غير قابلة للتعديل بشكل دائم للجميع.

انظر أيضًا: [ماذا يحدث عند استخدام Object.freeze() على بيانات تفاعلية؟](/ar/q/object-freeze-reactive) · [ما هو خطر هوية وكيل التفاعلية؟](/ar/q/proxy-identity-hazard)

## المراجع

- [readonly() - وثائق Vue](https://vuejs.org/api/reactivity-core.html#readonly)
- [shallowReadonly() - وثائق Vue](https://vuejs.org/api/reactivity-advanced.html#shallowreadonly)
- [provide / inject - دليل Vue](https://vuejs.org/guide/components/provide-inject.html)
