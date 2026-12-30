---
name: empirical-research
description: >-
  对 Loop-Engineering 的方案、协议改动或 runner 行为做三关实测：
  原则关、目标关、最小实测关。用于评估提议、比较替代设计、
  或在改 LOOP.md / protocol / prompts / runner 之前决定采用还是放弃。
  输出必须是固定四段：结论、实测证据、原则与目标核对、最小落地步骤。
---

# 实证调研（Loop-Engineering）

先读：

- `.cursor/skills/design-principles/SKILL.md`
- `.cursor/skills/project-goals/SKILL.md`

本 Skill 只决定「这个提议能不能动、怎么动」。它不授权改业务代码，也不授权把 min-loop 合入 `main`。

## 本仓库红线问题

碰到下面任一问题，先走三关，再写代码或改协议：

1. 要不要把选任务、合并、checks 写进 `runner/`，让脚本变成调度器？
2. 状态继续放 `events.jsonl`，还是改回以 `state.md` / 数据库为准？
3. 落地时能否跳过主控封箱提交，直接 `git merge` Worker 分支？
4. checks 能否改回一条 `bash loop/checks/*.sh`？
5. 回执/裁决能否改回相对路径 `loop/reports/<id>.md`？
6. 投影 `状态` 行能否重新写成 `running | waiting-human | finished`？
7. 主控能否在裁决矛盾时自己读产出物、自己跑测试？
8. Verifier 能否阅读 `loop/lessons.md` 或历史裁决，以便“少误杀”？
9. Meta-Analyst 能否改 `max_ticks`、acceptance，或直接改 `prompts/` / `protocol/`？
10. 主控能否在运行中改 `TASKS.md` 或自行追加任务？
11. 改了根目录协议后，能否暂不同步 `skill/framework/`？
12. 能否给 `.github/workflows/min-loop.yml` 加回 `push` / `pull_request`？
13. 能否把 `min-loop-v0` 的确定性 runner 替换现行 `LOOP.md` 体系并合入 `main`？

红线 1、13 在历史上已经做过实验：PR #1 关闭且不合入 `main`。红线 3–6 在 PR #2 被实测证伪。红线 12 在 PR #3 被收成仅手动 dispatch。

## 三关流程

按顺序做。前一关失败就停，不要用后一关的局部好处推翻前一关。

### 第一关：原则关

用 `design-principles` 的 P1–P7 核对提议。写出命中的原则编号、它要求优先选什么、拒绝什么。若提议违反更高优先级原则，结论只能是 **放弃** 或 **需人工拍板**（仅当人类明确要求打破该原则时）。

### 第二关：目标关

用 `project-goals` 指出该提议威胁哪条成功标准（A–G）。若它会让必须全绿的命令失去意义，或把成功标准换成 `main` 上不存在的 min-loop 测试，目标关失败。

同时写清：做完之后要用哪几条测量命令证明没有回归。没有可运行命令的目标，不算通过。

### 第三关：最小实测关

只做能判决提议的最小实验，优先用仓库里已有命令或一次性临时目录，不改 `main` 工作区的框架文件。

本仓库常用最小实测：

| 要判决的事 | 最小实测 |
|---|---|
| 判停解析会不会把竖线状态读成 running | `bash runner/test-parse.sh`，看 `piped status is unknown` |
| 无 claude 时 runner 会不会空转 | `./runner/run-loop.sh`，期望退出 1 |
| 副本是否漂移 | `project-goals` 的 cmp 循环 |
| 未提交改动对三点 diff 是否可见 | 临时 git 仓库：改文件但不 commit，跑 `git diff --name-only HEAD...branch` |
| glob 跑 checks 的行为 | 临时目录：空目录与两个脚本时分别执行 `bash loop/checks/*.sh`，记录退出码与实际跑了几个 |
| workflow 会不会被 PR 自动触发 | 只读 `.github/workflows/min-loop.yml` 的 `on` 段 |

实测必须留下：命令、退出码、关键输出。引用历史 PR 可以作旁证，不能替代本次能跑的命令。环境跑不了的实验，写明限制，结论改为 **需人工拍板** 或在已有红线证据足够时 **放弃**。

## 固定输出格式

每次使用本 Skill，回复只按下面四段组织，标题一字不改：

```markdown
## ① 结论
采用 | 调整后采用 | 放弃 | 需人工拍板
（一句话说明决定）

## ② 实测证据
- 命令：
- 退出码：
- 通过/失败/跳过：
- 关键输出或环境限制：

## ③ 原则与目标核对
- 原则关：
- 目标关：
- 原则生效：P<n> 改变了决定——……

## ④ 最小落地步骤
1. …
```

`①` 只能四选一。`③` 必须带 `design-principles` 要求的「原则生效」句。`④` 在结论为放弃或需人工拍板时，写“不落地”以及人需要决定什么。

## 示例口径

### 示例 1：把 runner 改成解析 TASKS.md 并自动选任务

提议：像 `min-loop-v0` 那样，让 `runner/run-loop.sh` 自己 parse、replay、派 Worker、merge，去掉主控 LLM。

```markdown
## ① 结论
放弃
调度回到脚本会拆掉现行 main 的主控/Verifier/元循环，且该路线已明确不合入 main。

## ② 实测证据
- 命令：`git log -1 --oneline`；只读 `runner/README.md` 与 `README.md` §一.1；对照 PR #1
- 退出码：0
- 通过/失败/跳过：本关不改代码，A–E 保持基线
- 关键输出或环境限制：现行 runner 注释写明不含调度逻辑。PR #1 关闭评论：“Will not merge to main”。`main` 仍保留 Orchestrator / Verifier / Meta-Analyst。

## ③ 原则与目标核对
- 原则关：违反 P1；P4 的角色隔离也会一起消失
- 目标关：成功标准不再是 `runner/test-parse.sh` 的判停解析，而会被换成 `main` 上不存在的 `tests/min-loop/run-tests.sh`
- 原则生效：P1 改变了决定——把 runner 升级成调度器 → 维持提示词编排，runner 只拉起会话并判停

## ④ 最小落地步骤
1. 不落地。
2. 若人类仍要一条确定性 runner 实验线，只在 `min-loop-v0` 一类旁支继续，不改 `main` 的 `LOOP.md` 体系。
```

### 示例 2：验收通过后跳过封箱提交，直接 merge

提议：Worker 已经把文件写进 worktree，主控直接 `git merge --no-ff loop/<id>-a<n>`，省掉 `git add` / `git commit`。

```markdown
## ① 结论
放弃
未提交改动不会出现在三点 diff 里，合并会变成空落地。

## ② 实测证据
- 命令：临时仓库中创建分支并修改文件，不 commit；执行 `git diff --name-only <base>...<branch>`，同时看 worktree 里的 `git status --short`
- 退出码：diff 命令 0
- 通过/失败/跳过：最小实测 1 次
- 关键输出或环境限制：三点 diff 输出为空，但 `git status` 显示已修改文件。这与 PR #2 在 git 2.43 上的复现一致。协议因此要求主控在工作区内 `git add -A && git commit -m "loop: <id> attempt <n>"`。

## ③ 原则与目标核对
- 原则关：违反 P3。Worker 被禁止 commit，封箱是主控的机械职责
- 目标关：空合并会让后续 checks / 回归在错误的树上跑，A–C 即使仍绿也不能证明落地正确
- 原则生效：P3 改变了决定——跳过封箱直接 merge → 保持“封箱 → 越界 diff → merge --no-ff -m”

## ④ 最小落地步骤
1. 不落地。
2. 若封箱因缺少 `user.name` / `user.email` 失败，按 `protocol/handoff-spec.md` 走 questions + `task_waiting`，不改成跳过提交。
```
