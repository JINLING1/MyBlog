---
title: 数据结构与算法
description: 数据结构与算法面试知识点：时间复杂度估算，常用数据结构与哈希冲突，二分查找模板与边界处理，排序算法对比与快速排序，以及常见解题套路和例题。
date: 2026-11-17
order: 4
tags:
  - 算法
  - 数据结构
comments: true
---

# 数据结构与算法

## 1. 常见的时间复杂度有哪些？怎么估算？

| 复杂度 | 典型操作 |
| --- | --- |
| O(1) | 数组按下标访问、哈希表查找 |
| O(log n) | 二分查找、平衡树查找、堆插入 |
| O(n) | 遍历数组、链表查找 |
| O(n log n) | 快速排序、归并排序、堆排序 |
| O(n²) | 双重循环、冒泡排序 |

**估算方法**：一般机器每秒能做 10⁸ 次左右的简单运算。n 为 10⁵ 时，O(n²) 约 10¹⁰ 次运算会超时，需要 O(n log n) 以内的做法。

::: tip 提示
面试中的算法题以基础为主。比起刷难题，更重要的是**基础题写得又快又对，并且能讲清楚复杂度**。下面的代码用 JavaScript 书写，思路与语言无关。
:::

## 2. 常用的数据结构有哪些？各自适合什么场景？

| 结构 | 特点 | 典型用途 |
| --- | --- | --- |
| 数组 | 连续内存，随机访问 O(1)，中间插入删除 O(n) | 大多数场景的默认选择 |
| 链表 | 已知位置时插入删除 O(1)，访问 O(n) | LRU 缓存、频繁插入删除 |
| 栈 | 后进先出 | 括号匹配、函数调用、撤销操作 |
| 队列 | 先进先出 | BFS、任务调度、消息队列 |
| 哈希表 | 查找、插入平均 O(1) | 去重、计数、两数之和 |
| 堆 | 取最值 O(1)，插入删除 O(log n) | Top K、优先级队列、定时任务 |
| 二叉搜索树 | 中序遍历有序 | 有序数据的查找 |
| 图 | 节点和边 | 路径、依赖关系、社交网络 |

## 3. 哈希冲突怎么解决？

- **链地址法**：冲突的元素挂在同一个桶的链表上。Java 的 HashMap 在链表长度超过 8 **且**数组容量不小于 64 时，把链表转为红黑树，查找从 O(n) 降到 O(log n)。
- **开放寻址法**：冲突了就按一定规则往后找空位，如线性探测。

另外，元素数量超过“容量 × 负载因子”时会**扩容并重新哈希**，让每个桶里的元素保持在少数几个。

## 4. 二分查找怎么写？

二分查找的前提是数组**有序**，或者具有“二段性”：一半满足条件，另一半不满足。**思路简单，难点在边界。**

### 基础模板：查找某个值

```js
// 闭区间 [left, right]
function binarySearch(nums, target) {
  let left = 0
  let right = nums.length - 1
  while (left <= right) {
    const mid = left + Math.floor((right - left) / 2)
    if (nums[mid] === target) return mid
    if (nums[mid] < target) left = mid + 1
    else right = mid - 1
  }
  return -1
}
```

三个要点：

1. 循环条件是 `left <= right`，因为闭区间里 `left === right` 时还剩一个元素。
2. 更新时用 `mid + 1`、`mid - 1`，因为 `mid` 已经判断过了。
3. 用 `left + (right - left) / 2` 而不是 `(left + right) / 2`，防止整数溢出。JavaScript 里不会溢出，但 Java、C++ 中会，面试官可能追问。

### 查找左边界：第一个大于等于 target 的位置

数组中有重复元素时常用，比如求“第一次出现的位置”或“插入位置”：

```js
// 左闭右开 [left, right)
function lowerBound(nums, target) {
  let left = 0
  let right = nums.length
  while (left < right) {
    const mid = left + Math.floor((right - left) / 2)
    if (nums[mid] < target) left = mid + 1
    else right = mid // 不排除 mid，继续往左找
  }
  return left // 等于 nums.length 表示所有元素都比 target 小
}
```

对整数数组，最后一个等于 target 的位置是 `lowerBound(nums, target + 1) - 1`，结果还需要检查是否真的等于 target。

### 复杂度和应用

每次排除一半，**时间复杂度 O(log n)**，100 万个元素最多比较 20 次。实际应用：

- 数据库 B+ 树节点内的键查找。
- `git bisect` 二分定位引入 Bug 的提交。
- **二分答案**：答案具有单调性时，对答案本身二分。比如“最少需要多少台服务器，才能在 T 秒内处理完所有请求”。

## 5. 常见排序算法的复杂度和稳定性如何？

| 算法 | 平均 | 最坏 | 空间 | 稳定 |
| --- | --- | --- | --- | --- |
| 冒泡 | O(n²) | O(n²) | O(1) | 是 |
| 插入 | O(n²) | O(n²) | O(1) | 是 |
| 快速排序 | O(n log n) | O(n²) | O(log n) | 否 |
| 归并排序 | O(n log n) | O(n log n) | O(n) | 是 |
| 堆排序 | O(n log n) | O(n log n) | O(1) | 否 |

**稳定**是指相等的元素排序后相对顺序不变。按多个字段排序时很重要：先按时间排，再用稳定排序按城市排，同一城市内仍然按时间有序。

::: tip 提示
JavaScript 的 `Array.prototype.sort` 自 ES2019 起要求是稳定排序，V8 使用的是 TimSort（归并 + 插入排序的混合）。
:::

## 6. 快速排序怎么实现？

思路：**选一个基准，把比它小的放左边、大的放右边，再对两边递归排序。**

```js
function quickSort(nums, left = 0, right = nums.length - 1) {
  if (left >= right) return nums
  const p = partition(nums, left, right)
  quickSort(nums, left, p - 1)
  quickSort(nums, p + 1, right)
  return nums
}

function partition(nums, left, right) {
  // 随机选基准，避免有序数组退化到 O(n²)
  const r = left + Math.floor(Math.random() * (right - left + 1))
  ;[nums[r], nums[right]] = [nums[right], nums[r]]
  const pivot = nums[right]
  let i = left // [left, i) 都小于 pivot
  for (let j = left; j < right; j++) {
    if (nums[j] < pivot) {
      ;[nums[i], nums[j]] = [nums[j], nums[i]]
      i++
    }
  }
  ;[nums[i], nums[right]] = [nums[right], nums[i]]
  return i
}
```

::: warning 注意
如果数组里有大量重复元素，这种二路划分仍会退化。可以改用三路快排，把等于基准的元素单独分成一段。
:::

## 7. 常见的解题套路有哪些？

| 套路 | 识别信号 | 例题 |
| --- | --- | --- |
| 哈希表 | 查找、去重、计数 | 两数之和 |
| 双指针 | 有序数组、链表、原地修改 | 合并有序数组、链表是否有环 |
| 滑动窗口 | 连续子数组或子串 | 无重复字符的最长子串 |
| 栈 | 配对、下一个更大元素 | 有效的括号 |
| BFS | 最短路径、层序 | 二叉树层序遍历 |
| DFS / 回溯 | 枚举所有方案 | 全排列、子集 |
| 动态规划 | 求最值或计数，可拆成子问题 | 爬楼梯、最长递增子序列 |
| 堆 | 第 K 大、前 K 个 | 数组中的第 K 个最大元素 |

## 8. 两数之和怎么做到 O(n)？

用哈希表记录**已经遍历过的值和下标**，每到一个数就查它需要的另一半是否出现过：

```js
function twoSum(nums, target) {
  const seen = new Map() // 值 → 下标
  for (let i = 0; i < nums.length; i++) {
    const need = target - nums[i]
    if (seen.has(need)) return [seen.get(need), i]
    seen.set(nums[i], i)
  }
  return []
}
```

时间 O(n)，空间 O(n)。暴力双重循环是 O(n²)，这就是**用空间换时间**。

## 9. 如何反转链表？

用三个指针边遍历边把 `next` 指向前一个节点：

```js
function reverseList(head) {
  let prev = null
  let cur = head
  while (cur) {
    const next = cur.next // 先保存下一个节点
    cur.next = prev
    prev = cur
    cur = next
  }
  return prev
}
```

时间 O(n)，空间 O(1)。

## 10. 如何实现 LRU 缓存？

LRU（最近最少使用）要求 `get` 和 `put` 都是 O(1)。**标准做法是哈希表 + 双向链表**：哈希表负责 O(1) 查找，链表维护访问顺序，最近访问的放表头，淘汰时删表尾。

JavaScript 的 `Map` 会保持插入顺序，可以直接利用它实现：

```js
class LRUCache {
  constructor(capacity) {
    this.capacity = capacity
    this.map = new Map()
  }

  get(key) {
    if (!this.map.has(key)) return -1
    const value = this.map.get(key)
    this.map.delete(key) // 删除后重新插入，移到最新
    this.map.set(key, value)
    return value
  }

  put(key, value) {
    this.map.delete(key)
    this.map.set(key, value)
    if (this.map.size > this.capacity) {
      // keys() 的第一个就是最久未使用的
      this.map.delete(this.map.keys().next().value)
    }
  }
}
```

::: tip 提示
面试时如果用 `Map` 写，最好也能讲出“哈希表 + 双向链表”的原理，面试官很可能要求不用 `Map` 再写一遍。
:::

## 11. 做算法题有哪些好的答题习惯？

1. **先确认题意和边界**：空数组、重复元素、负数、溢出。
2. **先说暴力解法和复杂度**，再说优化思路。
3. 写完**用一个小例子走一遍**。
4. **主动说出时间和空间复杂度**。
