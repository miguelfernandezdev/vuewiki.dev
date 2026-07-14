---
order: 134
title: 'كيف تهيكل مشروع Vue كبير؟'
difficulty: 'advanced'
tags: ['architecture', 'pinia', 'vite']
summary: 'جمّع الملفات حسب الميزة/المجال، وليس حسب الطبقة التقنية. كل مجلد ميزة يمتلك مكوناته، composables، stores، ومسارات.'
---

Vue لا يفرض أي هيكل مشروع معين. السقالة الجديدة لـ Vite تعطيك مجلد `src/` وتترك الباقي لك. هذا يعمل بشكل جيد لعشرات الملفات، لكن مع نمو قاعدة الكود يصبح غياب الاتفاقيات مشكلة حقيقية: لا أحد يستطيع توقع أين يعيش جزء معين من المنطق، وتصبح المراجعات أصعب، ويستغرق تأهيل المطورين الجدد وقتًا أطول مما ينبغي. هدف الهيكل المتعمد بسيط: يجب أن يكون أي ملف قابلاً للعثور عليه من خلال مسؤوليته، وليس من خلال الذاكرة.

## الهيكل المسطح (التطبيقات الصغيرة)

معظم التطبيقات التي تقل عن بضع مئات من الملفات، هيكل أحادي المستوى مجمّع حسب الدور التقني كافٍ. كل مجلد له مهمة واحدة:

```
src/
├── api/              # عملاء HTTP، دوال الخدمة، محولات الاستجابة
├── assets/           # الصور، الخطوط، CSS العام — أي شيء لا يصدر منطقًا
├── components/       # مكونات واجهة مستخدم قابلة لإعادة الاستخدام (Button, Modal, DataTable)
├── composables/      # منطق تفاعلي قابل لإعادة الاستخدام (useAuth, usePagination)
├── router/           # إعداد Vue Router وحراس المسار
├── stores/           # Pinia stores — ملف واحد لكل مجال (useCartStore, useUserStore)
├── types/            # واجهات TypeScript المشتركة وأسماء الأنواع
├── utils/            # دوال مساعدة خالصة (formatDate, slugify)
├── views/            # مكونات على مستوى الصفحة مرتبطة بالمسارات
└── App.vue
```

الانضباط الرئيسي: **فقط الكود المشترك والعام يعيش هنا.** إذا كان المكون يُستخدم فقط داخل عرض واحد، فهو لا ينتمي إلى `components/`؛ بل ينتمي بجوار العرض الذي يملكه. خلط الكود المشترك والخاص بميزة في نفس المجلد المسطح هو ما يجعل `components/` يتضخم إلى 80 ملفًا بدون تجميع واضح.

## الهيكل القائم على الميزات (التطبيقات المتوسطة والكبيرة)

عندما يبدأ الهيكل المسطح في إنتاج مجلدات تحتوي على أكثر من 20 ملفًا، أو عندما يعمل عدة مطورين بالتوازي على أجزاء مختلفة من التطبيق، فإن التجميع حسب الميزة (ويسمى أيضًا بالهندسة driven-domain أو screaming architecture) هو الخيار الأفضل.

الفكرة هي أن هيكل المجلدات يجب أن يخبرك بما **يفعله** التطبيق، وليس كيف يتم تنفيذه تقنيًا:

```
src/
├── features/
│   ├── auth/
│   │   ├── components/     # LoginForm.vue, OAuthButton.vue
│   │   ├── composables/    # useSession.ts, usePermissions.ts
│   │   ├── stores/         # useAuthStore.ts
│   │   ├── types/          # AuthUser.ts, LoginPayload.ts
│   │   └── index.ts        # API العام — ما يمكن للميزات الأخرى استيراده
│   ├── catalog/
│   │   ├── components/     # ProductCard.vue, FilterPanel.vue
│   │   ├── composables/    # useProductSearch.ts, useFilters.ts
│   │   ├── stores/         # useCatalogStore.ts
│   │   ├── types/          # Product.ts, Category.ts
│   │   └── index.ts
│   └── checkout/
│       ├── components/     # CartSummary.vue, PaymentForm.vue
│       ├── composables/    # useCart.ts, useCheckout.ts
│       ├── stores/         # useCartStore.ts
│       ├── types/          # CartItem.ts, Order.ts
│       └── index.ts
├── shared/             # كود يستخدمه ميزتان أو أكثر
│   ├── components/     # AppButton.vue, AppModal.vue, AppIcon.vue
│   ├── composables/    # useToast.ts, useMediaQuery.ts
│   ├── types/          # Pagination.ts, ApiResponse.ts
│   └── utils/          # formatDate.ts, slugify.ts
├── router/
├── assets/
└── App.vue
```

متى يكون هذا منطقيًا أكثر من المسطح؟ عندما يكون لديك فرق تمتلك ميزات من البداية إلى النهاية، عندما تريد تسهيل حذف أو استخراج ميزة، أو ببساطة عندما يكبر مجلد `components/` المسطح جدًا للتنقل فيه.

## الكود المشترك مقابل كود الميزة

الخطأ الأكثر شيوعًا في المشاريع القائمة على الميزات هو ترك الأدوات المساعدة المشتركة تتراكم داخل ميزة واحدة ثم استيرادها من هناك. القاعدة صارمة:

- الكود المستخدم **لميزة واحدة فقط** يعيش داخل تلك الميزة.
- الكود المستخدم **لميزتين أو أكثر** ينتقل إلى `shared/`.

```ts
// shared/composables/useToast.ts
import { ref } from 'vue'

interface Toast {
  id: number
  message: string
  type: 'success' | 'error' | 'info'
}

const toasts = ref<Toast[]>([])

export function useToast() {
  function show(message: string, type: Toast['type'] = 'info') {
    toasts.value.push({ id: Date.now(), message, type })
  }

  function dismiss(id: number) {
    toasts.value = toasts.value.filter((t) => t.id !== id)
  }

  return { toasts, show, dismiss }
}
```

كل من `auth` و `checkout` يمكنهما استيراد `useToast` لأنه يعيش في `shared/`. لا يستورد أي منهما من الميزة الأخرى مباشرة.

## تصديرات البراميل (API العام للميزة)

كل مجلد ميزة يعرض ملف `index.ts` يحدد بالضبط ما يُسمح للعالم الخارجي باستخدامه. كل شيء آخر داخل الميزة يعتبر داخليًا.

```ts
// features/auth/index.ts
export { default as LoginForm } from './components/LoginForm.vue'
export { default as OAuthButton } from './components/OAuthButton.vue'
export { useSession } from './composables/useSession'
export { useAuthStore } from './stores/useAuthStore'
export type { AuthUser } from './types/AuthUser'

// غير مصدر: أدوات مساعدة داخلية، مكونات فرعية، استدعاءات API خام
```

الميزات الأخرى تستورد من البرميل، أبدًا من المسارات الداخلية:

```ts
// جيد — استيراد من API العام للميزة
import { useSession, type AuthUser } from '@/features/auth'

// سيئ — الوصول إلى الداخل، يكسر الحدود
import { useSession } from '@/features/auth/composables/useSession'
```

هذا ينشئ عقودًا صريحة بين الميزات. عندما تعيد هيكلة داخل `auth`، لا شيء ينكسر في `checkout` طالما بقيت تصديرات `index.ts` مستقرة.

## اصطلاحات التسمية

| النوع               | الاصطلاح               | مثال                              |
| ------------------ | ------------------------ | ------------------------------------ |
| المكونات         | PascalCase، اسم اسمي  | `ProductCard.vue`، `AppModal.vue`    |
| Composables        | camelCase، بادئة `use`  | `useCart.ts`، `useMediaQuery.ts`     |
| Pinia stores       | camelCase، `useXxxStore` | `useAuthStore.ts`، `useCartStore.ts` |
| الأنواع / الواجهات  | PascalCase               | `AuthUser.ts`، `CartItem.ts`         |
| دوال الأدوات المساعدة | camelCase، فعل          | `formatDate.ts`، `slugify.ts`        |
| مجلدات الميزات    | kebab-case               | `user-profile/`، `order-history/`    |

هذه ليست تفضيلات أسلوب عشوائية. PascalCase للمكونات يميزها عن عناصر HTML الأصلية في القوالب. بادئة `use` للـ composables تشير إلى "هذا يعيد حالة تفاعلية وتأثيرات جانبية" لأي شخص يقرأ الاستيراد. الاتساق هنا يزيل فئة كاملة من القرارات الدقيقة.

## متى تغير الهيكل

| الموقف                                             | الهيكل الموصى به                                   |
| ----------------------------------------------------- | ------------------------------------------------------- |
| تطبيق صغير، 1–2 مطورين، < 100 مكون           | مسطح (`src/components`, `src/composables`, إلخ.)        |
| تطبيق متوسط، 3–5 مطورين، ميزات موجهة بالمجال    | قائم على الميزات (`src/features/xxx`)                      |
| تطبيق كبير، فرق متعددة، نظام تصميم مشترك       | قائم على الميزات + `shared/` + النظر في مستودع أحادي         |
| تطبيقات متعددة تشارك مكونات واجهة مستخدم أو منطق أعمال | مستودع أحادي مع حزم (`packages/ui`, `packages/core`) |

الخطأ الذي ترتكبه الفرق هو القفز مباشرة إلى الهيكل الأكثر تعقيدًا قبل وجود التعقيد لتبريره. الهيكل المسطح الذي يُصان باستمرار أفضل من هيكل ميزات يُطبق بشكل غير متسق. اختر أبسط هيكل يحافظ على المجلدات قابلة للتنقل، ورحّل عندما يصبح الألم حقيقيًا.

---

انظر أيضًا: [ما هي الأنماط المضادة الشائعة في قواعد كود Vue الكبيرة؟](/ar/q/vue-anti-patterns) · [كيف تهيكل تطبيق Vue 3 ليتوسع عبر فرق متعددة؟](/ar/q/scale-vue-multiple-teams) · [كيف يعمل نظام الإضافات في Vue؟](/ar/q/plugin-system)

## المراجع

- [هيكل المشروع](https://vuejs.org/guide/scaling-up/project-structure.html) - توثيق Vue.js
- [دليل الأسلوب](https://vuejs.org/style-guide/) - توثيق Vue.js
- [Pinia](https://pinia.vuejs.org/) - توثيق Pinia
