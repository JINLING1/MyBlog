---
title: Vue 进阶知识点
description: Vue 3 进阶面试题：生命周期、组件通信与 defineModel、ref 与 reactive、watchEffect、Pinia、Vue Router 模式与导航守卫、异步组件、Teleport 及加载性能优化。
date: 2026-10-07
tags:
  - Vue
  - Reactivity
comments: true
---

# Vue 进阶知识点

本文以 **Vue 3.5+、`<script setup>`、Pinia、Vue Router 4 和 Vite** 为基准，Vue 2 和 Vuex 只做简要对比。响应式原理、computed 与 watch、v-model、key 与 diff 等基础问题见「Vue 基础」。

## 1. Vue 3 的生命周期有哪些？和 Vue 2 有什么区别？

生命周期是组件从**创建 → 挂载 → 更新 → 卸载**的过程，Vue 在每个阶段提供钩子函数。

| Vue 2（选项式） | Vue 3（组合式） | 说明 |
| --- | --- | --- |
| `beforeCreate` | `setup()` 本身 | 实例初始化 |
| `created` | `setup()` 本身 | 响应式数据已就绪，还没有 DOM |
| `beforeMount` | `onBeforeMount` | 模板已编译，即将挂载 |
| `mounted` | `onMounted` | **真实 DOM 已挂载**，可以操作 DOM |
| `beforeUpdate` | `onBeforeUpdate` | 数据已变，DOM 还没更新 |
| `updated` | `onUpdated` | 数据和 DOM 都已更新 |
| `beforeDestroy` | `onBeforeUnmount` | 即将卸载，实例仍可用 |
| `destroyed` | `onUnmounted` | 已卸载，适合清理副作用 |
| `activated` | `onActivated` | 被 `<KeepAlive>` 缓存的组件激活 |
| `deactivated` | `onDeactivated` | 被 `<KeepAlive>` 缓存的组件失活 |
| `errorCaptured` | `onErrorCaptured` | 捕获后代组件的错误 |

**主要变化：**

1. **`beforeCreate` / `created` 被 `setup` 取代**：原来写在这两个钩子里的代码，直接写在 `<script setup>` 顶层即可。
2. **销毁改名为卸载**：选项式写法中也改成了 `beforeUnmount` / `unmounted`。
3. **新增调试钩子**：`onRenderTracked`、`onRenderTriggered`，开发环境下查看哪些依赖触发了重新渲染。

```vue
<script setup>
import { onMounted, onUnmounted } from 'vue'

const onResize = () => console.log(window.innerWidth)

onMounted(() => window.addEventListener('resize', onResize))
onUnmounted(() => window.removeEventListener('resize', onResize))
</script>
```

::: warning 注意
`updated` 钩子里不要再修改状态，否则可能导致无限更新循环。
:::

## 2. 父子组件的生命周期执行顺序是怎样的？

原则是**父组件先开始、子组件先完成**：父组件要等所有子组件挂载完，自己才算挂载完。

| 阶段 | 执行顺序 |
| --- | --- |
| 挂载 | 父 `setup` → 父 `onBeforeMount` → 子 `setup` → 子 `onBeforeMount` → 子 `onMounted` → 父 `onMounted` |
| 更新 | 父 `onBeforeUpdate` → 子 `onBeforeUpdate` → 子 `onUpdated` → 父 `onUpdated` |
| 卸载 | 父 `onBeforeUnmount` → 子 `onBeforeUnmount` → 子 `onUnmounted` → 父 `onUnmounted` |

::: tip 提示
只有子组件依赖的 props 发生变化时，子组件才会跟着更新；父组件自身的状态变化不一定触发子组件更新。
:::

## 3. 异步请求应该放在哪个生命周期？

- **`setup` 顶层（相当于 `created`）**：发起请求最早，适合不依赖 DOM 的数据请求，也是 SSR 中会执行的位置。
- **`onMounted`**：需要在请求后操作 DOM（如初始化图表），或者只在客户端执行的请求。

```vue
<script setup>
import { ref, onMounted } from 'vue'

const list = ref([])

// 不依赖 DOM：直接在 setup 中请求
fetch('/api/list')
  .then(res => res.json())
  .then(data => (list.value = data))

// 依赖 DOM：在 onMounted 中执行
onMounted(() => initChart())
</script>
```

::: tip 提示
请求一般是异步的，无论放在哪里，数据返回时组件大概率已经挂载完成，两者在体验上差别不大。关键是**依赖 DOM 的操作必须放在 `onMounted` 之后**。
:::

## 4. Vue 3 组件通信有哪些方式？

| 场景 | 方式 |
| --- | --- |
| 父 → 子 | `props` |
| 子 → 父 | `emit` 自定义事件 |
| 父子双向绑定 | `v-model` / `defineModel` |
| 父访问子 | 模板 `ref` + `defineExpose` |
| 属性透传 | `$attrs` / `useAttrs` |
| 祖先 → 后代 | `provide` / `inject` |
| 任意组件、全局状态 | Pinia |
| 任意组件、事件通知 | 事件总线（`mitt` 等第三方库） |

**选择建议**：父子之间优先用 `props` + `emit`；跨多层用 `provide` / `inject`；多个无关组件共享状态用 Pinia。

::: warning 注意
Vue 3 移除了 `$on` / `$off`、`$children` 和 `$listeners`。Vue 2 中用 `new Vue()` 实现的事件总线已不可用，需要改用 `mitt` 等库。
:::

## 5. defineProps 和 defineEmits 怎么用？

两者都是**编译器宏**，只能在 `<script setup>` 中使用，不需要导入。

```vue
<!-- Child.vue -->
<script setup lang="ts">
const props = defineProps<{
  title: string
  count?: number
}>()

const emit = defineEmits<{
  change: [value: number]
}>()

const onClick = () => emit('change', (props.count ?? 0) + 1)
</script>

<template>
  <button @click="onClick">{{ title }}</button>
</template>
```

```vue
<!-- Parent.vue -->
<Child title="加一" :count="n" @change="val => (n = val)" />
```

### Vue 3.5：响应式 props 解构

Vue 3.5 起，从 `defineProps` 解构出的变量**保持响应式**，并且可以直接用 JS 默认值语法，取代了 `withDefaults`。

```typescript
const { title, count = 0 } = defineProps<{
  title: string
  count?: number
}>()
```

::: warning 注意
解构出的 prop 传给 `watch` 时要包成 getter：`watch(() => count, ...)`，直接写 `watch(count, ...)` 无法正常侦听，编译器会报错。
:::

## 6. defineModel 是什么？

`defineModel()`（Vue 3.4+）用于在子组件中**一行实现 `v-model` 双向绑定**。它返回一个 ref：读取时得到父组件传入的值，赋值时自动触发 `update:modelValue` 事件。

```vue
<!-- MyInput.vue -->
<script setup>
const model = defineModel({ type: String, default: '' })
</script>

<template>
  <input v-model="model" />
</template>
```

```vue
<!-- 父组件 -->
<MyInput v-model="keyword" />
```

**多个 `v-model`**：传入名称即可。

```vue
<script setup>
const title = defineModel('title')
const content = defineModel('content')
</script>
```

```vue
<Editor v-model:title="title" v-model:content="content" />
```

::: tip 提示
`defineModel` 只是语法糖，底层仍然是 `props` + `emit`，并没有打破单向数据流：子组件“修改”值，实际是通知父组件去改。
:::

## 7. 父组件如何访问子组件的实例？

给子组件加模板 `ref`，在父组件中获取实例。但 `<script setup>` 组件**默认是封闭的**，必须用 **`defineExpose`** 主动暴露属性和方法。

```vue
<!-- Child.vue -->
<script setup>
import { ref } from 'vue'

const count = ref(0)
const reset = () => (count.value = 0)

defineExpose({ count, reset })
</script>
```

```vue
<!-- Parent.vue -->
<script setup>
import { useTemplateRef, onMounted } from 'vue'
import Child from './Child.vue'

// Vue 3.5+：用 useTemplateRef 获取模板 ref
const childRef = useTemplateRef('child')

onMounted(() => childRef.value.reset())
</script>

<template>
  <Child ref="child" />
</template>
```

::: tip 提示
Vue 3.5 之前的写法是声明一个与 `ref` 属性同名的变量：`const child = ref(null)`，效果相同。
:::

## 8. $attrs 透传是什么？

父组件传给子组件、但子组件**没有在 `props` 或 `emits` 中声明**的属性，叫透传属性（Fallthrough Attributes），比如 `class`、`style`、`id` 和 `onClick` 等事件监听器。

- **默认行为**：子组件只有一个根元素时，透传属性会自动加到根元素上。
- **手动绑定**：用 `defineOptions({ inheritAttrs: false })` 关闭自动继承，再用 `v-bind="$attrs"` 绑定到指定元素。
- **在脚本中读取**：使用 `useAttrs()`。

```vue
<!-- BaseInput.vue：把属性透传给内部的 input，而不是外层 label -->
<script setup>
defineOptions({ inheritAttrs: false })
</script>

<template>
  <label>
    <slot />
    <input v-bind="$attrs" />
  </label>
</template>
```

**常见用途**：二次封装组件库组件时，用 `v-bind="$attrs"` 把所有属性和事件原样传给内部组件，实现跨层传递。

| 对比项 | Vue 2 | Vue 3 |
| --- | --- | --- |
| 事件监听器 | 单独放在 `$listeners` | 合并进 `$attrs` |
| `class` / `style` | 不在 `$attrs` 中 | 包含在 `$attrs` 中 |

## 9. provide 和 inject 怎么用？

`provide` / `inject` 用于**祖先组件向任意深度的后代组件传递数据**，避免逐层传递 props（Prop 逐级透传问题）。

```javascript
// 祖先组件
import { ref, provide, readonly } from 'vue'

const theme = ref('dark')
const toggleTheme = () => {
  theme.value = theme.value === 'dark' ? 'light' : 'dark'
}

// 提供只读数据和修改方法，修改逻辑集中在祖先组件
provide('theme', { theme: readonly(theme), toggleTheme })
```

```javascript
// 任意后代组件
import { inject } from 'vue'

const { theme, toggleTheme } = inject('theme')
// 第二个参数是默认值：inject('theme', defaultValue)
```

**要点：**

- **保持响应式**：提供 `ref` 或 `reactive` 对象，后代拿到的就是响应式数据；提供 `ref.value` 这样的普通值则会丢失响应式。
- **修改集中在提供方**：推荐用 `readonly` 包裹数据，同时提供修改方法，避免后代随意修改。
- **避免命名冲突**：大型项目中可以用 `Symbol` 作为注入名。

::: tip 提示
`provide` / `inject` 适合组件库内部（如 `Form` 与 `FormItem`）或局部的跨层共享。全局状态还是交给 Pinia，更便于调试和维护。
:::

## 10. ref 和 reactive 有什么区别？

| 对比项 | `ref` | `reactive` |
| --- | --- | --- |
| 支持的类型 | 任意类型 | 只能是对象、数组、`Map`、`Set` 等 |
| 访问方式 | 脚本中用 `.value`，模板中自动解包 | 直接访问属性 |
| 整体替换 | 可以：`state.value = {...}` | 不可以，重新赋值会丢失响应式 |
| 解构 | 本身不能解构 | 解构后丢失响应式，需配合 `toRefs` |
| 实现 | 包装对象，`value` 的 getter / setter；值为对象时内部调用 `reactive` | `Proxy` 代理 |

```javascript
import { ref, reactive } from 'vue'

const count = ref(0)
count.value++

const state = reactive({ list: [] })
state.list.push(1)

// 错误：替换整个对象后，原来的响应式连接断开
// state = reactive({ list: [2] })
```

**结论**：官方推荐**优先使用 `ref`**。它没有类型限制、可以整体替换，`.value` 也能清楚地提示“这是响应式数据”。

::: tip 提示
不需要深层响应式时，可以用 `shallowRef` / `shallowReactive`，只追踪第一层，减少代理开销。
:::

## 11. toRef 和 toRefs 有什么用？

`reactive` 对象**直接解构会丢失响应式**，因为解构得到的只是当时的普通值。

- **`toRefs(obj)`**：把 `reactive` 对象的**每个属性**都转成 ref，解构后仍与原对象保持连接。
- **`toRef(obj, 'key')`**：只为**单个属性**创建 ref。

```javascript
import { reactive, toRefs, toRef } from 'vue'

const state = reactive({ name: 'Vue', version: 3 })

const { name } = state          // 普通字符串，失去响应式
const { version } = toRefs(state)
version.value++                 // state.version 同步变成 4

const nameRef = toRef(state, 'name')
```

**常见场景**：组合式函数返回 `reactive` 状态时，用 `toRefs` 包一层，调用方就可以放心解构。

```javascript
function useUser() {
  const state = reactive({ name: '', age: 0 })
  return toRefs(state)
}

const { name, age } = useUser() // 仍是响应式
```

::: tip 提示
Pinia 的 store 也要用类似的 `storeToRefs` 解构，见第 14 节。
:::

## 12. watch 和 watchEffect 有什么区别？

| 对比项 | `watch` | `watchEffect` |
| --- | --- | --- |
| 依赖来源 | **显式指定**侦听源 | **自动收集**回调中用到的响应式数据 |
| 首次执行 | 默认不执行，`immediate: true` 才执行 | **立即执行一次** |
| 新值和旧值 | 能拿到 | 拿不到 |
| 适用场景 | 需要精确控制侦听目标或对比新旧值 | 多个依赖、只关心“变了就重新执行” |

```javascript
import { ref, watch, watchEffect } from 'vue'

const id = ref(1)

// watch：只侦听 id，能拿到新旧值
watch(id, (newId, oldId) => {
  console.log(`${oldId} → ${newId}`)
})

// watchEffect：用到了 id，就自动侦听 id
watchEffect(async () => {
  const res = await fetch(`/api/user/${id.value}`)
  console.log(await res.json())
})
```

### 常用选项

- **`deep`**：深度侦听。侦听 `reactive` 对象时默认就是深层的；Vue 3.5 起可传数字限制深度。
- **`once: true`**（3.4+）：只触发一次。
- **`flush`**：回调时机。默认 `'pre'`（DOM 更新前），`'post'` 在 DOM 更新后执行，可以访问更新后的 DOM。

### 清理副作用与停止侦听

```javascript
import { watch, onWatcherCleanup } from 'vue'

const stop = watch(id, newId => {
  const controller = new AbortController()
  fetch(`/api/user/${newId}`, { signal: controller.signal })
  // Vue 3.5+：下次回调执行前或侦听停止时，取消上一次请求
  onWatcherCleanup(() => controller.abort())
})

stop() // 手动停止侦听
```

::: warning 注意
`watchEffect` 只追踪**同步执行阶段**访问到的依赖，`await` 之后才读取的数据不会被追踪。
:::

## 13. Pinia 和 Vuex 有什么区别？

Pinia 是 Vue 官方推荐的状态管理库，可以看作 Vuex 5。新项目直接使用 Pinia。

| 对比项 | Vuex | Pinia |
| --- | --- | --- |
| 核心概念 | `state`、`getters`、`mutations`、`actions`、`modules` | `state`、`getters`、`actions` |
| 修改状态 | 必须通过 `commit` 提交 mutation | 直接修改，或在 action 中修改 |
| 异步 | 只能放在 action，再 commit mutation | action 中同步、异步都可以 |
| 模块化 | 单一 store + 嵌套 `modules`，需要命名空间 | 每个 store 独立，按需导入 |
| TypeScript | 支持较弱 | 类型推导完善 |
| 体积 | 较大 | 约 1.5 KB |

### 用法示例（Setup Store）

```javascript
// stores/counter.js
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

export const useCounterStore = defineStore('counter', () => {
  const count = ref(0)                          // state
  const double = computed(() => count.value * 2) // getter
  async function incrementAsync() {             // action
    await new Promise(r => setTimeout(r, 500))
    count.value++
  }
  return { count, double, incrementAsync }
})
```

::: tip 提示
Vuex 规定 mutation 必须同步，是为了让 devtools 能记录每次状态变化的快照。Pinia 去掉了 mutation，devtools 仍能追踪 action 和状态变化，写法更简洁。
:::

## 14. Pinia 使用中有哪些注意点？

### 解构要用 storeToRefs

store 本身是 `reactive` 对象，直接解构会丢失响应式。

```javascript
import { storeToRefs } from 'pinia'
import { useCounterStore } from '@/stores/counter'

const store = useCounterStore()
const { count, double } = storeToRefs(store) // state 和 getter
const { incrementAsync } = store             // action 直接解构即可
```

### 批量修改与重置

- **`store.$patch({ ... })`**：一次修改多个属性，只记录一次变更。
- **`store.$reset()`**：重置为初始状态，只有 Option Store 自带；Setup Store 需要自己实现。

### 刷新后状态丢失

Pinia 和 Vuex 的数据都**存在内存中**，刷新页面后会丢失。需要持久化时，配合 localStorage 保存，或使用 `pinia-plugin-persistedstate` 插件。

| 对比项 | Pinia / Vuex | localStorage |
| --- | --- | --- |
| 存储位置 | 内存 | 浏览器本地 |
| 响应式 | 有，修改后组件自动更新 | 没有 |
| 刷新后 | 丢失 | 保留 |
| 数据类型 | 任意 JS 值 | 只能存字符串 |

## 15. Vue Router 的 hash 模式和 history 模式有什么区别？

```javascript
import {
  createRouter,
  createWebHistory,
  createWebHashHistory
} from 'vue-router'

const router = createRouter({
  history: createWebHistory(),    // history 模式
  // history: createWebHashHistory(), // hash 模式
  routes
})
```

| 对比项 | hash 模式 | history 模式 |
| --- | --- | --- |
| URL 形式 | `example.com/#/user` | `example.com/user` |
| 原理 | 监听 `hashchange` 事件 | `history.pushState` / `replaceState` + `popstate` 事件 |
| 服务端请求 | `#` 后面的内容不会发给服务器 | 完整路径都会发给服务器 |
| 刷新页面 | 正常 | 服务器未配置时返回 **404** |
| 服务端配置 | 不需要 | 需要把所有路径回退到 `index.html` |
| SEO | 较差 | 较好 |

**history 模式的服务器配置（Nginx）：**

```text
location / {
  try_files $uri $uri/ /index.html;
}
```

::: tip 提示
Vue Router 4 不再用 `mode: 'history'` 配置，而是通过 `createWebHistory()` / `createWebHashHistory()` 指定。另有 `createMemoryHistory()`，用于 SSR 等没有浏览器地址栏的环境。
:::

## 16. 路由懒加载如何实现？

用**动态 `import()`** 定义路由组件。构建工具（Vite / Rollup）会把每个页面拆成单独的 chunk，**访问到该路由时才加载**，减小首屏体积。

```javascript
const routes = [
  { path: '/', component: () => import('@/views/Home.vue') },
  { path: '/about', component: () => import('@/views/About.vue') }
]
```

::: warning 注意
路由懒加载直接使用 `() => import()` 即可，**不要**再用 `defineAsyncComponent` 包裹路由组件。旧的 `require.ensure` 和 `resolve => require([...])` 写法是 webpack 时代的产物，已经过时。
:::

## 17. Vue Router 有哪些导航守卫？完整的导航解析流程是怎样的？

| 类型 | 守卫 | 常见用途 |
| --- | --- | --- |
| 全局 | `beforeEach` | 登录校验、权限控制 |
| 全局 | `beforeResolve` | 所有组件内守卫和异步组件解析完后执行 |
| 全局 | `afterEach` | 修改页面标题、上报埋点、关闭进度条 |
| 路由独享 | `beforeEnter` | 只对某个路由做校验 |
| 组件内 | `onBeforeRouteUpdate` | 同一组件参数变化（如 `/user/1` → `/user/2`） |
| 组件内 | `onBeforeRouteLeave` | 离开前提示保存未提交的表单 |

### 登录校验示例（Vue Router 4）

Vue Router 4 推荐**用返回值控制导航**，第三个参数 `next` 仍可使用，但不再推荐。

```javascript
router.beforeEach((to, from) => {
  const userStore = useUserStore()
  if (to.meta.requiresAuth && !userStore.token) {
    // 返回路由地址：重定向；返回 false：取消导航
    return { path: '/login', query: { redirect: to.fullPath } }
  }
  // 不返回或返回 true：放行
})
```

### 完整的导航解析流程

1. 导航被触发。
2. 在失活的组件里调用 `beforeRouteLeave`。
3. 调用全局 `beforeEach`。
4. 在复用的组件里调用 `beforeRouteUpdate`。
5. 调用路由配置里的 `beforeEnter`。
6. 解析异步路由组件。
7. 在被激活的组件里调用 `beforeRouteEnter`。
8. 调用全局 `beforeResolve`。
9. 导航被确认。
10. 调用全局 `afterEach`。
11. 触发 DOM 更新，新组件执行 `setup`、`onMounted` 等生命周期。
12. 调用 `beforeRouteEnter` 中传给 `next` 的回调，并传入创建好的组件实例。

::: tip 提示
`beforeRouteEnter` 执行时组件还没创建，**访问不到组件实例**，也没有组合式 API 版本。在 `<script setup>` 中一般用全局守卫或 `beforeEnter` 代替。
:::

## 18. $route 和 $router 有什么区别？params 和 query 有什么区别？

### route 和 router

- **`route`**（`useRoute()` / `$route`）：**当前路由信息**对象，只读，包含 `path`、`params`、`query`、`hash`、`name`、`meta`、`fullPath`、`matched` 等。
- **`router`**（`useRouter()` / `$router`）：**路由实例**，提供 `push`、`replace`、`back`、`go` 等跳转方法，以及 `addRoute`、守卫注册等能力。

```javascript
import { useRoute, useRouter } from 'vue-router'

const route = useRoute()
const router = useRouter()

console.log(route.params.id)
router.push({ name: 'user', params: { id: 1 } })
```

### params 和 query

| 对比项 | params | query |
| --- | --- | --- |
| 路由定义 | 需要在 `path` 中声明，如 `/user/:id` | 不需要声明 |
| URL 形式 | `/user/1` | `/user?id=1` |
| 跳转写法 | 配合 `name` 使用 | `path` 或 `name` 都可以 |
| 刷新后 | 保留（参数就在路径中） | 保留 |
| 适用场景 | 资源标识，如详情页 ID | 可选参数，如搜索、分页、筛选 |

::: warning 注意
Vue Router 4.1.4 起，**没有在 `path` 中声明的 params 会被直接忽略**，不能再用 params 偷偷传递隐藏数据。需要隐式传参时，可以用 `history.state`（见「Vue 基础」第 5 节）、Pinia 或 query。
:::

### 监听路由参数变化

同一组件的参数变化时（如 `/user/1` → `/user/2`），组件会被复用而不会重新创建，需要主动侦听：

```javascript
watch(
  () => route.params.id,
  id => fetchUser(id)
)
```

## 19. 异步组件和 Suspense 怎么用？

### 异步组件

`defineAsyncComponent` 让组件**在需要渲染时才加载**，常用于弹窗、图表、富文本编辑器等体积大、非首屏的组件。

```javascript
import { defineAsyncComponent } from 'vue'

// 简写
const Chart = defineAsyncComponent(() => import('./Chart.vue'))

// 完整配置
const Editor = defineAsyncComponent({
  loader: () => import('./Editor.vue'),
  loadingComponent: LoadingSpinner, // 加载中显示
  errorComponent: LoadError,        // 加载失败显示
  delay: 200,                       // 200ms 后才显示 loading，避免闪烁
  timeout: 5000                     // 超时则显示错误组件
})
```

### Suspense

`<Suspense>` 用于**统一处理组件树中的异步依赖**：等待内部所有异步组件和**带顶层 `await` 的 `<script setup>`** 组件都就绪后再显示内容，期间显示 `#fallback` 插槽。

```vue
<template>
  <Suspense>
    <Dashboard />
    <template #fallback>
      <div>加载中...</div>
    </template>
  </Suspense>
</template>
```

```vue
<!-- Dashboard.vue：顶层 await 会让组件成为异步依赖 -->
<script setup>
const res = await fetch('/api/dashboard')
const data = await res.json()
</script>
```

::: warning 注意
`<Suspense>` 目前仍是**实验性功能**，API 将来可能变化。它本身不处理错误，需要配合 `onErrorCaptured` 捕获异步组件抛出的错误。
:::

## 20. Teleport 是什么？

`<Teleport>` 可以把组件的一部分模板**渲染到 DOM 中的其他位置**，但它在逻辑上仍属于当前组件：能正常访问组件的状态，props 和事件也照常工作。

**典型场景**：模态框、全局提示、下拉菜单。这些元素如果写在深层组件里，容易受到父元素 `overflow: hidden`、`z-index` 或 `transform` 的影响而显示异常。

```vue
<script setup>
import { ref } from 'vue'

const open = ref(false)
</script>

<template>
  <button @click="open = true">打开弹窗</button>

  <Teleport to="body">
    <div v-if="open" class="modal">
      <p>弹窗内容</p>
      <button @click="open = false">关闭</button>
    </div>
  </Teleport>
</template>
```

**常用属性：**

- **`to`**：目标容器，CSS 选择器或 DOM 元素，如 `"body"`、`"#modals"`。
- **`disabled`**：为 `true` 时不传送，原地渲染。可用于移动端和桌面端的不同布局。
- **`defer`**（3.5+）：延迟到当前渲染周期结束后再挂载，目标容器可以是同一模板中后面才渲染的元素。

## 21. Vue 3.5 有哪些值得关注的新特性？

| 特性 | 作用 |
| --- | --- |
| 响应式 props 解构 | `const { count = 0 } = defineProps()`，解构后保持响应式（见第 5 节） |
| `useTemplateRef()` | 用字符串获取模板 ref，支持动态 ref（见第 7 节） |
| `useId()` | 生成在 SSR 和客户端一致的唯一 ID，用于表单 `id` 与 `label` 关联 |
| `onWatcherCleanup()` | 在侦听回调中注册清理函数（见第 12 节） |
| `<Teleport defer>` | 延迟传送（见第 20 节） |
| 异步组件懒激活 | SSR 中 `hydrateOnVisible()` 等策略，组件进入视口才激活 |
| 响应式系统重构 | 内存占用降低约 56%，大型数组操作更快 |

```vue
<script setup>
import { useId } from 'vue'

const id = useId()
</script>

<template>
  <label :for="id">邮箱</label>
  <input :id="id" type="email" />
</template>
```

## 22. 如何优化 Vue 应用的加载性能？

这里关注**资源加载和构建层面**；`v-show`、`v-memo`、虚拟列表等渲染层面的优化见「Vue 基础」。

### 按需加载

- **路由懒加载**：每个页面单独打包（见第 16 节）。
- **异步组件**：弹窗、图表等非首屏组件用 `defineAsyncComponent` 延迟加载（见第 19 节）。
- **组件库按需导入**：使用 `unplugin-vue-components` 自动按需引入 Element Plus、Ant Design Vue 等组件，避免全量打包。

### 构建优化（Vite）

- **Tree Shaking**：使用 ES Module 写法，只导入用到的函数，例如用 `lodash-es` 代替 `lodash`。
- **拆分代码块**：通过 `build.rollupOptions.output.manualChunks` 把体积大、变化少的依赖（如 `vue`、图表库）单独打包，利用浏览器长期缓存。
- **分析产物体积**：用 `rollup-plugin-visualizer` 找出过大的依赖。
- **压缩**：服务器开启 gzip 或 Brotli 压缩。

```javascript
// vite.config.js
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          vue: ['vue', 'vue-router', 'pinia'],
          echarts: ['echarts']
        }
      }
    }
  }
})
```

### 资源与体验

- **图片优化**：使用 WebP / AVIF 格式，非首屏图片懒加载。
- **CDN**：静态资源部署到 CDN，缩短传输距离。
- **骨架屏**：数据加载期间显示页面轮廓，降低用户感知的等待时间。
- **SSR / SSG**：对首屏速度和 SEO 要求高的页面，使用 Nuxt 服务端渲染或静态生成（见「Vue 基础」第 26 节）。
