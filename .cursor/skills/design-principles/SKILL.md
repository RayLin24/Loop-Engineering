---
name: design-principles
description: >-
  Loop-Engineering 的长期架构与产品取舍原则。在改协议、提示词、runner、
  任务清单写法、角色边界、CI 触发方式，或比较两种方案时使用。
  冲突时按数字优先级裁决。每次方案选择必须在回复末尾写明哪条原则改变了哪个决定。
---

# 设计原则（Loop-Engineering）

本仓库是**纯提示词 + 文件协议**的自主循环框架：人类写 `TASKS.md`，LLM 主控按 `LOOP.md` 调度 Worker / Verifier / Meta-Analyst，状态只存在 `loop/events.jsonl`。`runner/` 只负责拉起下一会话和按投影判停。

这些原则来自现行 `main` 的协议、提示词、runner，以及已经发生过的取舍：`afffe2f` 用事件流替换 `protocol/state-spec.md`；PR #1 / `min-loop-v0` 把调度搬进确定性 runner 后**未合入 main**；PR #2 / `308d235` 修了空合并、误判停、回执写丢；PR #3 / `e1bd7ec` 把 GitHub Actions 收成仅 `workflow_dispatch`。

代码风格、缩进、命名交给现有脚本与测试，不写进本文件。

## 冲突时的数字优先级

数字越小越优先。两条原则打架时，执行编号更小的那条，并在回复末尾写明。

| 优先级 | 原则 |
|---|---|
| 1 | 编排留在提示词，runner 只做胶水 |
| 2 | 事件流是唯一事实源 |
| 3 | 崩溃恢复靠重放与 worktree 事务 |
| 4 | 上下文按角色隔离，信息走窄口径 |
| 5 | 评判与机制文件不可被循环自改 |
| 6 | 人类掌握清单、保险丝与高风险副作用 |
| 7 | 分发副本同步，自动化保持手动 |

## 硬规则

每次做方案选择（改或不改、采用哪条路径、拒绝哪个提议）时，回复**末尾**必须写：

```text
原则生效：P<编号> 改变了决定——<原来会怎么做> → <现在怎么做>
```

没改变决定的原则不要写。一条都没改变决定，就写 `原则生效：无——本次选择未被上述原则改写`，并说明为何这些原则都不适用。只复述原则、不指出它改写了哪一个具体决定，视为本 Skill 未生效。

---

## P1 编排留在提示词，runner 只做胶水

**优先选：** 调度、重试反思、验收裁决、并行分批继续写在 `prompts/orchestrator.md` 与 `protocol/`。`runner/run-loop.sh` / `run-loop.ps1` 只做两件事：调用 `claude -p` 拉起下一会话，以及解析 `loop/state.md` 的 `状态` / `tick` / `等待租约`。

**明确拒绝：** 把选任务、写简报、合并、跑 checks 搬进 runner；删掉主控 / Verifier / Meta-Analyst，改成 `$LOOP_WORKER` + 确定性脚本；为“更可靠”引入运行时、状态机代码或第二套调度器。

**依据：**
- `README.md` §一.1：「调度决策交给 LLM 本身」「`runner/` 里的胶水脚本：只做拉起下一个会话 + 判停，不含任何调度逻辑」
- `runner/README.md` 开篇：「脚本里没有任何调度逻辑」
- `runner/run-loop.sh` 第 1–5 行注释
- PR #1 `min-loop v0` 把 `runner/run-loop.sh` 改成调度器并删除 `LOOP.md`、主控/Verifier/Meta 提示词；该 PR **关闭且未合并**，评论写明 “Will not merge to `main`”
- PR #2 合并说明「刻意没动什么」：编排仍在提示词，没有把 runner 写成调度器

## P2 事件流是唯一事实源

**优先选：** 跨轮事实只追加到 `loop/events.jsonl`。`loop/state.md` 与 `loop/decisions.md` 每轮从事件流重算覆盖。投影损坏、过期、丢失都重算，不手修投影当真相。`config.key` 只用 `protocol/meta-spec.md` 的规范名：`max_parallel`、`max_retries`、`ticks_per_session`、`lessons`、`verify_level`；人类改 `max_ticks` 必须落成 `config` 事件。

**明确拒绝：** 把任务状态写回 `TASKS.md`；编辑或重写已有 jsonl 行；把 `state.md` 重新做成状态表；用备忘里的一句话代替 `config` 事件；自造 `config.key` 拼法。

**依据：**
- `protocol/event-spec.md` 开篇与「写入纪律」
- 提交 `afffe2f` 删除 `protocol/state-spec.md`，改为事件流；`sandbox/README.md` 写明旧存档基于 state.md 状态表，已清理以免误导
- PR #2：`max_ticks` 只写在备忘里，下一会话重放会丢；非规范 `config.key` 会对不上并退回默认值
- `prompts/orchestrator.md` 铁律 5–6

## P3 崩溃恢复靠重放与 worktree 事务

**优先选：** 先追加 `dispatched`，再 `git worktree add`。Worker 不 commit。裁决通过后，主控 `cd` 进工作区做封箱 `git add -A && git commit`，再 `git diff --name-only <base>...branch` 做越界检查，再 `git merge --no-ff -m`。checks 在合并后编译，并**逐个**执行 `bash loop/checks/<id>.sh`。回执和裁决写到简报给出的**主工作区绝对路径**。租约超时、崩溃、人为中断走同一条恢复路径。

**明确拒绝：** 跳过封箱直接 merge（三点 diff 看不见未提交改动，会空合并）；`bash loop/checks/*.sh`；Worker 在 worktree 的 cwd 里写相对路径 `loop/reports/<id>.md`；为不同故障发明多套恢复分支；让 Worker 自己 commit。

**依据：**
- `protocol/handoff-spec.md`「工作区事务」「路径纪律」
- `prompts/worker.md`：未提交改动才进得了 diff；cwd 里另起 `loop/` 等于没交回执
- PR #2 / `308d235` 提交说明：缺封箱会空合并；glob 跑 checks 时空目录 127、多脚本只跑第一个；回执写进 worktree 会被判 `report_missing`
- `examples/walkthrough.md` 落地顺序与 checks 跑法
- `protocol/event-spec.md` 租约节：三种故障走完全相同的恢复路径

## P4 上下文按角色隔离，信息走窄口径

**优先选：** 主控不执行任务、不读产出物全文、不亲自跑验证；回执只读前 60 行，裁决只读前 30 行。简报是指针：只写阅读清单、附言、命令授权、失败反思。Worker / Verifier 自己按清单装配。主控每轮对用户 ≤3 行。会话到 `ticks_per_session` 就交接，不做“还能再撑一轮”的自我评估。

**明确拒绝：** 主控把 `TASKS.md` 或回执抄进简报；主控亲自仲裁矛盾裁决；Verifier 参照 Worker 自查结论；把 lessons / decisions 全文注入每个 Worker；为省一次子代理调用而让主控兼做 Worker。

**依据：**
- `README.md` §一.4 角色预算表与信息漏斗
- `prompts/orchestrator.md` 铁律 1–3、7–8；亲自仲裁「约等于三个任务的正常调度」
- `protocol/handoff-spec.md`：简报 ≤25 行（反思除外）；回执 ≤60 行；裁决 ≤30 行
- `protocol/handoff-spec.md`「可疑裁决复核」：主控唯一仲裁手段是重派 Verifier

## P5 评判与机制文件不可被循环自改

**优先选：** 运行期间 `prompts/`、`protocol/`、`TASKS.md` 对所有角色只读。Meta-Analyst 只写 `loop/meta/round<N>.md` 与 `loop/lessons.md`，配置调整不越白名单。`loop/lessons.md` 只进 Worker 阅读清单；Verifier 禁读 `lessons.md`、`decisions.md`、任务简报和历史裁决。Level 2 机制建议只留给人类，写进元报告和 `FINAL.md`。

**明确拒绝：** 循环运行中改提示词或协议；让 Verifier 读 lessons 来“对齐经验”；把 `max_ticks` 放进 Meta 白名单；让 Meta-Analyst 读产出物或跑验证命令；为了让验收更容易通过而改 acceptance。

**依据：**
- `protocol/meta-spec.md`「铁律边界」与 lessons 隔离约束
- `prompts/verifier.md` 铁律 3 禁读清单
- `prompts/meta-analyst.md` 铁律 1–4
- `README.md` §一.6：对应 karpathy/autoresearch 的 `prepare.py` 只读，以及「经验只影响提案，永不影响评判」
- PR #2：「没有把 `max_ticks` 放进 Meta-Analyst 白名单」

## P6 人类掌握清单、保险丝与高风险副作用

**优先选：** 任务拆解、依赖、`touches`、可验证 acceptance 在写 `TASKS.md` 时由人完成。运行中发现衍生需求只追加 `note`，由人改清单。缺凭据、清单矛盾、破坏性操作、任务超出单次上下文、git 身份缺失、环境没有 bash，走 `loop/questions/`，只挂起该任务。`effects` 声明的部署/写库/付费调用，Verifier 禁止触发。`max_ticks` 只接受 inbox 指令。

**明确拒绝：** 主控或 Worker 改 `TASKS.md`；运行时自主再拆任务；主控自行追加任务；把环境缺口记成可无限重试的 `transient`；无人值守默认打开 `--dangerously-skip-permissions`。

**依据：**
- `prompts/orchestrator.md` 铁律 4
- `protocol/task-list-spec.md` 编写规则与 `effects` / `risk`
- `protocol/handoff-spec.md` 人机通道、立即升级情形
- `protocol/event-spec.md`：git 身份未配置、缺少 bash 走 `waiting_human`
- `runner/README.md` 权限模式：默认 `acceptEdits`，危险开关仅限可信沙箱
- `README.md` §一.6 Plan-and-Solve：运行时自主规划是跑偏主因

## P7 分发副本同步，自动化保持手动

**优先选：** 改根目录 `LOOP.md`、`protocol/`、`prompts/`、`examples/` 时，同步覆盖 `skill/framework/` 对应文件。GitHub Actions 只保留 `workflow_dispatch`。本仓库的默认验证是本地 `bash runner/test-parse.sh` 与 `pwsh -NoProfile -File runner/test-parse.ps1`，外加副本 `cmp`。Windows 的 `runner/*.ps1` 保持 UTF-8 BOM + LF；`runner/*.sh` 保持 UTF-8 无 BOM + LF。

**明确拒绝：** 只改根目录或只改 `skill/framework/`；给 workflow 加回 `push` / `pull_request` / `schedule`；在 `main` 上假设 `tests/min-loop/run-tests.sh` 存在（该脚本只在 `min-loop-v0`）；把 min-loop 分支的协议直接替换现行 `LOOP.md` 体系。

**依据：**
- `skill/SKILL.md`：「`framework/` 是仓库根……的分发副本。修改根目录框架文件时必须同步更新副本」
- `.github/workflows/min-loop.yml` 当前只有 `workflow_dispatch`
- PR #3：禁止 Actions 在 push / PR / schedule 上自行启动
- PR #2 验证清单：副本逐文件 `cmp`；ps1 为 BOM+LF，sh 为无 BOM+LF
- PR #1 关闭评论：min-loop 工作留在 `min-loop-v0`，不合入 `main`
