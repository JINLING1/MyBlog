---
title: Vue 基础
description: Vue 基础面试题：响应式原理与依赖收集、computed 与 watch、v-if 与 v-show、keep-alive、nextTick、v-model、key 与 diff 算法、自定义指令、组合式函数、性能优化和 SSR。
date: 2026-10-13
tags:
  - Vue
comments: true

---

# Vue 基础

## 1. 响应式原理：数据变化如何驱动视图更新

Vue 的响应式分三步：**拦截数据 → 收集依赖 → 派发更新**。Vue 2 和 Vue 3 的区别在于“怎么拦截”和“依赖存在哪里”。

### Vue 2：Object.defineProperty + Watcher

1. **数据劫持**：组件实例创建时，Vue 会**递归遍历 `data` 及其嵌套对象**，用 **`Object.defineProperty`** 为每个属性添加 getter / setter。数组则通过重写 7 个原型方法来拦截（见第 10 节）。
2. **依赖收集**：渲染 watcher 执行渲染函数时，**读取数据会触发 getter**，getter 把当前 watcher 加入该属性的 Dep 中。
3. **派发更新**：修改数据时触发 **setter**，setter 调用 `dep.notify()`，通知 Dep 里的所有 watcher 执行 `update()`。`update()` 把更新任务推入异步队列，在 `nextTick` 中批量执行，最终重新渲染组件。

> - **渲染 watcher**：每个组件实例对应一个，负责该组件的渲染。
> - **Dep（依赖收集器）**：每个属性内部都有一个，用来存放依赖它的 watcher。

### Vue 3：Proxy + Effect

1. **数据代理**：组件实例创建时，Vue 3 用 **`Proxy`** 代理整个对象，配合 **`Reflect`** 操作属性，拦截 `get`、`set`、`deleteProperty` 等操作。代理是**惰性的**：访问到嵌套对象时才为它创建代理，不像 Vue 2 那样在初始化时递归遍历。数组也不需要重写方法，`Proxy` 能直接拦截下标和 `length` 的修改。
2. **依赖收集**：渲染 effect 执行渲染函数时，**读取数据会触发 `get` 拦截器**，`get` 调用 **`track`** 把当前 effect 加入该属性的 Dep 中。
3. **派发更新**：修改数据时触发 **`set` 拦截器**，`set` 调用 **`trigger`**，通知 Dep 里的所有 effect 重新执行。渲染更新同样会被推入异步队列，在 `nextTick` 中批量执行。

> - **effect** 相当于 Vue 2 的 watcher，负责依赖收集和更新。
> - 依赖关系存放在全局的 **`targetMap`** 中，结构为 `WeakMap<对象, Map<属性, Dep>>`。

effect 按用途分为三类：

| 类型 | 用途 |
| --- | --- |
| 渲染 effect | 每个组件一个，负责渲染 |
| 计算 effect | `computed` 使用 |
| 用户 effect | `watch` 使用 |

## 2. Vue 3 为什么用 Proxy 替代 Object.defineProperty？

`Object.defineProperty` 有两个主要缺陷：

1. **初始化性能差**：Vue 2 在初始化时必须**递归遍历**所有属性，数据量大时开销明显。
2. **只能劫持已存在的属性**：以下操作都检测不到：
   - 给对象**新增或删除属性**（`obj.newKey = 1`、`delete obj.key`）
   - 通过**下标修改数组**（`arr[0] = 1`）
   - 修改**数组长度**（`arr.length = 0`）

   Vue 2 虽然重写了 `push`、`pop` 等 7 个数组方法，但下标和长度的修改仍然检测不到，只能改用 `Vue.set` 或 `splice`。

Vue 3 改用 `Proxy` 后，这两个问题都解决了：

1. **惰性代理**：代理整个对象，访问到嵌套对象时才创建代理，不必在初始化时递归遍历。
2. **拦截任意操作**：新增、删除属性，修改数组下标和长度，都能被监听到。

## 3. computed 和 watch 的区别

### computed（计算属性）

- **用途**：根据已有数据计算出一个新值。
- **有缓存**：只有依赖的响应式数据变化时才重新计算，依赖不变时直接复用上次结果。计算发生在“被读取时”。
- **不支持异步**：值必须同步返回。如果写成 `async`，得到的是 Promise 而不是计算结果。

**适用场景**：由其他数据推导出来的值，比如总价、过滤后的列表。

### watch（侦听器）

- **用途**：监听某个数据的变化，并在变化时执行操作。
- **无缓存、无返回值**：只要被监听的数据变化，回调就会执行。回调接收新值和旧值两个参数。
- **支持异步**：可以在回调中发请求、读写本地存储或执行其他副作用。
- **常用选项**：`immediate` 表示创建时立即执行一次回调；`deep` 表示深度监听对象或数组内部的变化。

**适用场景**：数据变化后需要执行动作，比如搜索时发请求、自动保存草稿。

### 对比

| 对比项 | computed | watch |
| --- | --- | --- |
| 作用 | 计算出新值 | 数据变化后执行操作 |
| 缓存 | 有 | 无 |
| 异步 | 不支持 | 支持 |
| 返回值 | 有 | 无 |

## 4. slot 插槽是什么？有什么作用？

slot（插槽）是 Vue 的**内容分发机制**。子组件用 `<slot>` 作为占位出口，**插入什么内容、怎么显示由父组件决定**。

插槽分三类：

- **默认插槽**：不指定 `name`，一个组件通常只有一个。
- **具名插槽**：带 `name` 属性，一个组件可以有多个。
- **作用域插槽**：默认插槽或具名插槽的变体。子组件渲染时**把内部数据传给父组件，父组件根据这些数据决定如何渲染**。

## 5. 如何保存页面状态？

保存页面状态（即组件状态）分两种情况：组件**会被卸载**，或组件**不会被卸载**。

### 情况一：组件会被卸载

#### 方法 1：存入 localStorage / sessionStorage

在组件卸载前的钩子里（Vue 2 的 `beforeDestroy`、Vue 3 的 `beforeUnmount`、React 的 `componentWillUnmount`），用 `JSON.stringify()` 把组件状态存进 Storage，重新进入时再读出来。

- **优点**：兼容性好，不需要额外的库，简单快捷，能满足大部分需求。
- **缺点**：经过 JSON 序列化后，`Date`、`RegExp` 会丢失类型，`undefined`、函数、`Symbol` 会丢失，循环引用会直接报错。

#### 方法 2：路由传参

跳转路由时携带参数来传递状态，常用两种方式：

- **`query` 传参**：如 `this.$router.push({ query: { page: 2 } })`。参数显示在 URL 中，刷新不丢失，目标组件通过 `$route.query` 读取。
- **`state` 隐式传参**（Vue Router 4）：如 `this.$router.push({ state: { scrollTop: 500 } })`。参数保存在浏览器原生的 `history.state` 中，不出现在 URL 里，刷新不丢失，还能传递 `Date` 等复杂对象（不经过 JSON 序列化）。目标组件通过 `history.state` 读取。

- **优点**：简单快捷，不占用 localStorage / sessionStorage；可以传递 `Date`、`RegExp` 等特殊对象。
- **缺点**：如果 A 组件能跳转到多个组件，每个跳转处都要写传参逻辑，维护成本较高。

### 情况二：组件不会被卸载

#### 方法：使用 keep-alive 缓存组件

用 `<keep-alive>` 包裹的组件在切换时不会被销毁，状态会被保留，同时会触发 `activated` 和 `deactivated` 两个生命周期钩子（详见第 7 节）。

```vue
<!-- cachedViews：需要缓存的组件名数组 -->
<keep-alive :include="cachedViews">
  <router-view></router-view>
</keep-alive>
```

也可以在路由配置里用 `meta` 标记哪些页面需要缓存，再据此生成 `cachedViews`：

```javascript
// router.js
{
  path: '/',
  name: 'xxx',
  component: () => import('../src/views/xxx.vue'),
  meta: {
    keepAlive: true // 需要被缓存
  }
}
```

## 6. v-if 和 v-show 的区别

| 对比项 | `v-if`（条件渲染） | `v-show`（样式显隐） |
| --- | --- | --- |
| 渲染方式 | 惰性渲染：编译为三元表达式，条件为假时不生成真实 DOM | 全量渲染：无论条件真假都生成 DOM，并一直保留在页面中 |
| 切换方式 | 动态增删 DOM 节点 | 只修改内联样式 `display` |
| 子组件生命周期 | 切换时**完整销毁并重建** | **不触发** |
| 性能开销 | **切换开销高** | **初始渲染开销高** |
| 适用场景 | 条件**很少改变**、权限控制 | **频繁切换**显隐 |

## 7. keep-alive 是什么？怎么用？

### 作用与缓存内容

- **作用**：包裹动态组件 `<component :is="...">` 或路由视图 `<router-view>`，在组件切换时保留状态，避免重复创建和销毁的开销。
- **缓存内容**：缓存的是**组件实例**（包括响应式状态、VNode 和已渲染的真实 DOM 引用）。切走时 DOM 只是从页面移除并暂存，并没有真正销毁。

### 常用属性

- **`include` / `exclude`**：字符串、正则或数组，匹配组件的 `name` 决定是否缓存，`exclude` 优先级更高。
- **`max`**：数字，最多缓存的实例数。超出上限时采用 **LRU（最近最少使用）策略**，销毁最久未访问的实例。

### 原理与生命周期

- **原理**：`<keep-alive>` 本身是**抽象组件**，不渲染真实 DOM。切回已缓存的组件时，直接复用缓存的实例和 DOM 插入页面，跳过重新创建。
- **生命周期**：
  - 首次进入：`created` → `mounted` → `activated`
  - 切走：触发 **`deactivated`**，不会触发卸载
  - 再次切回：只触发 **`activated`**

### 代码示例（Vue 3 路由缓存）

```vue
<template>
  <router-view v-slot="{ Component }">
    <!-- 最多缓存 5 个组件，只缓存名为 Home 和 List 的组件 -->
    <keep-alive :include="['Home', 'List']" :max="5">
      <component :is="Component" />
    </keep-alive>
  </router-view>
</template>
```

::: warning 注意
1. 组件必须显式声明 `name`，`include` 才能生效。
2. `<keep-alive>` 必须直接包裹动态组件 `<component>`。所以要通过 `<router-view>` 的作用域插槽（`v-slot`）拿到当前路由对应的组件（`Component`），再交给 `<keep-alive>` 内的 `<component :is="Component" />` 渲染和缓存。
:::

## 8. nextTick 的作用与原理

### 为什么需要 nextTick

Vue **异步批量更新 DOM**。数据连续修改多次时，Vue 不会每次都立刻重新渲染，而是把同一事件循环（Tick）内的所有变更放进一个异步更新队列并去重，等本轮同步代码执行完，再统一做一次虚拟 DOM 比对和真实 DOM 更新，避免重复渲染。

因此修改数据后立刻读取 DOM，拿到的还是旧内容。

### 作用

`nextTick` 用于在**下一次 DOM 更新结束后**执行回调，即把本来要立刻执行的代码推迟到 DOM 更新之后。**修改了响应式数据，并且紧接着需要读取更新后的 DOM** 时，就要使用 `nextTick`。

### 原理

- **本质**：利用 JS 事件循环中微任务队列“先进先出”的特性。修改数据时，Vue 先向微任务队列推入“批量更新 DOM”的任务；随后调用 `nextTick`，回调被推入同一个队列的后面。按先进先出的顺序，回调一定在 DOM 更新之后执行。
- **Vue 3 实现**：直接基于原生微任务 `Promise.resolve().then()`，并返回一个 `Promise`，因此可以用 `await nextTick()`。

### 代码示例（Vue 3）

```vue
<template>
  <div class="demo-box">
    <!-- ref="msgRef" 绑定真实 DOM；{{ message }} 渲染响应式文本 -->
    <div ref="msgRef" class="content">{{ message }}</div>
    <button @click="updateMessage">更新文本</button>
  </div>
</template>

<script setup>
import { ref, nextTick } from 'vue'

const message = ref('初始短文本')
const msgRef = ref(null)

const updateMessage = async () => {
  // 1. 修改数据（数据立即变化，但真实 DOM 尚未更新）
  message.value = '修改后的超长多行文本内容！'
  // 输出：'初始短文本'
  console.log('更新前 DOM 文本：', msgRef.value.textContent)

  // 2. 等待本轮 DOM 异步更新完成
  await nextTick()

  // 3. 拿到更新后的 DOM
  // 输出：'修改后的超长多行文本内容！'
  console.log('更新后 DOM 文本：', msgRef.value.textContent)
}
</script>
```

::: tip 提示
页面**首次渲染完成后**的 DOM 操作，直接放在 `onMounted`（或 `mounted`）里即可；`nextTick` 主要用于**数据变化后**等待 DOM 刷新。
:::

## 9. 给响应式对象添加新属性，视图会更新吗？

### Vue 3：会自动更新

直接赋值 `obj.b = 'obj.b'`，数据变了，页面也会**自动更新**。

**原因**：Vue 3 用 **`Proxy`** 代理**整个对象**，能直接拦截属性的新增和删除，因此也不再需要 `$set`（Vue 3 已移除该方法）。

### Vue 2：数据变了，视图不更新

直接赋值 `this.obj.b = 'obj.b'`，控制台能看到新属性，但页面**不会更新**。

**原因**：Vue 2 用 **`Object.defineProperty`**，只能在初始化时逐个劫持**已存在**的属性，监听不到之后新增的属性。

**解决办法**：

1. **`this.$set(this.obj, 'b', 'obj.b')`**：把新属性变成响应式并触发更新。
2. **替换整个对象**（适合一次新增多个属性）：`this.obj = { ...this.obj, b: 'obj.b' }`，通过给 `obj` 重新赋值触发更新。

## 10. Vue 2 如何监听数组变化？

### 重写了哪 7 个方法

Vue 2 只重写了会**直接修改原数组**的 7 个方法：`push`、`pop`、`shift`、`unshift`、`splice`、`sort`、`reverse`。

像 `filter`、`slice` 这类返回新数组的方法，用新数组替换旧数组即可触发更新。

### 实现方式

出于性能考虑，Vue 2 没有逐个劫持数组下标，而是做了一层**原型拦截**：

1. 新建一个继承自 `Array.prototype` 的中间对象，把这 7 个方法重写后挂在上面。
2. 让响应式数组的原型指向这个中间对象。
3. 调用这些方法时，依次执行：**先执行原生方法修改数组 → 如果有新增元素，把新元素也变成响应式 → 调用 `ob.dep.notify()` 通知视图更新**。

### Vue 3 的变化

Vue 3 不再重写数组方法。它用 **`Proxy`** 代理整个数组，无论是下标修改（`arr[0] = 1`）、修改长度，还是调用任何数组方法，都能被直接拦截并自动更新页面。

## 11. Vue 单页应用与多页应用的区别

**核心概念**

- **SPA（单页应用）：** 只有一个主 HTML 页面，所有功能模块拆分为组件。页面跳转通过前端路由（`hash` 或 `history` 模式）动态切换组件，只做**局部更新**，不重新加载整个页面。
- **MPA（多页应用）：** 由多个独立的完整 HTML 页面组成。每次跳转都会向服务器请求新的 HTML，触发**整页刷新**并重新加载公共资源。

**核心区别对比**

| 对比维度 | SPA（单页应用） | MPA（多页应用） |
| --- | --- | --- |
| 页面切换与体验 | 前端路由局部切换，**无白屏、切换极快**，易实现平滑过渡动画 | 整页刷新重新请求资源，**切换较慢**，弱网下易白屏闪烁 |
| 首屏加载速度 | **较慢**（需先加载核心框架与首屏 JS 后才能渲染，需做路由懒加载等优化） | **较快**（单页体积小，浏览器直接解析服务端返回的 HTML） |
| SEO（搜索引擎优化） | **不友好**（内容靠 JS 动态生成，爬虫难抓取；需借助 **SSR 服务端渲染**如 Nuxt 解决） | **天生友好**（每个页面都有独立完整的 HTML 内容与 Meta 标签） |
| 数据传递与状态 | 内存共享全局状态（如 **Pinia / Vuex**、路由传参），跨页通信极方便 | 页面刷新内存清空，必须依赖 **URL 参数、Cookie、LocalStorage** 或后端接口 |
| 适用场景 | 强交互、重体验的中后台管理系统、Web App | 注重 SEO 流量与内容展示的官网、资讯门户、电商首页 |

## 12. Vue template 到 render 的过程

Vue 的模板编译在打包构建时完成，核心流程为：**`template`（模板字符串）→ `AST`（抽象语法树）→ `render` 函数**，共分三步：

1. **解析（`parse`）：** 把 `template` 模板字符串解析成 **AST（抽象语法树）**——也就是用纯 JS 对象来描述整个页面的标签结构、属性和指令。
2. **优化（`transform`）：** 遍历 AST，找出静态内容和动态内容并做性能优化（**Vue 3 性能提升的核心**）：
   - **静态提升：** 把不会变的纯静态节点提到 `render` 函数外面，避免每次重渲染都重复创建。
   - **动态标记：** 给会变的动态节点打上标签，后续更新时直接精准比对动态部分，跳过所有静态节点。（注：Vue 2 仅能做到跳过整棵静态子树）
3. **生成（`generate`）：** 遍历优化后的 AST，拼接成 JS 代码字符串，通过 `new Function` 生成最终的 **`render` 函数**（运行时执行它就能生成虚拟 DOM）。

## 13. 子组件可以直接改变父组件的数据吗？

**不可以。**

Vue 遵循**单向数据流**原则，数据只能由父组件通过 `props` 向下传递给子组件。如果子组件直接修改 `prop`，Vue 会在控制台报警告，且修改会在父组件下次更新时被覆盖；哪怕传的是对象或数组（虽然能直接改内部属性且不报错），也会破坏数据流向，导致多个子组件同时篡改数据时极难排查 Bug。

**正确做法是“子组件通知，父组件自己改”：** 最标准的是子组件通过 **`emit`** 触发自定义事件通知父组件修改（或者直接使用 **`v-model` / `defineModel()`** 语法糖，底层也是 `props` + `emit`）；如果是跨层级共享数据，则通过 **Pinia** 或 **`provide / inject`** 统一管理修改。

## 14. Vue 是如何收集依赖的？

**发布-订阅模式：**

在“组件渲染、计算属性（`computed`）或侦听器（`watch`）”执行时，只要**读取**了某个响应式数据，Vue 就会把**当前正在执行的渲染函数（或回调）**记录到该数据的依赖列表中；等以后数据被**修改**时，再遍历该列表通知它们重新执行。

- **Vue 3 的实现：** 基于 ES6 的 **`Proxy`**。组件渲染前，Vue 会用全局变量记录当前正在执行的副作用函数（`effect`）；渲染过程中读取属性会触发 `Proxy` 的 **`get` 拦截器**，调用 **`track()`** 将该函数存入该属性的依赖集合中；修改属性触发 **`set` 拦截器**时，调用 **`trigger()`** 取出集合中的所有函数重新执行。
- **Vue 2 的实现：** 基于 **`Object.defineProperty`**。初始化时为每个属性创建一个 **`Dep`** 实例用于管理依赖；组件挂载渲染时实例化渲染 **`Watcher`** 并挂载到全局 `Dep.target` 上；渲染读取属性触发 **`getter`** 时，将 `Dep.target` 添加到该属性的 `Dep` 列表中；修改数据触发 **`setter`** 时，调用 `dep.notify()` 通知所有 `Watcher` 更新视图。

## 15. 对 React 和 Vue 的理解，它们的异同

**相同点：** 两者均专注视图层核心库（路由与状态管理交给周边生态），采用**组件化开发、单向数据流、Virtual DOM** 驱动渲染，现代工程均基于 **Vite** 构建，且都拥有成熟的跨端（React Native / Uni-app）与全栈 SSR 方案（Next.js / Nuxt）。

**核心不同点：**

- **视图语法不同：** Vue 默认采用贴近 HTML 的**模板语法**与内置指令（支持 `v-model` 双向绑定语法糖），上手直观；React 推崇 **JSX**（All in JS），直接用原生 JavaScript 表达视图，复杂动态逻辑更灵活。
- **响应式与更新机制不同：** Vue 采用**可变数据**，基于 **`Proxy`** 自动精确追踪依赖，配合编译期优化（如 PatchFlags 靶向更新）能精准更新变化节点；React 推崇**不可变数据**，状态变更后默认自顶向下重新渲染组件子树，需配合 `React.memo` 或 React Compiler 避免无效重渲染。
- **组件执行与逻辑复用机制不同：** 两者现均通过 `useXxx` 函数（Vue 组合式函数 vs React Custom Hooks）复用逻辑，但 Vue 的 `setup` 仅在组件初始化时执行**一次**；而 React 函数组件每次状态更新都会**重新执行整个函数体**，因此 React Hooks 必须严格遵守顶层调用规则并手动管理闭包依赖。

## 16. Vue 3 相比 Vue 2 有哪些主要变化？

| 方面 | Vue 2 | Vue 3 |
| --- | --- | --- |
| 响应式 | `Object.defineProperty` | `Proxy`，支持 `Map` / `Set` |
| 代码组织 | Options API | Composition API（Options API 仍可用） |
| 模板编译 | 只标记整棵静态子树 | 静态提升 + PatchFlags 靶向更新 |
| 根节点 | 只能有一个 | 支持多根节点（Fragment） |
| 内置组件 | 无 | 新增 `Teleport`、`Suspense` |
| TypeScript | 需借助装饰器 | 源码用 TS 重写，类型推导完善 |
| 体积 | 全量引入 | 按需导入，支持 Tree Shaking |
| 全局 API | `new Vue()`、`Vue.use()` | `createApp()`，配置挂在应用实例上 |

同时移除了一些 API：`$on` / `$off`（事件总线）、`$children`、`$set` / `$delete`、过滤器 `filters`、`$listeners`（并入 `$attrs`）。

::: tip 提示
Vue 2 已于 2023 年底停止维护，新项目直接使用 Vue 3 + Vite。
:::

## 17. Composition API 和 Options API 有什么区别？

**Options API** 按选项（`data`、`methods`、`computed`、`watch`）组织代码；**Composition API** 按**逻辑功能**组织代码，同一功能的状态、方法和侦听写在一起。

| 对比项 | Options API | Composition API |
| --- | --- | --- |
| 代码组织 | 按选项类型拆分，同一功能分散在各处 | 按功能聚合，便于阅读和抽离 |
| 逻辑复用 | mixin，来源不清、易命名冲突 | 组合式函数（`useXxx`） |
| `this` | 依赖 `this` 访问实例 | 不依赖 `this` |
| TypeScript | 类型推导较弱 | 普通变量和函数，推导完善 |
| 打包体积 | 属性名无法压缩 | 变量名可被压缩，利于 Tree Shaking |

```vue
<script setup>
import { ref, computed } from 'vue'

// 同一功能的状态、计算属性和方法写在一起
const count = ref(0)
const double = computed(() => count.value * 2)
const increment = () => count.value++
</script>
```

**结论**：小型组件两者皆可；**逻辑复杂、需要复用或使用 TS 时优先选 Composition API**。`ref`、`reactive`、`watchEffect` 等具体用法见「Vue 进阶知识点」。

## 18. v-model 的原理是什么？

`v-model` 是**语法糖**，本质是“绑定值 + 监听事件”。

### 用在原生表单元素上

```vue
<input v-model="text" />
<!-- 等价于 -->
<input :value="text" @input="text = $event.target.value" />
```

不同元素绑定的属性和事件不同：文本框用 `value` + `input`，复选框和单选框用 `checked` + `change`，`select` 用 `value` + `change`。

### 用在组件上（Vue 3）

```vue
<MyInput v-model="text" />
<!-- 等价于 -->
<MyInput
  :modelValue="text"
  @update:modelValue="val => (text = val)"
/>
```

子组件接收 `modelValue` prop，修改时触发 `update:modelValue` 事件。Vue 3.4+ 可以直接用 **`defineModel()`** 简化，详见「Vue 进阶知识点」。

| 对比项 | Vue 2 | Vue 3 |
| --- | --- | --- |
| 默认 prop / 事件 | `value` / `input` | `modelValue` / `update:modelValue` |
| 多个双向绑定 | 用 `.sync` 修饰符 | `v-model:title="title"`，可写多个 |
| 自定义修饰符 | 不支持 | 支持，如 `v-model.capitalize` |

## 19. v-if 和 v-for 哪个优先级更高？

- **Vue 2**：`v-for` 优先级更高。两者写在同一元素上时，每次渲染都会**先遍历整个列表再逐项判断**，浪费性能。
- **Vue 3**：`v-if` 优先级更高。此时 `v-if` 拿不到 `v-for` 的循环变量，直接报错。

所以**无论哪个版本，都不要把两者写在同一个元素上**。

- **按条件过滤列表项**：用 `computed` 先过滤，再遍历结果。
- **整体控制列表是否显示**：把 `v-if` 移到外层元素或 `<template>` 上。

```vue
<script setup>
import { computed } from 'vue'

const props = defineProps({ users: Array })
const activeUsers = computed(() => props.users.filter(u => u.isActive))
</script>

<template>
  <ul>
    <li v-for="user in activeUsers" :key="user.id">{{ user.name }}</li>
  </ul>
</template>
```

## 20. key 的作用是什么？为什么不建议用 index 作为 key？

`key` 是 VNode 的**唯一标识**，diff 时用来判断新旧节点是不是“同一个节点”（类型相同且 `key` 相同），从而决定**复用、移动还是重建**。

### 两个作用

1. **在 `v-for` 中高效更新列表**：没有 `key` 时，Vue 采用“就地复用”策略，按位置逐个打补丁。有了 `key`，Vue 能根据 `key` 找到对应的旧节点，只移动 DOM 而不是全部重新修改。
2. **强制替换元素**：`key` 变化时，Vue 会销毁旧元素并创建新元素。常用于切换时重置组件状态，或配合 `<Transition>` 触发过渡动画。

```vue
<!-- userId 变化时，组件会被完整重建，内部状态全部重置 -->
<UserProfile :key="userId" :id="userId" />
```

### 为什么不建议用 index

用 `index` 作 `key`，列表**插入、删除或排序**后，同一个数据项的 `key` 会变化，导致：

- **性能浪费**：本可移动复用的节点，变成逐个修改内容。
- **状态错乱**：如果列表项包含输入框或有内部状态的子组件，状态会“错位”到别的数据项上。

::: tip 提示
只有列表是**纯静态展示、不会增删和排序**时，用 `index` 作 `key` 才没有问题。一般应使用数据的唯一 ID。
:::

## 21. 虚拟 DOM 是什么？为什么需要它？

虚拟 DOM（Virtual DOM）就是**用普通 JS 对象描述真实 DOM 结构**。`render` 函数执行后返回的就是一棵虚拟 DOM 树（VNode 树）。

```javascript
// <div class="box"><span>hi</span></div> 对应的 VNode（简化）
const vnode = {
  type: 'div',
  props: { class: 'box' },
  children: [{ type: 'span', children: 'hi' }]
}
```

数据变化时，Vue 生成新的 VNode 树，与旧树做 **diff** 比较，找出差异后**只把变化的部分更新到真实 DOM**。

### 为什么需要虚拟 DOM

1. **保证性能下限**：开发者不必手动优化 DOM 操作，框架会合并多次修改、只做必要的更新，在大多数场景下性能“足够好”。
2. **声明式开发**：开发者只描述“状态对应什么样的视图”，不用关心如何操作 DOM。
3. **跨平台**：VNode 只是 JS 对象，配合不同的渲染器可以渲染到浏览器、服务端（SSR）、小程序、Canvas 等平台。

::: warning 注意
虚拟 DOM **并不一定比直接操作 DOM 快**。它多了生成 VNode 和 diff 的开销，首次渲染大量节点时会比直接 `innerHTML` 慢；精心手写的 DOM 操作也总能更快。它的价值在于**用可接受的性能换取开发效率和可维护性**。
:::

## 22. Vue 的 diff 算法是怎样的？

### 基本策略

diff 只做**同层比较**，不跨层级移动节点，把传统树 diff 的 O(n³) 复杂度降到 **O(n)**：

1. **比较节点本身**：类型或 `key` 不同，直接销毁旧节点、创建新节点。
2. **同一节点则打补丁**（`patch`）：更新属性、事件、文本等。
3. **比较子节点**：一方有子节点一方没有，直接新增或删除；双方都有子节点，进入核心的子节点 diff。

### Vue 2：双端比较

用**四个指针**分别指向新旧子节点列表的头和尾，依次尝试四种比较：旧头-新头、旧尾-新尾、旧头-新尾、旧尾-新头。都没命中时，再用 `key` 在旧列表中查找可复用的节点。

### Vue 3：快速 diff

1. **预处理**：先从头部、再从尾部，跳过相同的前缀和后缀节点。
2. **处理剩余节点**：只剩新增或只剩删除时，直接挂载或卸载。
3. **处理乱序部分**：建立 `key → 新索引` 的映射，找出可复用的旧节点；再求**最长递增子序列**，这部分节点不需要移动，只移动其余节点，使 DOM 移动次数最少。

::: tip 提示
Vue 3 还结合编译期的 PatchFlags 和 Block Tree，更新时**只比较动态节点**，跳过静态内容，这是它比 Vue 2 更快的关键。
:::

## 23. 如何编写自定义指令？

当需要**直接操作 DOM** 并且要在多处复用时，可以封装成自定义指令，例如自动聚焦、权限控制、图片懒加载。

### 生命周期钩子（Vue 3）

`created`、`beforeMount`、`mounted`、`beforeUpdate`、`updated`、`beforeUnmount`、`unmounted`。与组件钩子同名，每个钩子接收 `el`（绑定的元素）和 `binding`（包含 `value`、`arg`、`modifiers` 等）。

```vue
<script setup>
// 在 <script setup> 中，以 v 开头的驼峰变量可直接作为指令使用
const vFocus = {
  mounted: el => el.focus()
}
</script>

<template>
  <input v-focus />
</template>
```

全局注册：

```javascript
// 按钮级权限控制：没有权限时移除元素
app.directive('permission', {
  mounted(el, binding) {
    if (!userPermissions.includes(binding.value)) {
      el.remove()
    }
  }
})
```

::: warning 注意
Vue 2 的指令钩子名称不同：`bind`、`inserted`、`update`、`componentUpdated`、`unbind`。
:::

## 24. mixin 和组合式函数有什么区别？

两者都用来**复用组件逻辑**。mixin 是 Vue 2 的方案，组合式函数（Composables）是 Vue 3 推荐的方案。

mixin 把选项**合并**进组件：同名的 `data` 和方法以组件自身为准，生命周期钩子则合并成数组，**mixin 的钩子先于组件的钩子执行**。

### mixin 的问题

1. **来源不清**：组件用了多个 mixin 时，看不出某个属性来自哪里。
2. **命名冲突**：多个 mixin 之间、mixin 与组件之间可能互相覆盖。
3. **隐式依赖**：mixin 可能依赖组件里的某个属性，修改时容易出错。

### 组合式函数

```javascript
// useMouse.js
import { ref, onMounted, onUnmounted } from 'vue'

export function useMouse() {
  const x = ref(0)
  const y = ref(0)
  const update = e => {
    x.value = e.pageX
    y.value = e.pageY
  }
  onMounted(() => window.addEventListener('mousemove', update))
  onUnmounted(() => window.removeEventListener('mousemove', update))
  return { x, y }
}
```

```javascript
// 组件中使用：来源清晰，还可以重命名避免冲突
const { x: mouseX, y: mouseY } = useMouse()
```

| 对比项 | mixin | 组合式函数 |
| --- | --- | --- |
| 数据来源 | 不清晰 | 显式导入和解构，一目了然 |
| 命名冲突 | 容易冲突 | 解构时可重命名 |
| 传参 | 不支持 | 普通函数，可以传参 |
| TypeScript | 支持差 | 支持好 |

## 25. Vue 项目有哪些常见的性能优化手段？

这里关注**组件和渲染层面**；路由懒加载、异步组件、打包等加载层面的优化见「Vue 进阶知识点」。

### 减少不必要的渲染

- **合理选择 `v-if` / `v-show`**：频繁切换用 `v-show`，很少切换用 `v-if`（见第 6 节）。
- **列表使用唯一 `key`**，不把 `v-if` 和 `v-for` 写在同一元素上。
- **用 `computed` 缓存计算结果**，避免在模板中调用复杂方法。
- **`<KeepAlive>` 缓存组件**，避免反复创建和销毁（见第 7 节）。
- **`v-once`**：只渲染一次的静态内容；**`v-memo`**：依赖不变时跳过整块子树的更新。

### 减少响应式开销

- 大型只读数据（如图表数据、长列表）用 **`shallowRef`** 或 **`markRaw`**，避免深层代理。
- 拆分组件：让频繁变化的状态只影响一个小组件，而不是整个大组件重新渲染。

### 处理大量数据和资源

- **虚拟列表**：长列表只渲染可视区域内的节点，如 `vue-virtual-scroller`。
- **图片懒加载**：使用原生 `loading="lazy"` 或 `IntersectionObserver`。
- **防抖和节流**：处理输入、滚动、窗口缩放等高频事件。

### 及时清理副作用

组件卸载时，在 `onUnmounted` 中清除定时器、取消全局事件监听和未完成的请求，防止内存泄漏。

```javascript
const timer = setInterval(refresh, 2000)
onUnmounted(() => clearInterval(timer))
```

## 26. 对 SSR 的理解

SSR（Server-Side Rendering，服务端渲染）是在**服务端把组件渲染成完整的 HTML 字符串**直接返回给浏览器，浏览器拿到后立即显示内容；随后客户端加载 JS，进行**激活（Hydration）**：给已有的 HTML 绑定事件、接管交互，使其变成可交互的 SPA。

**优点：**

- **SEO 友好**：爬虫直接拿到完整内容。
- **首屏更快**：不必等 JS 下载执行完才看到内容，白屏时间短。

**缺点：**

- **开发限制多**：服务端只执行 `setup`（以及 `beforeCreate` / `created`），**`onMounted` 等挂载相关钩子不会执行**；不能直接访问 `window`、`document` 等浏览器 API。
- **服务器压力大**：每个请求都要在服务端渲染，需要 Node.js 运行环境，部署和缓存更复杂。
- **激活不匹配**：服务端与客户端渲染结果不一致（如使用了随机数、当前时间）会导致 Hydration mismatch 警告。

**实践选择：**

- 需要 SSR 时，直接使用框架 **Nuxt**，不必手动搭建。
- 内容不常变化的站点（博客、文档），可以用 **SSG（静态站点生成）**：在构建时预渲染出 HTML，兼具 SEO 和部署简单的优点，例如 VitePress。
