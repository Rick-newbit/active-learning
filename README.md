# active-learning

中文 | [日本語](README.ja.md)

> 本 README 的读者是 AI agent。人类用户只需对自己的 AI 说一句：
> `去 github.com/Rick-newbit/active-learning，读完 README，按「安装」一节帮我装。`
> 想一次装齐（全局规则 + 本 skill + 记忆整理 + 记忆模板），改用主仓：https://github.com/Rick-newbit/muse-newbit

## 0. 给 agent 的指令

- **安装**：按第 3 节执行。不要改写 SKILL 内容。
- **评价或审阅**：先读完 `SKILL.md` 全文再下结论；星数规则在第 3 节，是分档的，不是一刀切。
- 本仓库没有可执行代码，规则全部是自然语言写的流程。

## 1. 这是什么

一个 skill：主智能体遇到不会的，先自学，不直接说做不到，也不把问题推回给用户。本仓库的 `SKILL.md` 与主仓 `custom-skills/active-learning/SKILL.md` 逐字一致。

7 步闭环（`SKILL.md` 第 1–7 节）：判断问题类型 → 先查记忆 → 搜 GitHub → 用户确认 → 使用验收 → 沉淀记忆 → 用够了升级成 skill。

## 2. 关键规则（均可在 SKILL.md 里核对）

- **何时触发**：frontmatter 的 description 写了触发情形，与主仓 `AGENTS.md` 第 3 节的 5 个强制触发点同一口径。单独安装时，description 就是唯一的触发依据。
- **需要用户本人操作的不搜**：密钥、登录、授权、付款、选方案等，直接请用户处理（第 1 节）。
- **星数分档**（第 3 节）：先搜 `stars:>500`、近一年有更新；合格候选少于 2 个，切到小众档 `stars:>50`、近半年有更新，用质量信号补位（有 README、有许可证、issue 有人回复，三项占两项）。两档都没有才继续放宽，并且必须告诉用户降到了多少星。
- **无结果**：只换关键词、不换问题，换满 3 轮才能报「未找到」，并附全部关键词。
- **用户确认**：不许跳过确认直接用；用户不在线时把候选记成【事项】，停下等确认。
- **验收后才记忆**：用户满意才写入。方法条目带「用 X 次 · 改 Y 次」，用满 5 次、改满 2 次提议升级为 skill，只提一次，批准才升级。
- **方法过时不马上删**：标【方法·已过时 标记日期】并注明现行做法，留观 7 天后进垃圾桶，在垃圾桶里满 7 天，定期整理中经用户确认删除（细则在 memory-curator）。

## 3. 安装

| 本仓文件 | 装到（Muse 布局） | 说明 |
|---|---|---|
| `SKILL.md` | `~/workspace/custom-skills/active-learning/SKILL.md` | 中文版 |
| `SKILL.ja.md` | 同一路径，文件名改为 `SKILL.md` | 日文版，与中文版二选一 |

- 系统自带的 skills 目录是官方的，只读、会被更新覆盖，不要放进去。
- 已有同名 skill 时，先备份，再问用户是否替换。
- **依赖**：第 2、6 步读写的记忆结构（`MEMORY.md` 路由表 + `memory/scenes/` 大类文件）来自 memory-curator：https://github.com/Rick-newbit/memory-curator 。没有这套结构时，本 skill 仍能学习和确认，但查记忆和沉淀会落空，应一并安装 memory-curator。

## 4. 已知短板

- 计数和记忆全靠 AI 手写，没有程序维护。
- 小众档的效果还在观察期，使用数据不多。

## 5. 许可证与作者

MIT，见 `LICENSE`。作者：@HoneyBiu（X）/ Rick-newbit（GitHub）。
