---
order: 53
title: 'ما هي Composition API وكيف تختلف عن Options API؟'
difficulty: 'beginner'
tags: ['composition-api']
summary: 'Options API تنظم حسب نوع الخيار (data, methods, computed). Composition API تنظم حسب الاهتمام المنطقي باستخدام setup() و composables.'
---

Vue يقدم طريقتين لكتابة منطق المكون.

## Options API

[Options API](https://vuejs.org/guide/introduction.html#options-api) هي أسلوب Vue الأصلي. تُصدر كائنًا بمفاتيح محددة مسبقًا: `data` للحالة، `methods` للدوال، `computed` للقيم المشتقة، `watch` للتأثيرات الجانبية. Vue يقرأ هذه المفاتيح ويوصل كل شيء معًا خلف الكواليس.

```vue
<script>
export default {
  data() {
    return { count: 0 }
  },
  computed: {
    doubled() {
      return this.count * 2
    }
  },
  methods: {
    increment() {
      this.count++
    }
  }
}
</script>
```

<PlaygroundLink code="<script>
export default {
  data() {
    return { count: 0 }
  },
  computed: {
    doubled() {
      return this.count * 2
    }
  },
  methods: {
    increment() {
      this.count++
    }
  }
}
</script>" />

هذا يعمل جيدًا للمكونات الصغيرة. المشكلة تظهر عندما ينمو المكون: منطق لميزة واحدة (مثلاً، البحث) يتشتت عبر `data` و `computed` و `methods` و `watch`. ينتهي بك الأمر بالقفز بين الأقسام لفهم ميزة واحدة.

## Composition API

[Composition API](https://vuejs.org/guide/extras/composition-api-faq.html) (Vue 3) تتيح لك كتابة المنطق كدوال JavaScript عادية. بدلاً من التقسيم حسب نوع الخيار، تجمع الكود حسب ما يفعله.

```vue
<script setup lang="ts">
import { ref, computed } from 'vue'

const count = ref(0)
const doubled = computed(() => count.value * 2)
function increment() {
  count.value++
}
</script>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
import { ref, computed } from 'vue'
&#10;const count = ref(0)
const doubled = computed(() => count.value * 2)
function increment() {
  count.value++
}
</script>" />

الحالة التفاعلية (`ref`)، القيم المشتقة (`computed`)، والدوال تعيش معًا. عندما ينمو المكون، يمكنك استخراج المنطق المرتبط إلى [composable](/ar/q/what-is-a-composable) (دالة عادية تُعيد حالة تفاعلية) وإعادة استخدامه عبر المكونات.

## لماذا تفوز Composition API للمشاريع الحقيقية

في مكون به بحث وترقيم صفحات ومرشحات باستخدام Options API، كود كل ميزة مجزأ:

```txt
data()      → searchQuery, page, filters
computed    → filteredResults, totalPages, activeFilterCount
methods     → search(), nextPage(), toggleFilter()
watch       → searchQuery watcher, filters watcher
```

مع Composition API، كل ميزة هي كتلة مستقلة (أو composable) يمكنك قراءتها من الأعلى إلى الأسفل دون القفز. هذا هو الفرق الأساسي: **تنظيم حسب الميزة بدلاً من نوع الخيار**.

## أيهما يجب أن تتعلم؟

كلاهما. Composition API مع [`<script setup>`](/ar/q/script-setup) هو الإعداد الافتراضي الموصى به للمشاريع الجديدة. لكنك تحتاج لقراءة كود Options API لأن معظم تطبيقات Vue 2 الحالية تستخدمه، والعديد من قواعد كود Vue 3 تخلط بين الأسلوبين أثناء الترحيل.

انظر أيضًا: [ما هو script setup؟](/ar/q/script-setup) · [ما هو composable؟](/ar/q/what-is-a-composable)

## المراجع

- [Composition API FAQ](https://vuejs.org/guide/extras/composition-api-faq.html) - Vue.js docs
- [Introduction: Options API vs Composition API](https://vuejs.org/guide/introduction.html#options-api) - Vue.js docs
- [script setup](https://vuejs.org/api/sfc-script-setup.html) - Vue.js docs
