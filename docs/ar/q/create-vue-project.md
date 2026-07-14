---
order: 5
title: 'كيف تنشئ مشروع Vue من الصفر؟'
difficulty: 'beginner'
tags: ['tooling', 'pinia', 'vite', 'vitest']
summary: 'شغّل npm create vue@latest لتهيئة مشروع مدعوم بـ Vite مع TypeScript اختياري و Router و Pinia و Vitest و ESLint.'
---

الطريقة الرسمية لبدء مشروع Vue جديد هي `create-vue`، الذي يهيئ مشروعًا مدعومًا بـ Vite مع TypeScript اختياري و Router و Pinia و Vitest و ESLint.

## استخدام create-vue

```bash
npm create vue@latest
```

الموجه التفاعلي يسأل عما تحتاجه:

```
✔ Project name: my-app
✔ Add TypeScript? Yes
✔ Add JSX Support? No
✔ Add Vue Router? Yes
✔ Add Pinia? Yes
✔ Add Vitest for Unit Testing? Yes
✔ Add an End-to-End Testing Solution? No
✔ Add ESLint for code quality? Yes
✔ Add Prettier for code formatting? Yes
```

ثم ثبت وشغّل:

```bash
cd my-app
npm install
npm run dev
```

## ما يمنحك إياه التهيئة

```
my-app/
├── index.html            ← entry HTML (Vite uses this as the entry point)
├── vite.config.ts        ← Vite + Vue plugin config
├── tsconfig.json
├── src/
│   ├── main.ts           ← creates the app, mounts it
│   ├── App.vue           ← root component
│   ├── components/
│   ├── views/            ← (if Router selected)
│   ├── stores/           ← (if Pinia selected)
│   └── router/           ← (if Router selected)
├── public/               ← static assets (copied as-is)
└── package.json
```

## نقطة الدخول

```ts
// src/main.ts
import { createApp } from 'vue'
import App from './App.vue'
import router from './router'
import { createPinia } from 'pinia'

const app = createApp(App)
app.use(router)
app.use(createPinia())
app.mount('#app')
```

`createApp` تنشئ نسخة التطبيق. الإضافات تُضاف بـ `.use()`. `.mount('#app')` ترفقها بعنصر DOM في `index.html`.

## لماذا Vite وليس Webpack

Vue CLI (القائم على Webpack) في وضع الصيانة. Vite هو أداة البناء الموصى بها لمشاريع Vue الجديدة:

|                        | Vite                               | Webpack (Vue CLI)                   |
| ---------------------- | ---------------------------------- | ----------------------------------- |
| بدء خادم التطوير     | فوري (وحدات ES أصلية)        | بطيء (يجمّع كل شيء أولاً)     |
| استبدال الوحدة الساخن | سريع (يُحدّث الوحدة المتغيرة فقط) | أبطأ (يعيد تجميع رسم بياني التبعيات) |
| أداة البناء             | Rollup (إنتاج)                | Webpack                             |
| الإعدادات                 | ضئيلة افتراضيًا                 | مطولة                             |
| الحالة                 | قيد التطوير النشط                 | وضع الصيانة                    |

## إعداد يدوي أدنى

إذا أردت فهم ما يفعله `create-vue`، إليك الحد الأدنى:

```bash
npm init -y
npm install vue
npm install -D vite @vitejs/plugin-vue
```

```ts
// vite.config.ts
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()]
})
```

```html
<!-- index.html -->
<!DOCTYPE html>
<html>
  <body>
    <div id="app"></div>
    <script type="module" src="/src/main.ts"></script>
  </body>
</html>
```

```ts
// src/main.ts
import { createApp } from 'vue'
import App from './App.vue'
createApp(App).mount('#app')
```

هذه أربعة ملفات. كل شيء آخر (`create-vue` يضيفه) هو أدوات اختيارية فوق هذا.

انظر أيضًا: [ما هو Vite؟](/ar/q/what-is-vite) · [كيف تنظّم مشروع Vue كبير؟](/ar/q/large-project-structure) · [كيف تساعد Vue DevTools في التصحيح؟](/ar/q/vue-devtools)

## المراجع

- [Quick Start](https://vuejs.org/guide/quick-start.html) - Vue.js docs
- [Getting Started](https://vite.dev/guide/) - Vite docs
- [create-vue](https://github.com/vuejs/create-vue) - GitHub
