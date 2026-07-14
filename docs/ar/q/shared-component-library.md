---
order: 49
title: 'كيف تصمم مكتبة مكونات مشتركة؟'
difficulty: 'advanced'
tags: ['components', 'architecture', 'vite', 'vitest', 'slots']
summary: 'كل مكون مكتفي بذاته مع props و emits و slots ذات أنواع. تنشر كحزمة مع تصديرات قابلة للاقتطاف، تصميم عبر متغيرات CSS.'
---

مكتبة مكونات مشتركة تعطي تطبيقات متعددة (أو فرق) مجموعة متسقة من مكونات واجهة المستخدم. الهدف هو إعادة الاستخدام دون اقتران. كل مستهلك يستورد ما يحتاجه، يحصل على أمان من حيث النوع وتصميم، ويمكنه الترقية وفقًا لجدوله الخاص.

## هيكل المشروع

المكتبة تعيش في حزمتها الخاصة، إما مستودع مستقل أو مساحة عمل داخل مستودع أحادي. كل مكون هو وحدة مكتفية بذاتها مع props ذات أنواع و emits ذات أنواع و slots للمرونة:

```text
packages/ui/
├── src/
│   ├── components/
│   │   ├── Button/
│   │   │   ├── Button.vue
│   │   │   └── index.ts
│   │   ├── Input/
│   │   └── Modal/
│   ├── tokens/
│   │   └── colors.css
│   └── index.ts          ← تصديرات مسماة للاقتطاف
├── package.json
└── vite.config.ts         ← بناء وضع المكتبة
```

## مبادئ تصميم المكونات

**اكتب كل شيء.** كل مكون يجب أن يكون له props ذات أنواع و emits ذات أنواع و slots ذات أنواع. المستهلكون يحصلون على إكمال تلقائي وأخطاء وقت الترجمة:

```vue
<script setup lang="ts">
interface Props {
  variant?: 'primary' | 'secondary' | 'danger'
  size?: 'sm' | 'md' | 'lg'
  disabled?: boolean
}

withDefaults(defineProps<Props>(), {
  variant: 'primary',
  size: 'md'
})

defineEmits<{
  click: [event: MouseEvent]
}>()

defineSlots<{
  default: () => void
  icon?: () => void
}>()
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
interface Props {
  variant?: 'primary' | 'secondary' | 'danger'
  size?: 'sm' | 'md' | 'lg'
  disabled?: boolean
}
&#10;withDefaults(defineProps<Props>(), {
  variant: 'primary',
  size: 'md'
})
&#10;defineEmits<{
  click: [event: MouseEvent]
}>()
&#10;defineSlots<{
  default: () => void
  icon?: () => void
}>()
</script>" />

**استخدم slots على props للمحتوى.** زر يأخذ props `label` و `icon` محدود. زر مع slot افتراضي و slot `icon` يتيح للمستهلكين وضع أي شيء بالداخل: نص، أيقونات، شارات، ترميز معقد.

**استخدم خصائص CSS المخصصة للتصميم.** لا تقم بترميز الألوان أو التباعد. قدم رموز تصميم يمكن للمستهلكين تجاوزها:

```css
.btn {
  background: var(--ui-color-primary, #3b82f6);
  padding: var(--ui-spacing-md, 0.75rem 1.5rem);
  border-radius: var(--ui-radius, 0.375rem);
}
```

المستهلكون يتجاوزون الرموز على مستوى التطبيق دون لمس كود المكتبة.

## البناء والتوزيع

استخدم [وضع المكتبة في Vite](https://vite.dev/guide/build.html#library-mode) للبناء. صدر المكونات المسماة للاقتطاف بحيث يضمّن المستهلكون فقط ما يستوردونه:

```ts
// src/index.ts
export { default as Button } from './components/Button/Button.vue'
export { default as Input } from './components/Input/Input.vue'
export { default as Modal } from './components/Modal/Modal.vue'
```

عين `sideEffects: false` في `package.json` حتى تتمكن أدوات التجميع من إزالة المكونات غير المستخدمة.

## التوثيق

استخدم [VitePress](https://vitepress.dev/) أو [Storybook](https://storybook.js.org/) للتوثيق التفاعلي. كل مكون يجب أن يكون له أمثلة حية تظهر المتغيرات والأحجام والفتحات والحالات الحدودية. Storybook أغنى بالميزات لتطوير المكونات (اختبار بصري، فحوصات إمكانية الوصول)؛ VitePress أخف إذا كان توثيقك يغطي أيضًا أدلة الاستخدام ومراجع API.

## الإصدار والاختبار

- **Semver**: تغييرات props الجذرية هي bumps رئيسية، المكونات الجديدة هي ثانوية
- **Vitest** لاختبارات الوحدة (تصيير props، سلوك emit، محتوى slot)
- **الانحدار البصري** (Chromatic أو Percy أو لقطات شاشة Playwright) لالتقاط تغييرات الأنماط غير المقصودة

انظر أيضًا: [كيف تعلن عن props مع TypeScript؟](/ar/q/props-with-typescript) · [ما هي الفتحات؟](/ar/q/slots) · [ما هي السمات المتساقطة؟](/ar/q/fallthrough-attrs)

## المراجع

- [وضع المكتبة](https://vite.dev/guide/build.html#library-mode) - وثائق Vite
- [Storybook لـ Vue](https://storybook.js.org/docs/get-started/frameworks/vue3-vite) - وثائق Storybook
- [VitePress](https://vitepress.dev/) - وثائق VitePress
