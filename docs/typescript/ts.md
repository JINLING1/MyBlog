---
title: TypeScript 核心知识点
description: TypeScript 5.x 核心知识点：type 与 interface、any 与 unknown、类型收窄、泛型、工具类型、条件类型与 infer、satisfies、声明文件和 tsconfig 常用配置。
date: 2026-10-11
tags:
  - TypeScript
comments: true

---

# TypeScript 核心知识点

## 1. TypeScript 是什么？解决了什么问题？

TypeScript 是 **JavaScript 的超集**，在 JS 的基础上加了**静态类型系统**。代码先由 `tsc`（或 esbuild、SWC 等工具）去掉类型、编译成普通 JS 再运行。

- **编译期发现错误**：拼错属性名、传错参数类型、忘了处理 `null` 等问题，写代码时就能报出来。
- **更好的编辑器支持**：自动补全、跳转定义、安全重构都依赖类型信息。
- **类型即文档**：函数签名本身就说明了参数和返回值。

**类型只存在于编译期，运行时会被完全擦除**，所以 TS 不能替代运行时的数据校验（比如接口返回值的校验）。

## 2. type 和 interface 有什么区别？

两者都能描述对象结构，大多数场景可以互换，区别主要在能力边界上。

| 对比项 | `interface` | `type` |
| --- | --- | --- |
| 描述对象 / 函数 | 可以 | 可以 |
| 联合类型、元组、原始类型别名 | 不可以 | 可以 |
| 映射类型、条件类型 | 不可以 | 可以 |
| 扩展方式 | `extends` | 交叉类型 `&` |
| 声明合并 | 可以，同名自动合并 | 不可以，同名报错 |
| 被类 `implements` | 可以 | 可以（必须是对象类型） |

```ts
// interface 同名会合并
interface User { name: string }
interface User { age: number }
// 等价于 { name: string; age: number }

// type 同名报错
type Point = { x: number }
type Point = { y: number } // Error: Duplicate identifier
```

**选用建议**：

- 描述对象结构、需要被扩展或给第三方库补充类型（声明合并） → `interface`
- 联合类型、元组、函数类型、需要类型运算 → `type`

::: tip 提示
`extends` 遇到属性冲突时会直接报错，而 `&` 会把冲突属性合并成 `never`，错误更隐蔽。扩展对象类型时优先用 `interface extends`。
:::

## 3. any、unknown、never、void 有什么区别？

| 类型 | 含义 | 能赋值给谁 | 谁能赋值给它 |
| --- | --- | --- | --- |
| `any` | 任意类型，**关闭类型检查** | 任何类型 | 任何类型 |
| `unknown` | 未知类型，**类型安全的 any** | 只能赋给 `any` / `unknown` | 任何类型 |
| `never` | 不可能存在的值 | 任何类型 | 只有 `never` |
| `void` | 函数没有有意义的返回值 | `any` / `unknown` | `undefined` |

### any 与 unknown

```ts
let a: any = 1
a.foo.bar() // 编译通过，运行时报错

let u: unknown = JSON.parse('{}')
u.foo // Error: 'u' is of type 'unknown'

if (typeof u === 'object' && u !== null && 'foo' in u) {
  u.foo // 收窄后才能使用
}
```

**`unknown` 能接收任何值，但使用前必须先收窄类型**。处理外部输入（接口返回值、`JSON.parse`、`catch` 的错误）时，用 `unknown` 代替 `any`。

### never

`never` 表示**永远不会出现的值**，常见于三种场景：

1. 函数总是抛错或死循环，返回类型为 `never`。
2. 类型收窄到没有可能时，剩下的就是 `never`。
3. 条件类型中用来过滤成员，如 `Exclude`。

最实用的是**穷尽检查**，联合类型新增成员却忘了处理时，编译器会报错：

```ts
type Shape = { kind: 'circle'; r: number } | { kind: 'square'; size: number }

function area(s: Shape): number {
  switch (s.kind) {
    case 'circle': return Math.PI * s.r ** 2
    case 'square': return s.size ** 2
    default: {
      const check: never = s // 漏掉某个 kind 时这里报错
      return check
    }
  }
}
```

### void

`void` 用于函数返回值，表示**调用方不应该使用返回值**。

```ts
type Fn = () => void
const f: Fn = () => 123 // 允许：返回值会被忽略
```

函数类型的返回值标为 `void` 时，赋给它的函数可以返回任意值，这样 `arr.forEach(x => list.push(x))` 才不会报错。

## 4. 联合类型和交叉类型有什么区别？

- **联合类型 `A | B`**：值是 A **或** B 其中之一。只能直接访问**所有成员共有**的属性。
- **交叉类型 `A & B`**：值同时满足 A **和** B，拥有两者的全部属性。

```ts
type Id = string | number

type WithTime = { createdAt: Date }
type Post = { title: string } & WithTime
// Post 同时有 title 和 createdAt
```

::: warning 注意
原始类型做交叉往往得到 `never`，比如 `string & number`。交叉类型主要用于组合对象类型。
:::

## 5. 什么是类型收窄？有哪些类型守卫？

**类型收窄**：在条件分支中，TS 根据判断条件把宽泛的类型缩小为更具体的类型。能触发收窄的表达式叫**类型守卫**。

| 方式 | 示例 | 适用场景 |
| --- | --- | --- |
| `typeof` | `typeof x === 'string'` | 原始类型 |
| `instanceof` | `err instanceof Error` | 类实例 |
| `in` | `'swim' in animal` | 判断是否有某属性 |
| 相等判断 | `x === null`、`s.kind === 'a'` | 字面量、可辨识联合 |
| 真值判断 | `if (user)` | 排除 `null` / `undefined` |
| 自定义守卫 | `x is Fish` | 复杂判断逻辑 |
| 断言函数 | `asserts x is string` | 不满足时直接抛错 |

### 可辨识联合

给每个成员加一个**字面量类型的公共字段**（如 `kind`、`type`、`status`），通过它来区分成员，是最常用也最可靠的收窄方式。上一节的 `Shape` 就是例子。

### 自定义类型守卫

返回值写成 `参数 is 类型`，函数返回 `true` 时，TS 就把参数当作该类型：

```ts
interface Fish { swim(): void }
interface Bird { fly(): void }

function isFish(pet: Fish | Bird): pet is Fish {
  return 'swim' in pet
}

declare const pet: Fish | Bird
if (isFish(pet)) pet.swim()
else pet.fly()
```

::: tip 提示
从 TS 5.5 开始，像 `arr.filter(x => x !== undefined)` 这样简单的回调能**自动推断为类型守卫**，过滤后的数组不再包含 `undefined`。
:::

### 类型断言

`value as Type` 是告诉编译器“相信我”，**不做任何运行时检查**。非空断言 `value!` 同理。能用收窄就不要用断言。

## 6. 泛型是什么？怎么加约束？

**泛型就是类型参数**：把类型当作参数传入，让函数、接口、类能复用于多种类型，同时保留类型信息。

```ts
function first<T>(arr: T[]): T | undefined {
  return arr[0]
}

const n = first([1, 2, 3])  // number | undefined
const s = first(['a', 'b']) // string | undefined
```

调用时一般不需要手写 `<T>`，**TS 会根据实参自动推断**。

### 泛型约束

用 `extends` 限制类型参数的范围：

```ts
function getLength<T extends { length: number }>(arg: T) {
  return arg.length
}

getLength('abc')  // OK
getLength([1, 2]) // OK
getLength(123)    // Error: number 没有 length
```

配合 `keyof` 约束属性名，是最常见的组合：

```ts
function getProp<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key]
}

const user = { name: 'Tom', age: 18 }
getProp(user, 'age')  // number
getProp(user, 'mail') // Error
```

### 默认类型与 const 类型参数

```ts
interface ApiResult<T = unknown> {
  code: number
  data: T
}

// TS 5.0+：const 修饰让推断结果保持字面量
function tuple<const T extends readonly unknown[]>(...args: T) {
  return args
}
const t = tuple('a', 1) // readonly ['a', 1]
```

## 7. 常用的内置工具类型有哪些？

| 工具类型 | 作用 | 示例结果 |
| --- | --- | --- |
| `Partial<T>` | 所有属性变为可选 | `{ a?: string }` |
| `Required<T>` | 所有属性变为必选 | `{ a: string }` |
| `Readonly<T>` | 所有属性变为只读 | `{ readonly a: string }` |
| `Pick<T, K>` | 挑选部分属性 | `Pick<User, 'id'>` |
| `Omit<T, K>` | 排除部分属性 | `Omit<User, 'password'>` |
| `Record<K, V>` | 构造键为 K、值为 V 的对象 | `Record<string, number>` |
| `Exclude<T, U>` | 从联合类型中排除 U | `Exclude<'a' \| 'b', 'a'>` 得 `'b'` |
| `Extract<T, U>` | 从联合类型中提取 U | `Extract<'a' \| 1, string>` 得 `'a'` |
| `NonNullable<T>` | 排除 `null` 和 `undefined` | `string` |
| `ReturnType<F>` | 函数返回值类型 | `ReturnType<typeof fn>` |
| `Parameters<F>` | 函数参数组成的元组 | `[id: number]` |
| `Awaited<T>` | 递归解开 Promise | `Awaited<Promise<string>>` 得 `string` |

```ts
interface User {
  id: number
  name: string
  password: string
}

type UserForm = Partial<Omit<User, 'id'>>
// { name?: string; password?: string }

async function fetchUser() {
  return { id: 1, name: 'Tom' }
}
type Data = Awaited<ReturnType<typeof fetchUser>>
// { id: number; name: string }
```

**`Pick` / `Omit` 作用于对象属性，`Extract` / `Exclude` 作用于联合类型的成员**，这是最容易混淆的一点。

## 8. keyof、typeof 和索引访问类型怎么用？

- **`keyof T`**：取对象类型所有键组成的联合类型。
- **`typeof x`**：在类型位置使用时，取**变量的类型**（区别于 JS 运行时的 `typeof`）。
- **`T[K]`**：索引访问，取某个属性的类型。

```ts
const config = { host: 'localhost', port: 3000 }

type Config = typeof config  // { host: string; port: number }
type Keys = keyof Config     // 'host' | 'port'
type Port = Config['port']   // number
type Values = Config[Keys]   // string | number

const list = [{ id: 1 }, { id: 2 }]
type Item = (typeof list)[number] // { id: number }
```

**`typeof` + `keyof` 能从已有的值反推类型**，避免重复定义。

## 9. 条件类型和 infer 是什么？

### 条件类型

语法类似三元表达式：`T extends U ? X : Y`。这里的 `extends` 是**判断 T 能否赋值给 U**。

```ts
type IsString<T> = T extends string ? true : false

type A = IsString<'hi'> // true
type B = IsString<1>    // false
```

### 分布式条件类型

当 `T` 是**裸类型参数**且传入联合类型时，条件类型会**对每个成员分别计算再合并**：

```ts
type ToArray<T> = T extends unknown ? T[] : never
type R1 = ToArray<string | number> // string[] | number[]

// 用 [] 包住可以阻止分发
type ToArray2<T> = [T] extends [unknown] ? T[] : never
type R2 = ToArray2<string | number> // (string | number)[]
```

内置的 `Exclude<T, U>` 就是 `T extends U ? never : T`，依靠分发逐个过滤。

### infer

`infer` 只能用在条件类型的 `extends` 子句中，表示**在匹配过程中推断出一个类型变量**：

```ts
type MyReturnType<T> = T extends (...args: any[]) => infer R ? R : never

type ElementOf<T> = T extends (infer E)[] ? E : never
type E = ElementOf<string[]> // string

type UnwrapPromise<T> = T extends Promise<infer V> ? V : T
```

`ReturnType`、`Parameters`、`Awaited` 等内置工具类型都是用 `infer` 实现的。

## 10. 映射类型和模板字面量类型是什么？

### 映射类型

用 `in keyof` 遍历已有类型的键，生成新类型。`Partial`、`Readonly` 都是映射类型：

```ts
type MyPartial<T> = { [K in keyof T]?: T[K] }

// -readonly、-? 表示移除修饰符
type Mutable<T> = { -readonly [K in keyof T]: T[K] }
```

配合 `as` 可以**重映射键名**，或把键映射为 `never` 来过滤掉：

```ts
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K]
}

type G = Getters<{ name: string }>
// { getName: () => string }
```

### 模板字面量类型

在类型层面拼接字符串，遇到联合类型会**生成所有组合**：

```ts
type Size = 'sm' | 'lg'
type Color = 'red' | 'blue'
type ClassName = `${Size}-${Color}`
// 'sm-red' | 'sm-blue' | 'lg-red' | 'lg-blue'

type EventName<T extends string> = `on${Capitalize<T>}`
type E = EventName<'click'> // 'onClick'
```

内置的字符串工具类型有 `Uppercase`、`Lowercase`、`Capitalize`、`Uncapitalize`。

## 11. enum 和 as const 对象怎么选？

`enum` 是 TS 少有的**会生成运行时代码**的语法：

```ts
enum Status { Active, Inactive }
// 编译后生成一个双向映射对象：
// Status[0] === 'Active'，Status.Active === 0
```

它存在几个问题：

- 数字枚举可以接收任意数字，类型不安全。
- 不是标准 JS 语法，Node 的类型剥离（type stripping）和 tsconfig 的 `erasableSyntaxOnly` 都不支持它。
- `const enum` 在 `isolatedModules` 下（Vite、esbuild 等工具的默认场景）有使用限制。

现在更推荐用 **`as const` 对象 + 联合类型**：

```ts
const Status = {
  Active: 'active',
  Inactive: 'inactive',
} as const

type Status = (typeof Status)[keyof typeof Status]
// 'active' | 'inactive'

function setStatus(s: Status) {}
setStatus(Status.Active) // OK
setStatus('active')      // 也可以直接传字面量
```

**`as const` 的作用**：把值推断为最窄的字面量类型，并让所有属性变为 `readonly`。

## 12. satisfies 运算符有什么用？

`satisfies`（TS 4.9+）用来**检查值是否符合某个类型，但不改变值本身推断出的类型**。

用类型注解时，变量的类型会被“拓宽”为注解的类型，丢失具体信息：

```ts
type Theme = Record<string, string | number[]>

const a: Theme = { primary: '#fff', rgb: [0, 0, 0] }
a.primary.toUpperCase() // Error: 可能是 number[]

const b = { primary: '#fff', rgb: [0, 0, 0] } satisfies Theme
b.primary.toUpperCase() // OK: 推断为 string
b.rgb.map(n => n * 2)   // OK: 推断为 number[]
```

| 写法 | 类型检查 | 变量类型 |
| --- | --- | --- |
| `const x: T = v` | 有 | `T` |
| `const x = v as T` | 几乎没有 | `T` |
| `const x = v satisfies T` | 有 | `v` 自身的推断类型 |

**配置对象、路由表、主题这类“既要校验、又要保留具体类型”的场景，用 `satisfies`**，还可以与 `as const` 连用：`{ ... } as const satisfies T`。

## 13. 声明文件和模块是怎么回事？

### 模块

现代 TS 统一使用 **ES 模块**：**文件里有顶层 `import` 或 `export`，就是一个模块**，拥有自己的作用域；否则就是全局脚本，其中的声明会污染全局。

只导入类型时使用 `import type`，编译后会被完全删除：

```ts
import type { User } from './types'
import { type User, getUser } from './api'
```

开启 `verbatimModuleSyntax` 后，**不加 `type` 的导入会原样保留**，所以纯类型导入必须写 `type`。

### 声明文件 .d.ts

`.d.ts` 只包含类型声明，不包含实现，用来给 JS 代码提供类型。类型来源有三种：

1. 库自带类型（`package.json` 的 `types` / `exports` 字段指向 `.d.ts`）。
2. 社区维护的 `@types/xxx` 包（DefinitelyTyped）。
3. 项目里自己写的 `.d.ts`。

常见写法：

```ts
// global.d.ts
// 1. 声明全局变量
declare const __APP_VERSION__: string

// 2. 给没有类型的模块或资源文件声明类型
declare module '*.svg' {
  const src: string
  export default src
}

// 3. 扩展已有模块的类型（模块增强）
declare module 'vue-router' {
  interface RouteMeta {
    title?: string
  }
}

// 4. 扩展全局类型（文件本身是模块时需要）
declare global {
  interface Window {
    __INITIAL_STATE__: unknown
  }
}
export {}
```

::: tip 提示
`namespace` 和三斜线指令（`/// <reference types="..." />`）是 ES 模块普及前的组织方式。现在基本只在声明文件中偶尔见到，比如 Vite 项目的 `/// <reference types="vite/client" />`，业务代码中不再使用。
:::

## 14. tsconfig 有哪些重要配置？

### 类型检查

| 选项 | 作用 |
| --- | --- |
| `strict` | 一键开启全部严格检查，**新项目必开** |
| `noUncheckedIndexedAccess` | 索引访问结果自动加上 `\| undefined` |
| `noImplicitOverride` | 重写父类方法必须写 `override` |
| `exactOptionalPropertyTypes` | 可选属性不能显式赋值为 `undefined` |
| `noUnusedLocals` / `noUnusedParameters` | 未使用的变量和参数报错 |

`strict` 包含的主要子项：

- **`strictNullChecks`**：`null` / `undefined` 不能赋给其他类型，最重要的一项。
- **`noImplicitAny`**：无法推断类型时报错，而不是默认为 `any`。
- **`strictFunctionTypes`**：函数参数按逆变检查。
- **`strictPropertyInitialization`**：类属性必须在构造函数中初始化。
- **`useUnknownInCatchVariables`**：`catch (e)` 中的 `e` 为 `unknown`。

### 模块与输出

| 选项 | 作用 |
| --- | --- |
| `target` | 编译输出的 JS 版本，如 `ES2022` |
| `module` | 输出的模块格式；Node 项目用 `NodeNext` |
| `moduleResolution` | 模块解析策略；打包工具项目用 `Bundler` |
| `lib` | 可用的内置类型，如 `DOM`、`ES2023` |
| `isolatedModules` | 保证每个文件能被单独编译，配合 esbuild / SWC |
| `verbatimModuleSyntax` | 导入导出原样保留，强制纯类型导入写 `type` |
| `noEmit` | 只做类型检查不输出文件，由打包工具负责编译 |
| `paths` | 路径别名，如 `"@/*": ["./src/*"]` |
| `skipLibCheck` | 跳过 `.d.ts` 的检查，加快编译 |

::: warning 注意
`paths` 只影响 TS 的类型解析，**不会改写编译产物中的路径**，打包工具（如 Vite 的 `resolve.alias`）也要配置相同的别名。另外 `baseUrl` 在 TS 6.0 中已被弃用，`paths` 直接写相对路径即可。
:::

## 15. 在 Vue 和 React 中怎么使用 TypeScript？

### Vue 3

- 使用 `<script setup lang="ts">`，类型检查用 **`vue-tsc`**（`tsc` 不认识 `.vue` 文件）。
- `defineProps`、`defineEmits` 支持纯类型声明：

```vue
<script setup lang="ts">
import { ref } from 'vue'

const props = defineProps<{ title: string; count?: number }>()

const emit = defineEmits<{
  change: [value: number]
}>()

const list = ref<string[]>([])
</script>
```

- `ref<T>()`、`reactive` 能自动推断，复杂类型再手动传泛型。
- 模板引用用 `useTemplateRef<HTMLInputElement>('input')`（Vue 3.5+）。

### React

- 组件 props 用 `interface` 或 `type` 声明，直接标注在参数上，不再推荐 `React.FC`。
- 常用类型：`React.ReactNode`（子元素）、`React.ChangeEvent<HTMLInputElement>`（事件）、`React.ComponentProps<'button'>`（复用原生元素属性）。

```tsx
interface ButtonProps extends React.ComponentProps<'button'> {
  variant?: 'primary' | 'ghost'
}

function Button({ variant = 'primary', ...rest }: ButtonProps) {
  return <button className={variant} {...rest} />
}

const [user, setUser] = useState<User | null>(null)
```

::: tip 提示
两个框架的思路相同：**尽量依赖类型推断，只在推断不出来的地方（初始值为空、联合类型、组件 props）显式标注**。
:::
