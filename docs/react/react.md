---
title: React 核心知识点
description: React 19 核心知识点：JSX 与虚拟 DOM、diff 与 key、Fiber 与并发渲染、状态批处理、Hooks 与闭包陷阱、性能优化、新特性、状态管理与路由。
date: 2026-10-07
tags:
  - React
  - Hooks
comments: true
---

# React

## 1. React 的设计理念是什么？

React 的核心思想可以概括为一个公式：**`UI = f(state)`**。组件就是一个函数，输入数据，输出 UI 描述。

- **声明式**：只描述“界面应该是什么样”，由 React 负责把描述转换成 DOM 操作。
- **组件化**：UI 拆分成独立、可复用的组件，组件之间通过 props 组合。
- **单向数据流**：数据从父组件流向子组件，子组件不能直接修改 props，状态变化路径清晰、可追踪。
- **一次学习，随处编写**：React 核心只负责描述 UI 和调度更新，渲染交给不同的渲染器（`react-dom`、React Native 等）。

**React 不是双向绑定的 MVVM 框架**，它只关心视图层，数据变化要显式调用 `setState` 触发更新。

## 2. 什么是 JSX？为什么 React 要用 JSX？

JSX 是 JavaScript 的语法扩展，**本质是创建 React 元素的语法糖**。它不能被浏览器直接执行，需要 Babel、SWC 或 esbuild 编译。

```jsx
const el = <h1 className="title">Hello</h1>

// React 17+ 的新 JSX 转换会编译成：
import { jsx as _jsx } from 'react/jsx-runtime'
const el = _jsx('h1', { className: 'title', children: 'Hello' })
```

编译结果是一个普通对象（React 元素），描述了节点类型、props 和子节点：

```javascript
{ type: 'h1', props: { className: 'title', children: 'Hello' } }
```

### 为什么用 JSX

- **结构直观**：写法接近 HTML，嵌套结构一目了然，比层层调用 `createElement` 更易读。
- **保留 JS 的全部能力**：条件、循环、变量直接用 JS 表达，不需要学习一套模板指令。
- **关注点按组件聚合**：React 认为渲染逻辑和 UI 天然耦合，与其按技术拆成模板和脚本，不如按功能拆成组件。
- **编译期检查**：语法错误、类型错误（配合 TypeScript）在编译时就能发现。

::: tip 提示
React 17 之前 JSX 编译成 `React.createElement`，所以每个文件都要 `import React`。**新的 JSX 转换由编译器自动引入 `react/jsx-runtime`，不再需要手动引入 React。** JSX 也不是必需的，只是几乎所有项目都在用。
:::

## 3. 对虚拟 DOM 的理解？它一定比直接操作 DOM 快吗？

**虚拟 DOM 是用 JS 对象描述真实 DOM 结构的一层抽象**，也就是上一节的 React 元素树。

状态变化时，React 会重新生成一棵新的元素树，与旧树对比（diff），找出最小差异，再批量更新到真实 DOM。

### 虚拟 DOM 的价值

- **声明式开发**：开发者只管描述 UI，不用手动操作 DOM，研发效率高。
- **保证性能下限**：通过 diff 和批量更新，避免无谓的重排重绘，不需要手动优化也能有不错的性能。
- **跨平台**：虚拟 DOM 只是 JS 对象，可以渲染到浏览器、原生应用、服务端字符串等不同目标。

### 一定更快吗

**不一定。** 虚拟 DOM 多了一层生成和比对的计算：

- 只改一个按钮的文字，直接操作 DOM 一定更快。
- 首次渲染大量节点时，也会比直接 `innerHTML` 慢。

虚拟 DOM 的优势不在于绝对性能，而在于**用声明式的开发方式换来“足够好”的性能**。React 官方也从未把它作为性能卖点。

## 4. React 的 diff 算法原理是什么？

传统的树比对算法复杂度是 O(n³)，React 基于三条假设把复杂度降到 **O(n)**：

1. **只比较同层节点（树层面）**：两棵树只对同一层级的节点比较。节点跨层级移动不会被识别，而是删除后重建。
2. **类型不同直接替换（组件/元素层面）**：节点 `type` 不同（如 `div` 变 `span`，或组件 A 变组件 B），直接销毁整棵子树并重建，不再深入比较。类型相同则复用节点，只更新变化的属性。
3. **同层子节点用 key 区分（列表层面）**：开发者通过 `key` 标识哪些子节点在不同渲染之间是同一个，从而复用和移动节点。

### 列表 diff 的过程

React 的 Fiber 节点之间是单向链表结构，子节点 diff 只能从左往右遍历，大致分两轮：

1. **第一轮**：按顺序逐个比较新旧节点，key 和 type 都相同就复用，遇到不能复用的就停止。
2. **第二轮**：把剩余旧节点放入以 key 为键的 Map，遍历剩余新节点去 Map 中查找。找到就复用并判断是否需要移动，找不到就新建；最后删除 Map 中没用到的旧节点。

::: tip 提示
Vue 3 的列表 diff 采用**双端比较 + 最长递增子序列**，移动节点的次数通常更少。React 受限于单向链表，采用从左到右的遍历方式。
:::

## 5. key 有什么作用？为什么不推荐用 index 作为 key？

**key 是 React 识别同层列表中“哪个元素是哪个”的唯一标识。** diff 时，key 和 type 都相同的元素会被复用，组件内部的 state 也会跟着保留。

```jsx
{todos.map(todo => <TodoItem key={todo.id} todo={todo} />)}
```

### 用 index 作 key 的问题

列表发生**插入、删除、排序**时，index 会整体错位：

- **性能问题**：本可以直接移动的节点，因为 key 对不上而被逐个更新。
- **状态错乱**：组件的内部状态（如输入框内容、勾选状态）跟着 index 走，而不是跟着数据走，导致显示错位。

**列表只做展示、不会增删排序时，用 index 没有问题。**

### 注意事项

- key 只需在**兄弟节点之间唯一**，不需要全局唯一。
- **不要用 `Math.random()` 生成 key**，每次渲染 key 都不同，所有节点都会被销毁重建。
- key 还可以用来**主动重置组件**：给组件换一个 key，React 会卸载旧组件并挂载新组件。

```jsx
// 切换用户时，表单内部状态会被完全重置
<ProfileForm key={userId} userId={userId} />
```

## 6. 对 React Fiber 的理解？它解决了什么问题？

### 解决的问题

React 15 的协调过程（Stack Reconciler）是**递归、同步、不可中断**的。组件树很大时，一次更新会长时间占用主线程，超过 16.6ms 就会掉帧，用户输入和动画都会卡顿。

**Fiber 把渲染工作拆成一个个小单元，让更新可以中断、恢复和按优先级调度。**

### Fiber 是什么

- **一种数据结构**：每个组件或 DOM 节点对应一个 Fiber 节点，通过 `child`、`sibling`、`return` 指针连接成链表树。遍历从递归改成循环，因此可以随时暂停。
- **一个工作单元**：每个 Fiber 节点保存着组件类型、props、state、Hooks 链表以及需要执行的副作用。

### 两个阶段

| 阶段 | 工作内容 | 能否中断 |
| --- | --- | --- |
| Render（协调） | 调用组件函数，diff 生成新的 Fiber 树，标记副作用 | 可以 |
| Commit（提交） | 把变更应用到真实 DOM，执行 ref 和 Effect | 不可以 |

### 关键机制

- **双缓冲**：内存中同时存在 `current` 树（当前屏幕显示）和 `workInProgress` 树（正在构建）。构建完成后直接切换指针，避免中间状态显示到页面上。
- **时间切片**：Scheduler 把工作切成约 5ms 的小片，每片执行完检查是否需要把主线程让给浏览器。
- **优先级调度**：通过 Lane 模型给更新分配优先级，用户输入等高优先级更新可以打断低优先级的渲染。

::: warning 注意
因为 Render 阶段可能被中断后重新执行，**组件函数必须是纯函数**，不能在渲染期间产生副作用（发请求、改外部变量等）。副作用要放进 Effect 或事件处理函数。
:::

## 7. 什么是并发渲染？

并发渲染（Concurrent Rendering）是 React 18 基于 Fiber 正式启用的能力：**React 可以同时准备多个版本的 UI，并且渲染过程可以被打断。**

- **可中断**：渲染低优先级更新时，如果有用户输入进来，React 会暂停当前工作，先处理输入。
- **可丢弃**：被打断的渲染结果如果已经过时，会直接丢弃，不会显示到页面上。
- **不会出现中间态**：渲染完成前，页面一直显示旧的 UI，完成后一次性提交。

并发渲染不是自动对所有更新生效的，**只有使用了并发特性的更新才会以可中断方式渲染**，例如 `startTransition`、`useDeferredValue` 和 Suspense。

```jsx
import { createRoot } from 'react-dom/client'

// React 18+ 用 createRoot 才能启用并发特性
createRoot(document.getElementById('root')).render(<App />)
```

## 8. React 的事件机制是怎样的？

React 没有把事件直接绑在每个 DOM 元素上，而是实现了一套**合成事件（SyntheticEvent）**系统。

### 核心做法

1. **事件委托**：React 17+ 在**根容器**（`createRoot` 的挂载节点）上统一监听所有支持的事件，React 16 及之前是绑在 `document` 上。
2. **合成事件**：原生事件触发后，React 包装成合成事件对象，抹平浏览器差异，接口与原生一致（`stopPropagation`、`preventDefault` 等）。
3. **模拟冒泡**：React 根据触发的目标节点，沿 Fiber 树收集路径上的事件处理函数，按捕获和冒泡的顺序依次执行。

### 与原生事件的区别

| 对比项 | 原生事件 | React 事件 |
| --- | --- | --- |
| 命名 | 全小写 `onclick` | 小驼峰 `onClick` |
| 处理函数 | 字符串 | 函数 |
| 阻止默认行为 | 可以 `return false` | 必须调用 `e.preventDefault()` |
| 绑定位置 | 元素本身 | 根容器统一委托 |

### 为什么这样设计

- **性能**：不需要给每个元素单独绑定监听器，节点增删时也不用解绑重绑。
- **跨浏览器一致**：合成事件统一了不同浏览器的行为差异。
- **支持多版本共存**：React 17 改为绑定在根容器，页面上多个 React 版本或微前端子应用的事件互不干扰。

::: tip 提示
React 16 及之前有**事件池**机制，事件回调执行完后合成事件对象会被复用，异步访问 `e.target` 会拿到 `null`。**React 17 已移除事件池**，可以放心异步访问事件对象。
:::

## 9. 哪些情况会触发组件重新渲染？渲染时做了什么？

### 触发重新渲染的情况

1. **自身 state 变化**：调用 `useState` 的 setter 或 `useReducer` 的 `dispatch`，且新值与旧值不同（用 `Object.is` 比较）。
2. **父组件重新渲染**：**默认情况下，父组件渲染时所有子组件都会重新渲染**，与 props 是否变化无关。用 `React.memo` 包裹才会对比 props。
3. **Context 变化**：组件通过 `useContext` 订阅的 Context 值变化时，无论中间组件是否被 memo，都会重新渲染。

::: warning 注意
重新渲染指的是**重新执行组件函数**，不等于更新 DOM。只有 diff 出差异，才会真正修改 DOM。
:::

### 一次更新的流程

1. **调度**：setter 创建一个更新对象，放入 Fiber 的更新队列，并按优先级交给 Scheduler 调度。
2. **Render 阶段**：从根节点开始遍历，执行需要更新的组件函数，生成新的元素，与旧 Fiber 进行 diff，标记出增删改的副作用。
3. **Commit 阶段**：
   - 把变更同步应用到真实 DOM；
   - 更新 ref，执行 `useLayoutEffect`；
   - 浏览器绘制后，异步执行 `useEffect`。

## 10. setState 是同步还是异步的？什么是批处理？

### 结论

**setState 本身是同步调用的，但状态更新是“延迟生效”的。** 调用后 React 不会立刻重新渲染，而是把更新放入队列，在当前事件处理结束后统一处理。

### 批处理（Batching）

批处理是指**把多次状态更新合并为一次渲染**。

- **React 17 及之前**：只有在 React 事件处理函数中才会批处理；在 `setTimeout`、Promise、原生事件中，每次 setState 都会立刻同步渲染。
- **React 18+（使用 `createRoot`）**：**自动批处理**，无论在哪里调用，同一轮中的更新都会合并。

```jsx
function handleClick() {
  setTimeout(() => {
    setCount(c => c + 1)
    setFlag(f => !f)
    // React 18+：只渲染一次；React 17：渲染两次
  }, 0)
}
```

如果确实需要立即同步更新 DOM，可以用 `flushSync`：

```jsx
import { flushSync } from 'react-dom'

flushSync(() => setCount(c => c + 1))
// 这里 DOM 已经更新
```

### state 是快照

**每次渲染中的 state 都是一个固定的快照。** 调用 setter 不会修改当前渲染中的变量，只会安排下一次渲染。

```jsx
const [count, setCount] = useState(0)

function handleClick() {
  setCount(count + 1)
  setCount(count + 1)
  setCount(count + 1)
  console.log(count) // 0，且最终 count 是 1
}
```

三次调用读到的 `count` 都是 0。要基于上一次的结果计算，应使用**函数式更新**：

```jsx
setCount(c => c + 1)
setCount(c => c + 1)
setCount(c => c + 1) // 最终 count 是 3
```

## 11. 函数组件和类组件有什么区别？

React 早期只有类组件能拥有状态和生命周期。Hooks 出现后，**函数组件已经能实现所有常见功能，是目前官方推荐的写法**。

| 对比项 | 类组件 | 函数组件 |
| --- | --- | --- |
| 写法 | 继承 `React.Component`，实现 `render` | 普通函数，返回 JSX |
| 状态 | `this.state` + `this.setState` | `useState` / `useReducer` |
| 副作用 | 生命周期方法 | `useEffect` 等 |
| 逻辑复用 | HOC、Render Props | 自定义 Hook |
| `this` | 需要处理 `this` 绑定 | 没有 `this` |
| 取值方式 | `this.props` 总是最新值 | 捕获当次渲染的值 |

### 生命周期与 Hooks 的对应

| 类组件生命周期 | 函数组件写法 |
| --- | --- |
| `constructor` | `useState` 初始值 |
| `componentDidMount` | `useEffect(fn, [])` |
| `componentDidUpdate` | `useEffect(fn, [deps])` |
| `componentWillUnmount` | `useEffect` 返回的清理函数 |
| `shouldComponentUpdate` | `React.memo` |
| `getDerivedStateFromProps` | 渲染期间直接计算 |
| `componentDidCatch` | 暂无 Hook，仍需类组件 |

::: tip 提示
`componentWillMount`、`componentWillReceiveProps`、`componentWillUpdate` 已被标记为 `UNSAFE_`。原因是 Fiber 的 Render 阶段可能被打断后重复执行，这些在 Render 阶段调用的方法容易产生重复的副作用。新代码不要再使用。
:::

## 12. 对 Hooks 的理解？它的实现原理和使用规则是什么？

Hooks 是 React 16.8 引入的一组函数，**让函数组件拥有状态、副作用等能力**。

### 解决的问题

- **逻辑复用困难**：类组件靠 HOC 和 Render Props 复用逻辑，容易形成“嵌套地狱”。自定义 Hook 可以直接复用有状态逻辑。
- **相关逻辑被拆散**：类组件中，订阅和取消订阅分散在不同的生命周期里。Hooks 可以按功能组织代码。
- **`this` 难以理解**：函数组件没有 `this`，避免了绑定问题。

### 实现原理

- 每个组件对应一个 Fiber 节点，**Hooks 的数据以单向链表的形式保存在 `fiber.memoizedState` 上**。
- 每调用一次 Hook，React 就沿链表前进一个节点，读取或创建对应的数据。
- **React 靠调用顺序来对应每个 Hook**，而不是靠名字。

### 使用规则

1. **只在顶层调用 Hooks**：不能在条件、循环、嵌套函数或 `return` 之后调用。
2. **只在 React 函数中调用 Hooks**：只能在函数组件或自定义 Hook 中调用。

```jsx
// 错误：条件变化会导致链表错位
if (isLogin) {
  const [name, setName] = useState('')
}
```

第一次渲染调用了 3 个 Hook，第二次因为条件不满足只调用了 2 个，后面的 Hook 就会读到错误的数据。

::: tip 提示
可以用 `eslint-plugin-react-hooks` 自动检查这两条规则。React 19 的 `use` 是例外，它可以在条件语句中调用。
:::

## 13. useState 有哪些需要注意的地方？

```jsx
const [state, setState] = useState(initialValue)
```

### 为什么返回数组

返回数组便于**解构时自由命名**，一个组件里多次使用也不会冲突。如果返回对象，每次都要写别名。

### 惰性初始化

初始值只在首次渲染使用，但传入的表达式每次渲染都会执行。计算开销大时，传入函数：

```jsx
// 每次渲染都会执行 parse
const [data] = useState(parse(raw))
// 只在首次渲染执行
const [data] = useState(() => parse(raw))
```

### 不可变更新

React 用 `Object.is` 比较新旧值，**直接修改对象或数组不会触发渲染**：

```jsx
// 错误：引用没变，不会重新渲染
user.name = 'Tom'
setUser(user)

// 正确：创建新对象
setUser({ ...user, name: 'Tom' })
setList([...list, newItem])
```

### 不要冗余存储

**能从已有 state 或 props 计算出来的值，不要再放进 state**，直接在渲染中计算即可，否则需要手动同步，容易出错。

## 14. useEffect 怎么用？依赖数组和清理函数有什么作用？

`useEffect` 用于**把组件与外部系统同步**，如发请求、订阅事件、操作非 React 管理的 DOM。

```jsx
useEffect(() => {
  const id = setInterval(tick, 1000)
  return () => clearInterval(id) // 清理函数
}, []) // 依赖数组
```

### 依赖数组

| 写法 | 执行时机 |
| --- | --- |
| 不传 | 每次渲染后都执行 |
| `[]` | 只在挂载后执行一次 |
| `[a, b]` | 挂载后执行，之后 `a` 或 `b` 变化时执行 |

依赖用 `Object.is` 比较。**Effect 中用到的所有响应式值（props、state、组件内的变量和函数）都应写进依赖。**

### 清理函数

- 下一次 Effect 执行**之前**，先执行上一次的清理函数。
- 组件卸载时执行最后一次清理。

### 请求数据时处理竞态

```jsx
useEffect(() => {
  let ignore = false
  fetchUser(id).then(data => {
    if (!ignore) setUser(data)
  })
  return () => { ignore = true }
}, [id])
```

`id` 快速变化时，旧请求的结果会被忽略，避免后返回的旧数据覆盖新数据。

::: warning 注意
开发环境的严格模式下，React 会**故意让组件“挂载 → 卸载 → 再挂载”一次**，所以 Effect 会执行两次。这是为了暴露没有正确清理的副作用，生产环境不会出现。
:::

::: tip 提示
**不是所有逻辑都需要 Effect。** 根据 props 计算数据应直接在渲染中计算；响应用户操作的逻辑应写在事件处理函数里。实际项目中请求数据更推荐用框架的数据加载能力或 TanStack Query 等库。
:::

## 15. useEffect 和 useLayoutEffect 有什么区别？

两者用法完全相同，区别在于**执行时机**：

| 对比项 | `useEffect` | `useLayoutEffect` |
| --- | --- | --- |
| 执行时机 | 浏览器绘制**之后**，异步执行 | DOM 更新后、绘制**之前**，同步执行 |
| 是否阻塞绘制 | 不阻塞 | 阻塞 |
| 适用场景 | 绝大多数副作用 | 读取布局并同步修改 DOM，避免闪烁 |

典型场景：根据元素实际尺寸计算 tooltip 位置。如果用 `useEffect`，用户会先看到错误位置，再跳到正确位置。

```jsx
useLayoutEffect(() => {
  const { height } = ref.current.getBoundingClientRect()
  setTooltipHeight(height)
}, [])
```

**优先使用 `useEffect`**，只有出现视觉闪烁时才换成 `useLayoutEffect`，因为它会阻塞页面绘制。

## 16. useRef 有什么用？如何获取 DOM 元素？

`useRef` 返回一个 `{ current }` 对象，它有两个特点：

- **在组件整个生命周期内保持同一个引用**；
- **修改 `current` 不会触发重新渲染**。

### 用途一：获取 DOM

```jsx
function Search() {
  const inputRef = useRef(null)
  return (
    <>
      <input ref={inputRef} />
      <button onClick={() => inputRef.current.focus()}>
        聚焦
      </button>
    </>
  )
}
```

### 用途二：保存不需要渲染的可变值

如定时器 ID、上一次的值、最新的回调函数等。

```jsx
const timerRef = useRef(null)
timerRef.current = setInterval(tick, 1000)
```

### 把 ref 传给子组件

**React 19 起，函数组件可以直接把 `ref` 当作普通 prop 接收**，不再需要 `forwardRef`：

```jsx
function MyInput({ ref, ...props }) {
  return <input ref={ref} {...props} />
}

<MyInput ref={inputRef} />
```

React 18 及之前需要用 `forwardRef` 包裹组件。配合 `useImperativeHandle` 可以只向父组件暴露部分方法，而不是整个 DOM 节点。

::: warning 注意
**不要在渲染期间读写 `ref.current`**，它不是响应式数据，渲染结果会变得不可预测。应在事件处理函数或 Effect 中使用。
:::

## 17. useMemo 和 useCallback 有什么区别？

两者都是**缓存**，只在依赖变化时重新计算：

- `useMemo` 缓存**计算结果**；
- `useCallback` 缓存**函数本身**。

```jsx
const sorted = useMemo(() => sortList(list), [list])

const handleClick = useCallback(() => {
  onSelect(id)
}, [onSelect, id])
```

`useCallback(fn, deps)` 等价于 `useMemo(() => fn, deps)`。

### 什么时候用

1. **计算开销明显**（如大列表过滤、排序）时用 `useMemo`。
2. **作为 props 传给 `React.memo` 组件**时，保持对象或函数引用稳定，避免子组件无效渲染。
3. **作为其他 Hook 的依赖**时，避免 Effect 每次都重新执行。

::: tip 提示
缓存本身也有开销，**不需要给每个值都加 `useMemo` / `useCallback`**。启用 React Compiler 后，编译器会自动完成这些缓存，基本不用再手写。
:::

## 18. useContext 怎么用？有什么缺点？

Context 用于**跨层级传递数据**，避免 props 一层层往下传（prop drilling）。

```jsx
const ThemeContext = createContext('light')

function App() {
  const [theme, setTheme] = useState('dark')
  return (
    // React 19 可以直接用 <ThemeContext> 作为 Provider
    <ThemeContext value={theme}>
      <Page />
    </ThemeContext>
  )
}

function Button() {
  const theme = useContext(ThemeContext)
  return <button className={theme}>按钮</button>
}
```

React 18 及之前要写成 `<ThemeContext.Provider value={theme}>`。

### 缺点与优化

- **value 变化时，所有消费该 Context 的组件都会重新渲染**，无法只订阅其中某个字段。
- 每次渲染都创建新的 value 对象，会导致消费者无意义地重新渲染。

优化方式：

1. 用 `useMemo` 缓存 value 对象；
2. 把频繁变化和很少变化的数据拆成多个 Context；
3. 把 state 和更新函数拆到两个 Context 中。

**Context 适合主题、语言、登录用户这类低频变化的全局数据**，高频变化的复杂状态建议用专门的状态管理库。

## 19. useReducer 适合什么场景？

`useReducer` 把**状态更新逻辑集中到一个 reducer 纯函数**中，组件只负责派发 action。

```jsx
function reducer(state, action) {
  switch (action.type) {
    case 'add':
      return { ...state, count: state.count + 1 }
    case 'reset':
      return { ...state, count: 0 }
    default:
      return state
  }
}

const [state, dispatch] = useReducer(reducer, { count: 0 })
dispatch({ type: 'add' })
```

### 与 useState 的选择

| 场景 | 推荐 |
| --- | --- |
| 简单、独立的值 | `useState` |
| 多个字段相互关联，一个操作同时改多个值 | `useReducer` |
| 下一个状态依赖复杂的更新逻辑 | `useReducer` |
| 需要单独测试更新逻辑 | `useReducer` |

`dispatch` 的引用始终稳定，可以放心传给子组件。`useReducer` 配合 Context，可以实现一个轻量的全局状态管理。

## 20. 什么是 Hooks 的闭包陷阱？如何解决？

### 现象

**函数组件每次渲染都会创建新的函数，这些函数通过闭包捕获的是当次渲染的 state。** 如果某个回调一直被旧闭包引用，它读到的就永远是旧值。

```jsx
function Counter() {
  const [count, setCount] = useState(0)

  useEffect(() => {
    const id = setInterval(() => {
      console.log(count) // 永远是 0
      setCount(count + 1) // 永远设置为 1
    }, 1000)
    return () => clearInterval(id)
  }, []) // 依赖为空，Effect 只执行一次

  return <p>{count}</p>
}
```

Effect 只在首次渲染执行，定时器回调捕获的是第一次渲染时的 `count`，也就是 0。

### 解决方法

1. **补全依赖**：把 `count` 加入依赖数组，每次变化时重建定时器。
2. **函数式更新**：不读取外部 state，直接基于上一次的值计算。

   ```jsx
   setCount(c => c + 1)
   ```

3. **用 useRef 保存最新值**：ref 在各次渲染间共享同一个对象。

   ```jsx
   const countRef = useRef(count)
   countRef.current = count // 每次渲染同步最新值
   // 回调里读 countRef.current
   ```

4. **用 useReducer**：`dispatch` 引用稳定，reducer 总能拿到最新 state。

::: tip 提示
不要为了“只执行一次”而故意漏写依赖。**依赖数组应如实反映 Effect 用到的值**，让 ESLint 规则帮你检查。
:::

## 21. 如何编写自定义 Hook？

自定义 Hook 是**以 `use` 开头、内部调用了其他 Hook 的函数**，用于复用有状态的逻辑。

```jsx
function useWindowWidth() {
  const [width, setWidth] = useState(window.innerWidth)

  useEffect(() => {
    const onResize = () => setWidth(window.innerWidth)
    window.addEventListener('resize', onResize)
    return () => window.removeEventListener('resize', onResize)
  }, [])

  return width
}

// 使用
const width = useWindowWidth()
```

### 要点

- **必须以 `use` 开头**，这样 React 和 ESLint 才能检查 Hooks 规则。
- **复用的是逻辑，不是状态**：每个组件调用同一个自定义 Hook，得到的都是独立的 state。
- 常见例子：`useDebounce`、`useFetch`、`useLocalStorage`、`usePrevious`。

## 22. React 组件之间如何通信？

| 关系 | 通信方式 |
| --- | --- |
| 父 → 子 | props |
| 子 → 父 | 父组件通过 props 传入回调函数，子组件调用 |
| 兄弟组件 | 状态提升到共同父组件 |
| 跨层级 | Context |
| 任意组件 | 状态管理库（Zustand、Redux Toolkit 等） |
| 父调用子的方法 | ref + `useImperativeHandle` |

### 子传父

```jsx
function Child({ onChange }) {
  return <input onChange={e => onChange(e.target.value)} />
}

function Parent() {
  const [text, setText] = useState('')
  return <Child onChange={setText} />
}
```

### 状态提升

当多个组件需要共享同一份数据时，**把 state 移到它们最近的共同父组件中**，再通过 props 分发下去。这样数据只有一个来源，组件之间始终保持同步。

### children 组合

把组件作为 `children` 传入，可以减少中间层的 props 传递：

```jsx
<Layout>
  <Sidebar user={user} />
</Layout>
```

`Layout` 不需要知道 `user`，避免了 prop drilling。

::: tip 提示
props 是只读的。子组件不能修改 props，这保证了单向数据流，数据从哪里来、在哪里改都很清楚。
:::

## 23. 受控组件和非受控组件有什么区别？

### 受控组件

**表单元素的值由 React state 控制**，通过 `value` 和 `onChange` 绑定。

```jsx
function Form() {
  const [name, setName] = useState('')
  return (
    <input value={name} onChange={e => setName(e.target.value)} />
  )
}
```

### 非受控组件

**表单元素的值由 DOM 自己保存**，需要时再通过 ref 或表单数据读取，用 `defaultValue` 设置初始值。

```jsx
function Form() {
  const inputRef = useRef(null)
  const submit = () => console.log(inputRef.current.value)
  return (
    <>
      <input ref={inputRef} defaultValue="Tom" />
      <button onClick={submit}>提交</button>
    </>
  )
}
```

### 对比

| 对比项 | 受控组件 | 非受控组件 |
| --- | --- | --- |
| 数据来源 | React state | DOM |
| 获取值 | 直接读 state | ref 或 `FormData` |
| 实时校验、格式化 | 方便 | 不方便 |
| 每次输入是否渲染 | 是 | 否 |
| 适用场景 | 需要联动、实时校验的表单 | 简单表单、文件上传 |

::: tip 提示
`<input type="file">` 的值只读，**只能是非受控组件**。React 19 的表单 Action 可以直接从 `FormData` 读值，让非受控表单的写法更简洁（见第 32 节）。大型表单常用 React Hook Form，它以非受控为主，性能更好。
:::

## 24. HOC、Render Props 和 Hooks 有什么区别？

三者都是**复用组件逻辑**的方式，代表了 React 逻辑复用的演进。

### 高阶组件（HOC）

**接收一个组件、返回一个新组件的函数**，本质是装饰器模式。

```jsx
function withLoading(Component) {
  return function Wrapped({ loading, ...props }) {
    return loading ? <Spinner /> : <Component {...props} />
  }
}
```

### Render Props

**通过一个值为函数的 prop 来决定渲染内容**。

```jsx
<Mouse render={({ x, y }) => <p>{x}, {y}</p>} />
```

### 对比

| 方式 | 缺点 |
| --- | --- |
| HOC | 多层嵌套难调试；props 来源不清晰，可能同名覆盖 |
| Render Props | 多个组合时形成回调嵌套 |
| Hooks | 无额外组件层级，数据来源清晰；需遵守 Hooks 规则 |

**新代码优先用自定义 Hook 复用逻辑。** HOC 仍适用于需要包裹 UI 的场景，例如权限控制、错误边界。

## 25. Fragment 和 Portal 分别解决什么问题？

### Fragment

组件只能返回一个根节点。**Fragment 可以把多个元素包成一组，而不会在 DOM 中添加额外节点。**

```jsx
function Columns() {
  return (
    <>
      <td>A</td>
      <td>B</td>
    </>
  )
}
```

在列表中需要 key 时，要用完整写法 `<Fragment key={id}>`。

### Portal

**Portal 把子节点渲染到父组件 DOM 层级之外的节点上**，常用于弹窗、提示框、下拉菜单，避免被父元素的 `overflow: hidden` 或 `z-index` 遮挡。

```jsx
import { createPortal } from 'react-dom'

function Modal({ children }) {
  return createPortal(
    <div className="modal">{children}</div>,
    document.body
  )
}
```

::: tip 提示
Portal 只改变 DOM 位置，**在 React 树中的位置不变**：Context 照常可用，事件也会按 React 树向上冒泡到父组件。
:::

## 26. 什么是错误边界？

错误边界是一种组件，**能捕获子组件树在渲染期间抛出的错误，并显示备用 UI**，防止整个应用白屏。

```jsx
class ErrorBoundary extends React.Component {
  state = { hasError: false }

  static getDerivedStateFromError() {
    return { hasError: true }
  }

  componentDidCatch(error, info) {
    reportError(error, info.componentStack)
  }

  render() {
    if (this.state.hasError) return <p>出错了</p>
    return this.props.children
  }
}
```

### 捕获不到的错误

- 事件处理函数中的错误（用 `try/catch`）；
- 异步代码中的错误（`setTimeout`、Promise 回调）；
- 服务端渲染中的错误；
- 错误边界组件自身的错误。

::: tip 提示
**目前错误边界仍只能用类组件实现**，没有对应的 Hook。实际项目常用 `react-error-boundary` 库，它提供了函数式的 API。
:::

## 27. React 有哪些性能优化手段？

优化的核心思路：**减少不必要的渲染，减少每次渲染的工作量，减少首屏加载的代码量。**

### 减少不必要的渲染

- **`React.memo`**：浅比较 props，props 不变时跳过渲染。

  ```jsx
  const Item = memo(function Item({ data }) {
    return <li>{data.name}</li>
  })
  ```

- **稳定引用**：配合 `useMemo` / `useCallback`，避免每次传入新的对象和函数，让 `memo` 失效。
- **状态下沉**：把 state 放到真正使用它的组件中，变化时只影响一小块子树。
- **children 提升**：把不依赖该 state 的部分作为 `children` 传入，它们不会随父组件 state 变化而重新渲染。
- **拆分 Context**：避免一个大 Context 变化导致大量组件更新。

### 减少渲染工作量

- **长列表虚拟化**：只渲染可视区域内的元素，常用 `react-window`、`@tanstack/react-virtual`。
- **缓存昂贵计算**：用 `useMemo`。
- **降低更新优先级**：用 `useTransition` / `useDeferredValue` 让耗时渲染不阻塞输入。

### 减少加载体积

- **代码分割**：`lazy` + `Suspense` 按路由或组件懒加载（见第 29 节）。
- **生产构建**：开发模式带有大量检查，体积和性能都不能代表线上。

### 定位问题

先用 **React DevTools 的 Profiler** 找到渲染慢、渲染次数多的组件，再针对性优化，不要盲目给所有组件加 `memo`。

## 28. React Compiler 是什么？

React Compiler 是 React 官方推出的**构建时编译器**（1.0 版本于 2025 年发布），**自动为组件和 Hooks 添加记忆化**，效果相当于自动加上 `React.memo`、`useMemo` 和 `useCallback`。

### 解决的问题

手动记忆化有不少痛点：

- 依赖数组容易写错或漏写；
- 代码里到处都是 `useMemo`、`useCallback`，可读性差；
- 少一处没缓存，整条链路的 `memo` 就可能失效。

编译器分析组件的数据流，**比手写更细粒度地缓存**，甚至能对条件分支后的值进行缓存。

### 使用前提

- 代码必须遵守 **React 规则**：组件是纯函数、不直接修改 props 和 state、遵守 Hooks 规则。
- 通过 Babel 插件 `babel-plugin-react-compiler` 接入，Vite、Next.js 等都有相应配置。
- 对不符合规则的组件，编译器会跳过优化，而不是报错。

::: tip 提示
启用编译器后，**新代码基本不需要手写 `useMemo` / `useCallback`**。已有的手动缓存可以保留，不会冲突。
:::

## 29. 如何用 lazy 和 Suspense 实现代码分割？

**`lazy` 让组件在首次渲染时才加载对应的代码块**，打包工具会把动态 `import()` 的模块拆成独立文件。`Suspense` 负责在加载期间显示占位内容。

```jsx
import { lazy, Suspense } from 'react'

const Settings = lazy(() => import('./Settings'))

function App() {
  return (
    <Suspense fallback={<Spinner />}>
      <Settings />
    </Suspense>
  )
}
```

### 要点

- `lazy` 要求模块**默认导出**一个组件。
- `lazy` 要在**组件外部**调用，在组件内部调用会导致每次渲染都重新加载、状态丢失。
- **最常见的拆分粒度是路由**，其次是弹窗、图表、富文本编辑器等体积大且不是首屏必需的组件。
- 加载失败的错误需要用错误边界兜底。

### Suspense 的更多用途

Suspense 不只用于代码分割。它的本质是：**子组件“还没准备好”时，显示最近的 fallback**。React 18+ 中，它还能配合数据请求（`use`、支持 Suspense 的框架和库）以及流式 SSR 使用。

## 30. React 18 带来了哪些新特性？

| 特性 | 说明 |
| --- | --- |
| `createRoot` | 新的根 API，启用并发特性（旧的 `ReactDOM.render` 在 React 19 中已移除） |
| 自动批处理 | 所有场景下的多次更新都合并为一次渲染（见第 10 节） |
| Transitions | `startTransition` / `useTransition` 把更新标记为非紧急 |
| `useDeferredValue` | 延迟更新某个值，让紧急更新先完成 |
| 流式 SSR | 配合 Suspense 分块传输 HTML，并支持选择性注水 |
| `useId` | 生成在服务端和客户端一致的唯一 ID |
| `useSyncExternalStore` | 安全订阅外部 store，供状态库使用 |
| 严格模式增强 | 开发环境模拟卸载再挂载，检查 Effect 清理 |

## 31. useTransition 和 useDeferredValue 有什么区别？

两者都是把更新标记为**低优先级**，让紧急的更新（如输入框打字）优先响应。

### useTransition

**包装的是“更新动作”**，适合能拿到 setter 的场景。

```jsx
const [isPending, startTransition] = useTransition()

function handleChange(e) {
  setInput(e.target.value) // 紧急：立即更新输入框
  startTransition(() => {
    setQuery(e.target.value) // 非紧急：可被打断
  })
}

return isPending ? <Spinner /> : <List query={query} />
```

### useDeferredValue

**包装的是“值”**，适合拿不到 setter、只拿到 props 的场景。

```jsx
function SearchResults({ query }) {
  const deferredQuery = useDeferredValue(query)
  const stale = query !== deferredQuery
  return (
    <div style={{ opacity: stale ? 0.5 : 1 }}>
      <List query={deferredQuery} />
    </div>
  )
}
```

### 对比

| 对比项 | `useTransition` | `useDeferredValue` |
| --- | --- | --- |
| 包装对象 | 状态更新函数 | 某个值 |
| 加载状态 | 返回 `isPending` | 比较新旧值自行判断 |
| 适用场景 | 能控制更新代码 | 值来自 props 或第三方 |

::: tip 提示
它们与防抖、节流不同：**不是固定延迟，而是让渲染可被打断**。设备越快，延迟越短；用户继续输入时，过时的渲染会被直接丢弃。
:::

## 32. React 19 带来了哪些新特性？

React 19 于 2024 年 12 月发布，核心围绕 **Actions（异步数据变更）** 和 **Server Components**。

### Actions

**传给 transition 的异步函数称为 Action**，React 自动管理它的 pending 状态、错误和乐观更新。`<form>` 的 `action` 属性可以直接接收函数。

### useActionState

处理表单提交的常用 Hook，返回上一次的结果、包装后的 action 和 pending 状态：

```jsx
function UpdateName() {
  const [error, submitAction, isPending] = useActionState(
    async (prevState, formData) => {
      const err = await updateName(formData.get('name'))
      return err ?? null
    },
    null
  )

  return (
    <form action={submitAction}>
      <input name="name" />
      <button disabled={isPending}>保存</button>
      {error && <p>{error}</p>}
    </form>
  )
}
```

### useOptimistic

**请求还没返回时先显示预期结果**，请求结束后自动回到真实状态：

```jsx
const [optimisticName, setOptimisticName] = useOptimistic(name)

async function submit(formData) {
  const newName = formData.get('name')
  setOptimisticName(newName) // 立即显示
  await updateName(newName) // 完成或失败后回到真实值
}
```

### use

**在渲染中读取 Promise 或 Context 的值**。读取 Promise 时组件会挂起，由最近的 Suspense 显示 fallback。与其他 Hook 不同，**`use` 可以在条件和循环中调用**。

```jsx
function Comments({ commentsPromise }) {
  const comments = use(commentsPromise)
  return comments.map(c => <p key={c.id}>{c.text}</p>)
}
```

::: warning 注意
传给 `use` 的 Promise 不能在客户端组件渲染时新建，否则每次渲染都是新 Promise。应由 Server Component、框架或缓存层创建后传入。
:::

### 其他改进

- **`useFormStatus`**（`react-dom`）：子组件直接读取所在表单的提交状态，不用层层传递。
- **`ref` 作为 prop**：函数组件无需 `forwardRef`；ref 回调可以返回清理函数。
- **`<Context>` 直接作为 Provider**。
- **文档元数据**：组件中渲染的 `<title>`、`<meta>`、`<link>` 会自动提升到 `<head>`。
- **资源加载**：支持样式表优先级、`preload` / `preinit` 等资源预加载 API。
- **移除旧 API**：`ReactDOM.render`、`hydrate`、字符串 ref、函数组件的 `propTypes` 和 `defaultProps` 等。

## 33. 什么是 React Server Components？

Server Components（RSC）是**只在服务端（或构建时）运行的组件**，在 React 19 中稳定，主要通过 Next.js App Router 等框架使用。

### 与客户端组件的区别

| 对比项 | Server Component | Client Component |
| --- | --- | --- |
| 运行环境 | 服务端 / 构建时 | 服务端预渲染 + 浏览器 |
| 代码是否发送到浏览器 | 否 | 是 |
| 能否直接访问数据库、文件 | 能 | 不能 |
| 能否用 state、Effect、事件 | 不能 | 能 |
| 声明方式 | 框架中默认 | 文件顶部写 `'use client'` |

```jsx
// Server Component：可以是 async 函数，直接查询数据
async function PostPage({ id }) {
  const post = await db.post.find(id)
  return (
    <article>
      <h1>{post.title}</h1>
      <LikeButton postId={id} /> {/* 客户端组件 */}
    </article>
  )
}
```

### 优点

- **减少 JS 体积**：服务端组件及其依赖（如 Markdown 解析库）不会打包到客户端。
- **数据就近获取**：直接在服务端读取数据，减少客户端请求瀑布。
- **安全**：密钥、数据库连接等不会暴露给浏览器。

### Server Functions

用 `'use server'` 标记的异步函数可以在客户端调用、在服务端执行，常作为表单的 Action 使用。

::: tip 提示
**RSC 不等于 SSR。** SSR 是把组件渲染成 HTML，客户端仍要下载所有组件代码进行注水；RSC 的代码永远不会发送到客户端。两者通常配合使用。
:::

## 34. React 状态管理方案如何选择？

先区分状态的类型，**不是所有状态都需要放进全局 store**：

| 状态类型 | 推荐方案 |
| --- | --- |
| 组件内部状态 | `useState` / `useReducer` |
| 低频全局状态（主题、语言、用户） | Context |
| 服务端数据（列表、详情） | TanStack Query、SWR 或框架数据层 |
| URL 状态（筛选、分页） | 路由参数、查询字符串 |
| 复杂的客户端全局状态 | Zustand、Redux Toolkit、Jotai |

### Zustand

API 极简，无需 Provider，**组件通过 selector 只订阅需要的字段**，其他字段变化不会触发渲染。

```javascript
import { create } from 'zustand'

const useStore = create(set => ({
  count: 0,
  inc: () => set(state => ({ count: state.count + 1 }))
}))

// 组件中
const count = useStore(state => state.count)
```

### Redux Toolkit

Redux 的核心思想是**单一 store、state 只读、通过纯函数 reducer 修改**，数据流为：

```text
dispatch(action) → middleware → reducer → 新 state → 订阅组件更新
```

旧版 Redux 需要手写 action type、action creator、switch reducer，样板代码多。**Redux Toolkit 是官方推荐写法**，`createSlice` 自动生成 action，并内置 Immer，可以“直接修改”state：

```javascript
const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0 },
  reducers: {
    increment: state => { state.value += 1 }
  }
})

export const { increment } = counterSlice.actions
```

组件中用 `useSelector` 读取、`useDispatch` 派发，替代了旧的 `connect` 高阶组件。异步逻辑用 `createAsyncThunk` 或 RTK Query。

### 怎么选

- **中小项目**：Context + Zustand 足够。
- **大型团队项目**：需要严格规范、时间旅行调试、中间件生态时，选 Redux Toolkit。

::: tip 提示
Redux 中间件是对 `dispatch` 的增强，签名为柯里化函数 `store => next => action => {}`，可以在 action 到达 reducer 之前处理异步、日志等逻辑。`redux-thunk` 已内置在 Redux Toolkit 中。
:::

## 35. React Router 的原理和基本用法是什么？

### 实现原理

前端路由的核心是：**URL 变化时不刷新页面，根据 URL 渲染对应组件。**

| 模式 | 原理 | 特点 |
| --- | --- | --- |
| History 模式 | `history.pushState` 改 URL，监听 `popstate` | URL 美观；刷新时需服务端把所有路径回退到 `index.html` |
| Hash 模式 | 改 `location.hash`，监听 `hashchange` | 带 `#`；无需服务端配置 |

### 基本用法（React Router v7）

```jsx
import {
  createBrowserRouter, RouterProvider, Outlet
} from 'react-router'

const router = createBrowserRouter([
  {
    path: '/',
    element: <Layout />, // 内部用 <Outlet /> 渲染子路由
    children: [
      { index: true, element: <Home /> },
      { path: 'users/:id', element: <User /> },
      { path: '*', element: <NotFound /> }
    ]
  }
])

createRoot(root).render(<RouterProvider router={router} />)
```

### 常用 API

- **导航**：`<Link to="/about">` 声明式跳转；`useNavigate()` 编程式跳转，`navigate(-1)` 后退。
- **重定向**：`<Navigate to="/login" replace />`，或在 loader 中返回 `redirect('/login')`。
- **读取参数**：`useParams()` 读路径参数；`useSearchParams()` 读写查询字符串；`useLocation()` 读当前位置和 `state`。
- **数据加载**：路由配置 `loader` 在渲染前加载数据，组件用 `useLoaderData()` 读取。

### Link 和 a 标签的区别

`<Link>` 最终也渲染成 `<a>`，但它会**阻止默认的跳转行为**，改用 History API 更新 URL，只重新渲染变化的部分，不会刷新整个页面。

::: tip 提示
React Router v7 合并了 Remix，包名统一为 `react-router`，不再需要 `react-router-dom`。v6 中的 `useHistory`、`<Switch>`、`<Redirect>` 等 v5 API 均已废弃。
:::

## 36. 对 SSR 和 Next.js 的理解？

### CSR 与 SSR

- **CSR（客户端渲染）**：服务端返回空 HTML 和 JS，浏览器下载执行 JS 后才渲染内容。首屏白屏时间长，对 SEO 不友好。
- **SSR（服务端渲染）**：服务端把组件渲染成完整 HTML 返回，浏览器先显示内容，再加载 JS 进行**注水（hydration）**，绑定事件使页面可交互。

| 对比项 | CSR | SSR |
| --- | --- | --- |
| 首屏速度 | 慢 | 快 |
| SEO | 差 | 好 |
| 服务端压力 | 小 | 大 |
| 开发复杂度 | 低 | 高（需区分运行环境） |

### React 18+ 的流式 SSR

传统 SSR 要等所有数据准备好才能返回 HTML。React 18 起支持**流式渲染**：用 Suspense 包裹慢的部分，先返回页面外壳，数据就绪后再把剩余 HTML 分块推送过来。配合**选择性注水**，用户正在交互的区域会优先注水。

### Next.js

React 官方推荐使用框架来构建新应用，**Next.js 是最主流的选择**：

- **App Router**：基于文件系统的路由，默认使用 Server Components。
- **多种渲染方式**：SSR、SSG（构建时生成静态页面）、ISR（按需增量再生成），可按页面选择。
- **内置能力**：数据获取与缓存、Server Actions、图片优化、代码分割等。

::: warning 注意
SSR 中服务端和客户端的首次渲染结果必须一致，否则会出现**注水不匹配**的报错。不要在渲染中直接读取 `window`、`Date.now()`、`Math.random()` 等两端结果不同的值，应放到 Effect 中处理。
:::

## 37. React 严格模式有什么作用？

`<StrictMode>` 是一个**只在开发环境生效**的检查工具，不渲染任何 UI，也不影响生产环境。

```jsx
createRoot(root).render(
  <StrictMode>
    <App />
  </StrictMode>
)
```

它会：

1. **重复调用组件函数和部分初始化函数**（如 `useState` 的初始化函数、`useMemo` 的计算函数），检查它们是否纯净。
2. **重复执行一次 Effect 的挂载和清理**，检查是否漏写了清理逻辑。
3. **重复执行 ref 回调**，检查 ref 的清理逻辑。
4. **警告使用已废弃的 API**。

所以开发时看到 Effect 执行两次、日志打印两次都是正常的，说明严格模式在工作。

## 38. React 和 Vue 有哪些异同？

### 相同点

- 都使用**虚拟 DOM** 和组件化开发。
- 都是**数据驱动视图**，只关注视图层，路由、状态管理交给周边生态。
- 都支持服务端渲染，并有成熟的上层框架（Next.js / Nuxt）。

### 不同点

| 对比项 | React | Vue |
| --- | --- | --- |
| 模板 | JSX，用 JS 表达一切 | 模板语法 + 指令，也支持 JSX |
| 响应式 | 不可变数据，手动调用 setter | Proxy 劫持，自动追踪依赖 |
| 更新粒度 | 组件状态变化时默认重新渲染整个子树 | 精确知道哪些组件依赖了数据，只更新它们 |
| 性能优化 | 需要 memo 或 React Compiler | 依赖追踪 + 编译期优化，多数场景自动完成 |
| 调度 | Fiber，支持可中断的并发渲染 | 同步更新，靠精确依赖减少工作量 |
| 逻辑复用 | 自定义 Hook | 组合式函数（Composables） |
| 风格 | 更灵活，偏函数式 | 约定更多，上手更快 |

**一句话总结**：React 推崇不可变数据和函数式编程，通过调度和编译器优化性能；Vue 通过响应式系统自动追踪依赖，开发体验更“开箱即用”。
