---
order: 139
title: 'كيف تصمم تطبيق Vue 3 ليتوسع عبر فرق متعددة؟'
difficulty: 'advanced'
tags: ['architecture', 'pinia']
summary: 'نظم حسب مجال العمل (وحدات الميزات)، وليس الطبقات التقنية. كل فريق يملك شريحة عمودية بمكوناته ومخازنه ومساراته الخاصة.'
---

نظم الكود حسب مجال العمل، وليس حسب الطبقة التقنية. كل فريق يملك شريحة عمودية من التطبيق (وحدة ميزة) بمكوناته و composables ومخازنه ومساراته الخاصة. الكود المشترك يذهب في حزمة منفصلة مع حدود API صارمة. الهدف هو أن الفرق يمكنها النشر بشكل مستقل دون التدخل في كود بعضها البعض.

## هيكل الدليل المعتمد على الميزات

بدلاً من التجميع حسب النوع (كل المكونات معًا، كل المخازن معًا)، جَمّع حسب المجال:

```
src/
├── features/
│   ├── auth/
│   │   ├── components/
│   │   ├── composables/
│   │   ├── stores/
│   │   ├── routes.ts
│   │   └── index.ts          ← API عام
│   ├── billing/
│   │   ├── components/
│   │   ├── composables/
│   │   ├── stores/
│   │   ├── routes.ts
│   │   └── index.ts
│   └── dashboard/
│       ├── components/
│       ├── composables/
│       ├── stores/
│       ├── routes.ts
│       └── index.ts
├── shared/
│   ├── components/            ← نظام التصميم
│   ├── composables/           ← أدوات شاملة
│   ├── types/
│   └── index.ts
├── app/
│   ├── App.vue
│   ├── router.ts             ← يجمع مسارات الميزات
│   └── main.ts
```

ملف `index.ts` لكل ميزة يصدر فقط ما يُسمح للميزات الأخرى باستيراده. المكونات والمساعدات الداخلية تبقى خاصة.

## حدود الوحدات مع تصديرات برميلية

```ts
// features/auth/index.ts — API عام
export { useAuth } from './composables/useAuth'
export { LoginPage } from './components/LoginPage.vue'
export { authRoutes } from './routes'
export type { User, AuthState } from './types'

// كل شيء آخر في auth/ داخلي
```

فرض هذا بقواعد ESLint التي تقيد الاستيرادات العميقة:

```js
// eslint.config.js
{
  rules: {
    'no-restricted-imports': ['error', {
      patterns: [
        {
          group: ['@/features/*/components/*', '@/features/*/composables/*', '@/features/*/stores/*'],
          message: 'Import from the feature barrel (index.ts), not from internal files.'
        }
      ]
    }]
  }
}
```

## تكوين المسارات

كل ميزة تحدد مساراتها الخاصة. موجه التطبيق يجمعها:

```ts
// features/billing/routes.ts
export const billingRoutes: RouteRecordRaw[] = [
  {
    path: '/billing',
    component: () => import('./components/BillingLayout.vue'),
    children: [
      {
        path: '',
        component: () => import('./components/BillingDashboard.vue')
      },
      { path: 'invoices', component: () => import('./components/Invoices.vue') }
    ]
  }
]
```

```ts
// app/router.ts
import { authRoutes } from '@/features/auth'
import { billingRoutes } from '@/features/billing'
import { dashboardRoutes } from '@/features/dashboard'

const router = createRouter({
  routes: [...authRoutes, ...billingRoutes, ...dashboardRoutes]
})
```

الفرق تضيف مسارات لميزتها الخاصة دون لمس ملف الموجه العام.

## حالة مشتركة عبر الميزات

يجب أن تتجنب الميزات استيراد مخازن بعضها البعض مباشرة. عندما تحتاج ميزتان لمشاركة البيانات، استخدم أحد هذه الأنماط:

```ts
// shared/composables/useCurrentUser.ts
// واجهة رقيقة يملكها auth، يستهلكها الآخرون
const currentUser = ref<User | null>(null)

export function useCurrentUser() {
  return { user: readonly(currentUser) }
}

export function setCurrentUser(user: User | null) {
  currentUser.value = user
}
```

ميزة auth تستدعي `setCurrentUser` بعد تسجيل الدخول. الميزات الأخرى تستدعي `useCurrentUser()` للقراءة. الـ composable المشترك هو العقد بينهما.

## المستودع الأحادي للمؤسسات الأكبر

عندما تكون الفرق مستقلة تمامًا، انقل الميزات إلى حزم:

```
packages/
├── auth/          ← الفريق ألفا
├── billing/       ← الفريق بيتا
├── dashboard/     ← الفريق جاما
├── ui/            ← فريق نظام التصميم
└── app/           ← فريق الغلاف (يجمع كل شيء)
```

كل حزمة لها `package.json` واختبارات وخط أنابيب بناء خاص بها. حزمة `app` تستورد الأخرى كتبعيات. هنا تأتي أدوات مثل pnpm workspaces و Turborepo أو Nx.

## المبادئ الرئيسية

| المبدأ                                        | لماذا                                                    |
| --------------------------------------------- | -------------------------------------------------------- |
| وحدات الميزات فوق الطبقات التقنية             | الفرق تملك عموديات، وليس أفقيات                           |
| التصديرات البرميلية كـ API عام                | يمنع الارتباط بالهيكل الداخلي                             |
| الكود المشترك صريح وله إصدارات                | التغييرات على الكود المشترك مرئية لجميع المستهلكين        |
| الميزات لا تستورد داخليات بعضها البعض          | استخدم عقودًا مشتركة (composables، أنواع، أحداث)          |
| مسارات محملة بتكاسل لكل ميزة                  | كل ميزة قطعة منفصلة، تقلل التحميل الأولي                   |
| قواعد Lint تفرض الحدود                        | البشر ينسون، المدققات لا تنسى                             |

انظر أيضًا: [كيف تنظم مشروع Vue كبير؟](/ar/q/large-project-structure) · [كيف تنظم واجهة صغيرة مع Vue؟](/ar/q/micro-frontends-vue) · [ما هي الأنماط المضادة الشائعة في قواعد Vue الكبيرة؟](/ar/q/vue-anti-patterns)

## المراجع

- [هيكل المشروع](https://vuejs.org/guide/scaling-up/project-structure.html) - وثائق Vue.js
- [دليل الأنماط](https://vuejs.org/style-guide/) - وثائق Vue.js
- [Pinia](https://pinia.vuejs.org/) - وثائق Pinia
