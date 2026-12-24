---
title: Node.js 基础知识
description: Node.js 核心知识点：事件循环各阶段、nextTick 与 setImmediate、CommonJS 与 ESM、Stream 与 Buffer、Express/Koa 中间件、错误处理、多线程与多进程，以及新版内置功能。
date: 2026-10-12
order: 1
tags:
  - Node.js
comments: true

---

# Node.js 基础知识

## 1. Node.js 是什么？适合做什么？

Node.js 是**基于 V8 引擎的 JavaScript 运行时**，让 JS 能脱离浏览器运行，读写文件、访问网络、操作数据库。

它由两部分组成：

- **V8**：负责解析和执行 JS 代码。
- **libuv**：C 语言写的跨平台库，提供**事件循环**和**线程池**，负责文件、网络、定时器等异步 I/O。

Node 的核心特点是**单线程 + 事件驱动 + 非阻塞 I/O**：JS 代码只在一个主线程上执行，遇到 I/O 时交给系统或线程池处理，完成后通过回调通知主线程，主线程不会被阻塞。

| 适合 | 不适合 |
| --- | --- |
| I/O 密集型服务：API 服务、BFF、网关 | CPU 密集型计算：视频转码、大量加密运算 |
| 实时应用：聊天、推送（WebSocket） | 需要长时间占用 CPU 的任务 |
| 前端工具链：Vite、webpack、ESLint | |
| SSR：Nuxt、Next.js | |

**CPU 密集型任务会阻塞主线程，导致所有请求都卡住**。必须在 Node 中做时，要交给 `worker_threads`（见第 11 节）。

::: tip 提示
Node 的偶数大版本会进入 LTS（长期支持）。生产环境应使用 **Active LTS 或 Maintenance LTS** 版本（目前为 Node 22 / 24），奇数版本只适合尝鲜。
:::

## 2. Node 的事件循环分为哪几个阶段？

事件循环由 libuv 实现，每一轮按顺序经过 6 个阶段，**每个阶段都有自己的回调队列**：

| 阶段 | 执行内容 |
| --- | --- |
| timers | 到期的 `setTimeout` / `setInterval` 回调 |
| pending callbacks | 上一轮推迟的部分系统 I/O 回调（如 TCP 错误） |
| idle, prepare | 仅供内部使用 |
| poll | 取出新的 I/O 事件并执行其回调；没有任务时在此等待 |
| check | `setImmediate` 回调 |
| close callbacks | 关闭事件回调，如 `socket.on('close')` |

**微任务不属于任何阶段**。从 Node 11 开始，**每执行完一个宏任务回调**，就会先清空 `process.nextTick` 队列，再清空 Promise 微任务队列，然后才执行下一个回调。

### 和浏览器事件循环的区别

| 对比项 | 浏览器 | Node |
| --- | --- | --- |
| 实现 | 浏览器内核（HTML 规范） | libuv |
| 宏任务队列 | 按任务来源分多个队列，由浏览器调度 | 按 6 个阶段划分，依次执行 |
| 特有 API | `requestAnimationFrame`、UI 渲染 | `setImmediate`、`process.nextTick` |
| 微任务时机 | 每个宏任务后清空 | Node 11+ 与浏览器一致，每个回调后清空 |
| 渲染 | 微任务后可能进行渲染 | 没有渲染步骤 |

::: tip 提示
Node 11 之前，微任务要等**整个阶段**的回调都执行完才清空，这是旧面试题里两者输出不同的原因。现在的 Node 版本已经和浏览器一致。
:::

## 3. process.nextTick、Promise、setImmediate 的执行顺序？

**同步代码 → `process.nextTick` → Promise 微任务 → 宏任务（timers / check 等阶段）**。

```js
setTimeout(() => console.log('timeout'), 0)
setImmediate(() => console.log('immediate'))
Promise.resolve().then(() => console.log('promise'))
process.nextTick(() => console.log('nextTick'))
console.log('sync')

// sync → nextTick → promise → timeout / immediate（顺序不确定）
```

| API | 所属队列 | 执行时机 |
| --- | --- | --- |
| `process.nextTick` | nextTick 队列 | 当前操作结束后立即执行，**优先于 Promise** |
| `Promise.then` / `queueMicrotask` | 微任务队列 | nextTick 队列清空后 |
| `setTimeout(fn, 0)` | timers 阶段 | 至少 1ms 后的 timers 阶段 |
| `setImmediate` | check 阶段 | 本轮 poll 阶段之后 |

### setTimeout 和 setImmediate 谁先执行？

- **在主模块中**：顺序**不确定**。`setTimeout(fn, 0)` 实际是 1ms，进入事件循环时如果 1ms 还没到，timers 阶段会跳过它，先执行 check 阶段的 `setImmediate`。
- **在 I/O 回调中**：**`setImmediate` 一定先执行**。I/O 回调在 poll 阶段执行，之后紧接着就是 check 阶段，而 timers 要等到下一轮。

```js
const fs = require('node:fs')

fs.readFile(__filename, () => {
  setTimeout(() => console.log('timeout'), 0)
  setImmediate(() => console.log('immediate'))
})
// 始终输出：immediate → timeout
```

::: warning 注意
`process.nextTick` 递归调用会让事件循环一直停在当前位置，I/O 永远得不到处理。官方建议**优先使用 `queueMicrotask` 或 `setImmediate`**，`nextTick` 只在确实需要“当前操作结束后立刻执行”时使用。
:::

## 4. CommonJS 和 ES Module 有什么区别？

| 对比项 | CommonJS | ES Module |
| --- | --- | --- |
| 语法 | `require` / `module.exports` | `import` / `export` |
| 加载时机 | 运行时加载，可以写在条件语句里 | 静态分析，`import` 必须在顶层 |
| 加载方式 | 同步 | 异步（支持顶层 `await`） |
| 导出内容 | **值的拷贝**（导出后修改原变量不影响导入方） | **值的实时绑定**（导入方能看到最新值） |
| `this` 指向 | `module.exports` | `undefined` |
| 文件路径变量 | `__dirname`、`__filename` | `import.meta.dirname`、`import.meta.filename` |
| Tree Shaking | 不支持 | 支持 |

### Node 如何判断模块类型？

1. `.mjs` 文件按 ESM 处理，`.cjs` 文件按 CommonJS 处理。
2. `.js` 文件看最近的 `package.json`：`"type": "module"` 为 ESM，否则为 CommonJS。

```js
// ESM：导入内置模块推荐加 node: 前缀
import { readFile } from 'node:fs/promises'
import path from 'node:path'

const file = path.join(import.meta.dirname, 'data.json')
const data = JSON.parse(await readFile(file, 'utf8'))
```

### 互相调用

- **ESM 导入 CJS**：可以直接 `import`，`module.exports` 作为默认导出。
- **CJS 导入 ESM**：Node 22.12+ / 20.19+ 支持直接 `require()` 同步的 ES 模块；模块中有顶层 `await` 时只能用 `await import()`。

**新项目推荐统一使用 ESM**。

## 5. Buffer 是什么？

`Buffer` 是 Node 用来处理**二进制数据**的类，表示一段固定长度的字节序列，是 `Uint8Array` 的子类。文件内容、网络数据包在底层都是二进制，读取时默认得到的就是 Buffer。

```js
const buf = Buffer.from('你好', 'utf8')
console.log(buf)            // <Buffer e4 bd a0 e5 a5 bd>
console.log(buf.length)     // 6，一个汉字在 UTF-8 中占 3 字节
console.log(buf.toString()) // 你好

const b64 = buf.toString('base64') // 转 Base64
const zero = Buffer.alloc(10)      // 10 字节，全部填 0
```

::: warning 注意
`new Buffer()` 已经废弃，存在安全隐患，应使用 `Buffer.from()`、`Buffer.alloc()`。`Buffer.allocUnsafe()` 更快，但内存中可能残留旧数据，必须写满后再使用。
:::

## 6. Stream 是什么？为什么要用流？

Stream（流）把数据**分成小块（chunk）逐段处理**，而不是一次性全部读进内存。

- **省内存**：读取 2GB 的文件，`readFile` 要占用 2GB 内存，流只需要几十 KB 的缓冲区。
- **更快响应**：读到第一块数据就能开始处理和发送，不用等全部读完。

### 四种流

| 类型 | 说明 | 例子 |
| --- | --- | --- |
| Readable | 可读流 | `fs.createReadStream`、HTTP 请求 `req` |
| Writable | 可写流 | `fs.createWriteStream`、HTTP 响应 `res` |
| Duplex | 可读可写，两端独立 | TCP `socket` |
| Transform | 可读可写，输出由输入转换而来 | `zlib.createGzip()` |

### 背压

**背压（backpressure）**：写入速度跟不上读取速度时，数据会在内存中堆积。可写流的 `write()` 返回 `false` 表示缓冲区已满，可读流应暂停，等 `drain` 事件后再继续。

**用 `pipeline` 连接流，会自动处理背压和错误，并在出错时销毁所有流**：

```js
import { createReadStream, createWriteStream } from 'node:fs'
import { pipeline } from 'node:stream/promises'
import { createGzip } from 'node:zlib'

await pipeline(
  createReadStream('app.log'),
  createGzip(),
  createWriteStream('app.log.gz'),
)
```

::: tip 提示
`a.pipe(b)` 不会传递错误，任一流出错时其他流也不会关闭，容易造成内存泄漏，推荐用 `pipeline` 代替。可读流也支持 `for await...of` 逐块读取。
:::

## 7. fs 和 path 模块怎么用？

### fs：文件系统

fs 的每个方法都有三种风格：

| 风格 | 示例 | 适用场景 |
| --- | --- | --- |
| Promise | `await fsp.readFile()` | **首选**，配合 `async/await` |
| 回调 | `fs.readFile(path, cb)` | 旧代码 |
| 同步 | `fs.readFileSync()` | 启动阶段读配置、CLI 脚本 |

```js
import fs from 'node:fs/promises'

await fs.mkdir('dist/assets', { recursive: true }) // 递归创建
await fs.writeFile('dist/a.txt', 'hello')
const text = await fs.readFile('dist/a.txt', 'utf8')
const files = await fs.readdir('dist')
await fs.rm('dist', { recursive: true, force: true }) // 递归删除
```

::: warning 注意
1. **服务端处理请求时不要用同步 API**，它会阻塞主线程，期间所有请求都无法响应。
2. 不要先判断文件是否存在再操作（`fs.exists` 已废弃），两步之间文件可能被改动。直接操作并捕获 `ENOENT` 错误即可。
:::

### path：路径处理

```js
import path from 'node:path'

path.join('/a', 'b', '../c')     // '/a/c'，拼接并规范化
path.resolve('src', 'index.js')  // 基于当前工作目录生成绝对路径
path.basename('/a/b/app.js')     // 'app.js'
path.extname('app.js')           // '.js'
path.dirname('/a/b/app.js')      // '/a/b'
```

- **`join`** 只做拼接；**`resolve`** 从右向左拼接，遇到绝对路径就停止，结果一定是绝对路径。
- **不要手动用 `/` 拼接路径**，Windows 的分隔符是 `\`，用 `path` 才能跨平台。
- 相对路径基于**进程的工作目录**（`process.cwd()`），而不是当前文件所在目录。基于文件位置定位要用 `import.meta.dirname`（CJS 中为 `__dirname`）。

## 8. 怎么用 http 模块创建服务器？

```js
import http from 'node:http'

const server = http.createServer((req, res) => {
  if (req.method === 'GET' && req.url === '/') {
    res.writeHead(200, { 'Content-Type': 'text/plain; charset=utf-8' })
    res.end('首页')
    return
  }
  res.writeHead(404)
  res.end('Not Found')
})

server.listen(3000, () => {
  console.log('http://localhost:3000')
})
```

- `req` 是**可读流**，请求体需要监听 `data` / `end` 事件或用 `for await` 自己拼接。
- `res` 是**可写流**，必须调用 `res.end()` 结束响应，否则客户端会一直等待。

原生模块要自己处理路由匹配、请求体解析、响应头，代码很快就会变得冗长，所以实际项目通常使用 Express、Koa 等框架。

## 9. Express 和 Koa 的中间件有什么区别？什么是洋葱模型？

**中间件就是一个函数**，在请求到达路由之前或响应返回之前做统一处理，如日志、鉴权、解析请求体、跨域。调用 `next()` 把控制权交给下一个中间件，**不调用 `next()` 也不响应，请求就会一直挂起**。

### Express

```js
import express from 'express'

const app = express()
app.use(express.json()) // 解析 JSON 请求体，填充 req.body

app.use((req, res, next) => { // 日志中间件
  console.log(req.method, req.url)
  next()
})

app.get('/users/:id', async (req, res) => {
  const { id } = req.params   // 路径参数
  const { fields } = req.query // 查询参数 ?fields=name
  const user = await db.findUser(id)
  if (!user) return res.status(404).json({ error: '用户不存在' })
  res.json(user)
})

app.post('/users', async (req, res) => {
  const user = await db.createUser(req.body) // 请求体
  res.status(201).json(user)
})

app.listen(3000)
```

- `app.use(path, fn)`：匹配所有请求方法，路径按**前缀**匹配，一般用来注册中间件。
- `app.get` / `app.post` 等：只匹配对应方法，路径**精确**匹配，用来定义路由。

### Koa 与洋葱模型

Koa 的中间件是 `async` 函数，`await next()` 会**等待后续所有中间件执行完毕再返回**，所以每个中间件都有“进入”和“返回”两次处理机会，像剥洋葱一样**由外向内、再由内向外**：

```js
import Koa from 'koa'

const app = new Koa()

app.use(async (ctx, next) => {
  const start = Date.now()
  console.log('1 进入')
  await next()
  console.log('1 返回')
  ctx.set('X-Response-Time', `${Date.now() - start}ms`)
})

app.use(async (ctx, next) => {
  console.log('2 进入')
  await next()
  console.log('2 返回')
})

app.use(async (ctx) => {
  ctx.body = 'Hello'
})
// 输出：1 进入 → 2 进入 → 2 返回 → 1 返回
```

| 对比项 | Express | Koa |
| --- | --- | --- |
| 中间件模型 | 线性，`next()` 不等待后续结果 | 洋葱模型，`await next()` 等待后续执行完 |
| 上下文 | `req`、`res` 两个对象 | 统一的 `ctx` 对象 |
| 内置功能 | 路由、静态文件、JSON 解析 | 只有核心，路由等需要额外安装 |
| 统一计时、错误捕获 | 较麻烦 | 在最外层中间件 `try/catch` 即可 |

### 常用状态码

| 状态码 | 含义 | 使用场景 |
| --- | --- | --- |
| 200 | 成功 | GET、PUT 成功 |
| 201 | 已创建 | POST 创建成功 |
| 204 | 成功但无内容 | DELETE 成功 |
| 400 | 参数错误 | 校验失败 |
| 401 / 403 | 未认证 / 无权限 | 未登录 / 权限不足 |
| 404 | 资源不存在 | 找不到数据 |
| 500 | 服务器内部错误 | 代码异常 |

## 10. Node 中怎么处理错误？

不同的异步写法，错误的捕获方式也不同：

| 场景 | 处理方式 |
| --- | --- |
| 同步代码 | `try/catch` |
| `async/await` | `try/catch` 包住 `await` |
| Promise 链 | `.catch()` |
| 回调函数 | 错误优先：回调的第一个参数是 `err` |
| EventEmitter / Stream | 监听 `error` 事件 |

```js
// 回调中抛出的错误，外层 try/catch 捕获不到
try {
  setTimeout(() => { throw new Error('boom') }, 0)
} catch (e) {
  // 不会执行，回调执行时这个 try 早已结束
}
```

::: warning 注意
EventEmitter 触发 `error` 事件时**如果没有监听器，进程会直接崩溃**。流、socket、服务器对象都要监听 `error`。
:::

### 全局兜底

```js
process.on('uncaughtException', (err) => {
  logger.error(err)
  process.exit(1)
})

process.on('unhandledRejection', (reason) => {
  logger.error(reason)
  process.exit(1)
})
```

- **从 Node 15 开始，未处理的 Promise rejection 默认会让进程退出**。
- 全局处理器**只用于记录日志后退出**。程序状态此时可能已经不一致，继续运行风险更大，应由 PM2、Docker、Kubernetes 等工具负责重启。

### 框架中的错误处理

Express 用**四个参数**的中间件处理错误，必须注册在所有路由之后：

```js
app.use((err, req, res, next) => {
  console.error(err)
  res.status(err.status ?? 500).json({ error: err.message })
})
```

**Express 5 中，`async` 路由抛出的错误会自动传给错误中间件**；Express 4 需要手动 `try/catch` 再调用 `next(err)`。Koa 则在最外层中间件用 `try { await next() } catch {}` 统一捕获。

## 11. worker_threads 和 cluster 有什么区别？

Node 的 JS 主线程只有一个，有两种方式利用多核 CPU：

| 对比项 | worker_threads | cluster |
| --- | --- | --- |
| 单位 | 线程，同一进程内 | 进程，多个独立的 Node 进程 |
| 内存 | 各自独立的 V8 实例，可通过 `SharedArrayBuffer` 共享内存 | 完全隔离 |
| 通信 | `postMessage`，开销较小 | IPC，开销较大 |
| 解决的问题 | **CPU 密集型计算**不阻塞主线程 | **提高并发**，多个进程共享同一端口 |
| 崩溃影响 | 未捕获的异常只终止该 worker，主线程可以感知并处理 | 单个进程崩溃，主进程可以重新拉起 |

### worker_threads

```js
// main.js
import { Worker } from 'node:worker_threads'

const worker = new Worker(new URL('./fib.js', import.meta.url), {
  workerData: 40,
})
worker.on('message', (result) => console.log(result))
worker.on('error', console.error)
```

```js
// fib.js
import { parentPort, workerData } from 'node:worker_threads'

const fib = (n) => (n < 2 ? n : fib(n - 1) + fib(n - 2))
parentPort.postMessage(fib(workerData))
```

创建 worker 的开销不小，频繁使用时应**复用线程池**（如 `piscina` 库），而不是每次任务新建一个。

### cluster

主进程用 `cluster.fork()` 按 CPU 核数创建子进程，子进程都监听同一个端口，由主进程分发连接。

实际部署中，通常用 **PM2 的 cluster 模式**，或在容器平台上**直接运行多个实例**加负载均衡，很少手写 cluster 代码。

::: tip 提示
另外还有 `child_process`，用来执行外部命令或脚本，如 `spawn('git', ['status'])`，适合调用其他程序，不是用来做并发的。
:::

## 12. package.json 有哪些关键字段？npm 和 pnpm 有什么区别？

### package.json 关键字段

| 字段 | 作用 |
| --- | --- |
| `name` / `version` | 包名和版本，发布到 npm 时必填 |
| `type` | `"module"` 表示 `.js` 文件按 ESM 处理 |
| `main` | 旧的入口字段 |
| `exports` | 新的入口字段，可区分 `import` / `require`，并限制外部只能访问声明过的路径 |
| `scripts` | 脚本命令，用 `npm run xxx` 执行 |
| `dependencies` | 运行时依赖 |
| `devDependencies` | 只在开发和构建时需要的依赖 |
| `peerDependencies` | 要求使用方自己安装的依赖，如插件依赖的 `vue` |
| `engines` | 声明支持的 Node 版本 |
| `packageManager` | 声明项目使用的包管理器及版本，如 `pnpm@10.0.0` |

### 版本号规则

版本号遵循 **semver：`主版本.次版本.修订号`**。

| 写法 | 允许更新的范围 |
| --- | --- |
| `^1.2.3` | `>=1.2.3 <2.0.0`，不改变主版本（默认） |
| `~1.2.3` | `>=1.2.3 <1.3.0`，只更新修订号 |
| `1.2.3` | 锁定为这个版本 |

**锁文件（`package-lock.json`、`pnpm-lock.yaml`）记录了每个依赖的精确版本，必须提交到仓库**。CI 中用 `npm ci` 或 `pnpm install --frozen-lockfile` 严格按锁文件安装。

### npm 与 pnpm

| 对比项 | npm | pnpm |
| --- | --- | --- |
| `node_modules` 结构 | 扁平化，依赖都提升到顶层 | 非扁平，只有直接依赖在顶层，其余通过符号链接组织 |
| 磁盘占用 | 每个项目各存一份 | 全局内容寻址存储，项目中通过**硬链接**复用 |
| 幽灵依赖 | 存在：能 `import` 没在 package.json 里声明的包 | 默认杜绝 |
| 安装速度 | 较慢 | 快 |
| Monorepo | workspaces | workspaces，功能更完善 |

- **幽灵依赖**：npm 扁平化后，间接依赖也出现在顶层，代码能直接引用它们。一旦上游不再依赖这个包，项目就会突然报错。
- 临时执行一个包的命令：`npx create-vite` 或 `pnpm dlx create-vite`。

## 13. 新版 Node 有哪些值得了解的内置功能？

很多以前要装第三方包才能实现的功能，现在 Node 已经内置：

| 功能 | 替代的第三方包 | 用法 |
| --- | --- | --- |
| `fetch` | `node-fetch`、`axios` | 全局可用，与浏览器 API 一致 |
| 测试运行器 | `jest`、`mocha` | `node --test` |
| 监听模式 | `nodemon` | `node --watch app.js` |
| 读取 env 文件 | `dotenv` | `node --env-file=.env app.js` |
| 运行 TypeScript | `ts-node` | 直接 `node app.ts`（仅擦除类型） |
| 运行脚本 | `npm run` | `node --run dev`，启动更快 |
| WebSocket 客户端 | `ws`（客户端部分） | 全局 `WebSocket` |
| 文件匹配 | `glob` | `fs.glob()` |
| 命令行参数解析 | `minimist` | `util.parseArgs()` |

### fetch

```js
const res = await fetch('https://api.example.com/users', {
  signal: AbortSignal.timeout(5000), // 5 秒超时
})
if (!res.ok) throw new Error(`HTTP ${res.status}`)
const users = await res.json()
```

::: warning 注意
`fetch` 只在网络失败时 reject，**404、500 等状态码不会抛错**，需要自己判断 `res.ok`。
:::

### 测试运行器

```js
// math.test.js
import { test } from 'node:test'
import assert from 'node:assert/strict'

test('add', () => {
  assert.equal(1 + 1, 2)
})
```

运行 `node --test` 会自动查找 `*.test.js` 等文件，支持 `describe` / `it`、mock、覆盖率（`--experimental-test-coverage`）。

### --watch 与 env 文件

```bash
node --watch --env-file=.env app.js
```

- `--watch`：文件变化时自动重启进程。
- `--env-file`：启动时把 `.env` 中的变量加载到 `process.env`。文件可能不存在时用 `--env-file-if-exists`；在代码中加载可以用 `process.loadEnvFile()`。

### 直接运行 TypeScript

Node 22.18+ / 23.6+ 可以直接运行 `.ts` 文件，原理是**把类型注解替换为空白后执行**：

- **不做类型检查**，类型检查仍然要靠 `tsc --noEmit` 或编辑器。
- 只支持可擦除的语法，`enum`、带参数属性的构造函数等需要生成代码的语法不支持。
- 导入时要写完整扩展名，如 `import './utils.ts'`。

::: tip 提示
以上功能大多从 Node 18 到 22 陆续加入并稳定。项目的 `engines` 字段写明最低版本，可以避免团队成员因 Node 版本过低出现 `fetch is not defined`、参数不识别之类的问题。
:::
