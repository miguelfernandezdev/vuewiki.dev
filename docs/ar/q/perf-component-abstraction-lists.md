---
order: 125
title: 'لماذا يجب تجنب تجريد المكونات في القوائم الكبيرة؟'
difficulty: 'advanced'
tags: ['performance', 'components']
summary: 'كل مثيل مكون له حمل زائد (إعداد تفاعلي، vnode، دورة حياة). في القوائم الكبيرة، قم بتسطيح شجرة المكونات لتقليل المثيلات.'
---

كل مثيل مكون Vue له تكلفة: إعداد تفاعلي، إنشاء vnode، خطافات دورة الحياة، وذاكرة لوكيل المثيل. لمكون واحد هذا لا يُذكر. في قائمة من 100+ عنصر، التكلفة تتضاعف. إذا كان كل عنصر قائمة متداخلاً بعمق 5 مكونات، فهذا 500 مثيل بدلاً من 100.

## المشكلة

```vue
<!-- UserCard.vue — متداخل بعمق -->
<template>
  <Card>
    <CardHeader>
      <UserAvatar :src="user.avatar" />
    </CardHeader>
    <CardBody>
      <Text>{{ user.name }}</Text>
    </CardBody>
  </Card>
</template>
```

<PlaygroundLink code="<template>
  <Card>
    <CardHeader>
      <UserAvatar :src=&quot;user.avatar&quot; />
    </CardHeader>
    <CardBody>
      <Text>{{ user.name }}</Text>
    </CardBody>
  </Card>
</template>" />

```vue
<!-- 100 مستخدم = 500+ مثيل مكون -->
<UserCard v-for="user in users" :key="user.id" :user="user" />
```

<PlaygroundLink code="<UserCard v-for=&quot;user in users&quot; :key=&quot;user.id&quot; :user=&quot;user&quot; />" />

كل `Card` و `CardHeader` و `CardBody` و `UserAvatar` و `Text` هي مثيل مكون منفصل. اضرب في 100 عنصر قائمة وستحصل على حمل كبير في الذاكرة والتقديم.

## الإصلاح: تسطيح عناصر القائمة

استبدل مكونات الغلاف بعناصر HTML عادية في عناصر القائمة الحرجة:

```vue
<!-- UserCard.vue — مسطّح -->
<script setup lang="ts">
defineProps<{ user: { id: string; name: string; avatar: string } }>()
</script>

<template>
  <div class="card">
    <div class="card-header">
      <img :src="user.avatar" :alt="user.name" class="avatar" />
    </div>
    <div class="card-body">
      <span>{{ user.name }}</span>
    </div>
  </div>
</template>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
defineProps<{ user: { id: string; name: string; avatar: string } }>()
</script>
&#10;<template>
  <div class=&quot;card&quot;>
    <div class=&quot;card-header&quot;>
      <img :src=&quot;user.avatar&quot; :alt=&quot;user.name&quot; class=&quot;avatar&quot; />
    </div>
    <div class=&quot;card-body&quot;>
      <span>{{ user.name }}</span>
    </div>
  </div>
</template>" />

100 مستخدم الآن ينشئون 100 مثيل مكون بدلاً من 500. النتيجة المرئية متطابقة.

## التأثير بالأرقام

| حجم القائمة | مكونات لكل عنصر | إجمالي المثيلات |
| --------- | ------------------- | --------------- |
| 100       | 1 (مسطّح)            | 100             |
| 100       | 5 (متداخل)          | 500             |
| 1,000     | 1 (مسطّح)            | 1,000           |
| 1,000     | 5 (متداخل)          | 5,000           |

كل مثيل يضيف حوالي 1-2 كيلوبايت من حمل الذاكرة. عند 5,000 مثيل، هذا يعني 5-10 ميغابايت فقط لسقالات المكونات.

## متى يكون التجريد مقبولاً

ليست كل قائمة تحتاج تسطيحًا. احتفظ بتجريدات المكونات عندما:

**القائمة صغيرة** (أقل من 20-30 عنصرًا). الحمل الزائد غير ملحوظ.

**القائمة مُظللة.** إذا كنت تستخدم `vue-virtual-scroller` أو `@tanstack/vue-virtual`، فقط 10-20 عنصرًا يتم تقديمها في أي وقت. التداخل العميق في كل عنصر مقبول لأن العدد الإجمالي للمثيلات يبقى منخفضًا.

```vue
<RecycleScroller :items="items" :item-size="80">
  <template #default="{ item }">
    <!-- مقبول — فقط ~20 مثيلًا موجودة بغض النظر عن طول القائمة -->
    <ComplexItemCard :item="item" />
  </template>
</RecycleScroller>
```

<PlaygroundLink code="<RecycleScroller :items=&quot;items&quot; :item-size=&quot;80&quot;>
  <template #default=&quot;{ item }&quot;>
&#10;    <ComplexItemCard :item=&quot;item&quot; />
  </template>
</RecycleScroller>" />

**المكون لديه منطق حقيقي** (تلميحات أدوات، حالة، معالجة أحداث)، وليس مجرد تنسيق. استخراج `UserStatusBadge` الذي لديه منطق عرض شرطي وتلميح أداة يستحق الحمل الزائد.

## ما يجب تسطيحه

استبدل بعناصر عادية:

| بدلاً من                             | استخدم                        |
| -------------------------------------- | -------------------------- |
| غلاف `<Card>`                       | `<div class="card">`       |
| `<Text>` للطباعة                | `<span class="text-body">` |
| مكونات تخطيط `<Flex>` / `<Stack>` | `<div class="flex gap-2">` |
| `<Avatar>` الذي يغلف img فقط      | `<img class="avatar">`     |

احتفظ كمكونات:

| المكون           | لماذا                                          |
| ------------------- | -------------------------------------------- |
| `<UserStatusBadge>` | لديه منطق شرطي، تلميح أداة               |
| `<EditableField>`   | يدير حالة التحرير الخاصة به                |
| `<LazyImage>`       | يتعامل مع مراقب التقاطع، حالة التحميل |

## كيف تقيس

افتح Vue DevTools، وانظر إلى علامة التبويب Components. احسب عدد المثيلات الموجودة عندما يتم عرض قائمتك. إذا رأيت آلافًا، تحقق مما إذا كان تسطيح عناصر القائمة يقلل هذا العدد بشكل ملحوظ.

علامة التبويب Performance في DevTools تظهر أيضًا وقت التقديم لكل مكون. رتّب حسب الوقت الإجمالي للعثور على أغلى المكونات في قائمتك.

انظر أيضًا: [ما هو استقرار الخصائص ولماذا يهم الأداء؟](/ar/q/perf-props-stability) · [ما هو DOM الافتراضي وكيف يستخدمه Vue؟](/ar/q/virtual-dom) · [ما الفرق بين VNode مكون و VNode عنصر؟](/ar/q/component-vs-element-vnode)

## المراجع

- [آلية التقديم](https://vuejs.org/guide/extras/rendering-mechanism.html) - وثائق Vue.js
- [الأداء](https://vuejs.org/guide/best-practices/performance.html) - وثائق Vue.js
- [vue-virtual-scroller](https://github.com/Akryum/vue-virtual-scroller) - مكتبة التمرير الافتراضي
