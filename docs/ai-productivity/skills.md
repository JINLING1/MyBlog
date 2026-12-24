---
title: Skills 的最佳实践
description: Skills 的核心原则、官方结构、渐进式披露机制与编写规范。
date: 2026-10-08
tags:
  - AI
  - Skills
comments: true
---

# Skills 的最佳实践

## 1. 核心原则

**一个 Skill = 一个可复用的工程动作。** 它把“这类事该怎么做”沉淀成文件，让 AI 在需要时按同样的标准执行。

好的 Skill 通常包含三部分：

1. **SOP 流程**：定义“先做什么、再做什么”，而不是零散的建议。
2. **参考示例**：附上“好的输出长什么样”。给 AI 看例子，比写十条规则更有效。
3. **脚本集成**：直接调用 `npm run test`、`npm run lint`，而不是指望 AI 记得去跑。

## 2. 目录结构

Skill 是一个包含 `SKILL.md` 的目录：

```text
your-skill-name/
├── SKILL.md      # 必需：主指令文件
├── scripts/      # 可选：可执行脚本（.py、.sh 等）
├── references/   # 可选：详细参考资料
└── assets/       # 可选：模板、图片等静态资源
```

## 3. SKILL.md 的写法

`SKILL.md` 是技能的入口，文件名必须是 `SKILL.md`（大小写敏感），由 YAML frontmatter 和 Markdown 正文组成。

### Frontmatter

```yaml
---
name: your-skill-name        # 小写字母、数字和连字符，与目录名一致
description: 做什么 + 何时用  # AI 靠它决定是否触发
---
```

**`description` 是最重要的字段**，要同时写清“功能”和“触发条件”（用户可能会怎么说）。它不超过 1024 个字符，不能包含 XML 标签（`<`、`>`）。

### 正文

用清晰的步骤编写指令，需要时引用其他文件，例如“完整 API 细节见 `references/api.md`”。

推荐按以下结构组织：

```markdown
## Purpose（目的）
一句话说明技能目标。

## Trigger Conditions（触发条件）
何时激活，可作为 description 的补充。

## Constraints（约束）
必须遵守的规则，如“必须包含边界测试”。

## Output Format（输出格式）
期望的输出结构。

## Steps（步骤）
1. 第一步……
2. 第二步……
```

## 4. 渐进式披露：三级加载

这是 Skills 节省 token 的关键：

| 层级 | 内容 | 加载时机 | 成本 |
| --- | --- | --- | --- |
| Level 1 | `name` + `description` | 会话启动时预加载 | 每个约 100 tokens |
| Level 2 | `SKILL.md` 完整内容 | AI 判断相关时加载 | 按需 |
| Level 3 | `scripts/`、`references/` 等 | 正文引用且确实需要时 | 按需 |

**只有元数据会一直占用上下文**，所以可以放心把详细文档、大脚本放进子目录。

## 5. 命名与存放位置

- **命名**：使用 kebab-case，如 `notion-project-setup`，不要用空格、下划线或大写字母。
- **存放**（以 Claude Code 为例）：
  - 项目级：`.claude/skills/`，仅当前项目可用，可随仓库共享给团队。
  - 个人级：`~/.claude/skills/`，所有项目可用。

## 6. 编写建议

- **一个 Skill 只做一件事**，复杂流程拆成多个 Skill。
- **`SKILL.md` 控制在 500 行以内**，超出的细节移到 `references/`。
- **用步骤清单和明确的判断条件**（“如果 X，则 Y”）代替大段叙述。
- **能用脚本完成的确定性操作，就交给脚本**，不要让 AI 每次临场发挥。

## 7. 三个值得借鉴的模式

### 需求拷问（grill-me）

核心只有几句话，但效果很好：

> 针对我的计划逐个追问，直到达成共识。每次只问一个问题，等我回答完再问下一个。能通过查看环境找到的事实直接去查，但决策要等我拍板。

**本质是在让 AI 写代码之前，先用它逼自己想清楚。**

### 红绿 TDD

先写测试（红），确认失败，再写实现（绿）。

AI 最大的风险是写出“能跑但不对”的代码。**测试先行强制它先定义什么叫正确**，再去实现。

### 安灯绳（Lint + Test 自动拦截）

AI 生成代码后，自动跑 `npm run lint` 和 `npm run test`。失败就停下来，让 AI 定位并修复问题，而不是继续生产次品。

核心闭环：**生成 → 验证 → 修复或记录**。
