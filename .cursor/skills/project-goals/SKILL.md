---
name: project-goals
description: >-
  Loop-Engineering 的总指标、子系统成功标准、测量命令与基线记录。
  在宣称完成、改协议/提示词/runner/skill 副本、或核对回归时使用。
  完成前必须贴出变更前后的真实命令输出。
---

# 项目目标与测量（Loop-Engineering）

本仓库交付的是可移植的循环框架，不是某个业务应用。`main` 上没有应用服务器，也没有 `tests/min-loop/`。成功与否看：协议文本自洽、runner 判停可机械回归、分发副本与根目录一致、角色与事件流约束不被改写。

## 总指标

移植者把 `LOOP.md`、`protocol/`、`prompts/`（可选 `runner/`）复制到一个 git 项目后，LLM 能按事件流调度、验收、落地、回归，并且：

1. 中断后新会话只靠重放 `loop/events.jsonl` 就能接管；
2. `runner/` 只根据投影判停，不承担调度；
3. `skill/framework/` 部署出去的协议与根目录一致。

量化门槛：下面「必须全绿」的命令全部达到各自成功标准。任何一条失败，不得宣称完成。

## 硬规则

宣称完成之前，必须在同一环境重跑本文件列出的测量命令，并在回复里贴出：

- 变更前基线（可引用本节「基线记录」，若工作区已偏离基线则重跑）；
- 变更后的真实 stdout/stderr、退出码、通过/失败/跳过计数。

禁止用“应该能过”“逻辑上没问题”代替命令输出。某条命令因环境跑不了，必须写明缺什么、因此哪条成功标准未被验证。

## 子系统成功标准与测量命令

在仓库根目录执行。

### A. bash 驱动器判停解析（必须全绿）

成功标准：退出码 `0`；stdout 含 `all parser checks passed`；`ok` 计数 = 22；`FAIL` 计数 = 0。stderr 里出现 `错误: 无法识别的参数「--nope」` 是坏参数用例的预期输出，不算失败。

```bash
bash runner/test-parse.sh
LC_ALL=C bash runner/test-parse.sh
LC_ALL=C.UTF-8 bash runner/test-parse.sh
```

覆盖：`tick` 只取「项目」行分子、竖线状态为 `unknown`、`waiting_human` 同义词、CRLF 与全角冒号、`FINAL.md` 不压过 `running`、租约时间、权限开关与代数的参数顺序。对应 PR #2 修过的误判停。

### B. PowerShell 驱动器判停解析（有 pwsh 则必须全绿）

成功标准：退出码 `0`；stdout 含 `all parser checks passed`；`ok` 计数 = 15；`FAIL` 计数 = 0。

```bash
pwsh -NoProfile -File runner/test-parse.ps1
```

本脚本不覆盖 bash 侧的参数顺序用例，所以计数是 15 不是 22。没有 `pwsh` 时记为跳过，并写明未验证 Windows 判停解析。

### C. 分发副本与根目录一致（必须全绿）

成功标准：退出码 `0`，打印 `all skill/framework copies match root`。

```bash
fail=0
cmp -s LOOP.md skill/framework/LOOP.md || { echo "DIFF LOOP.md"; fail=1; }
for f in protocol/*.md; do
  b=$(basename "$f")
  cmp -s "$f" "skill/framework/protocol/$b" || { echo "DIFF protocol/$b"; fail=1; }
done
for f in prompts/*.md; do
  b=$(basename "$f")
  cmp -s "$f" "skill/framework/prompts/$b" || { echo "DIFF prompts/$b"; fail=1; }
done
for f in examples/*; do
  b=$(basename "$f")
  cmp -s "$f" "skill/framework/examples/$b" || { echo "DIFF examples/$b"; fail=1; }
done
if [[ $fail -eq 0 ]]; then echo "all skill/framework copies match root"; fi
exit $fail
```

依据：`skill/SKILL.md` 维护纪律。只改根目录或只改副本都算失败。

### D. 脚本编码（必须全绿）

成功标准：两个 ps1 `bom=True` 且 `crlf=0`；两个 sh `bom=False` 且 `crlf=0`。

```bash
python3 - <<'PY'
from pathlib import Path
ok = True
expect = {
    "runner/run-loop.ps1": True,
    "runner/test-parse.ps1": True,
    "runner/run-loop.sh": False,
    "runner/test-parse.sh": False,
}
for p, want_bom in expect.items():
    data = Path(p).read_bytes()
    bom = data.startswith(b"\xef\xbb\xbf")
    crlf = data.count(b"\r\n")
    print(f"{p}: bom={bom} crlf={crlf} lf={data.count(b'\n')}")
    if bom != want_bom or crlf != 0:
        ok = False
raise SystemExit(0 if ok else 1)
PY
```

依据：`runner/README.md`「编码须知」；PR #2 验证清单。

### E. 框架入口文件齐全（必须全绿）

成功标准：下列路径全部 `ok`，退出码 `0`。

```bash
fail=0
for f in LOOP.md README.md protocol/task-list-spec.md protocol/event-spec.md \
  protocol/handoff-spec.md protocol/meta-spec.md prompts/orchestrator.md \
  prompts/worker.md prompts/verifier.md prompts/meta-analyst.md \
  runner/run-loop.sh runner/run-loop.ps1 runner/test-parse.sh \
  runner/test-parse.ps1 skill/SKILL.md; do
  if [[ -f "$f" ]]; then echo "ok  $f"; else echo "MISSING $f"; fail=1; fi
done
exit $fail
```

### F. runner 在缺少 claude 时立即失败（本仓库开发机常见）

成功标准：未安装 `claude` 时，退出码 `1`，输出含 `未找到 claude CLI`。这证明驱动器不会在缺 CLI 时空转。若环境已安装 `claude`，不要为了这条去跑完整无人值守循环；改为 `command -v claude` 并注明跳过原因。

```bash
./runner/run-loop.sh; echo EXIT:$?
```

### G. CI 触发方式（只读核对）

成功标准：`.github/workflows/min-loop.yml` 的 `on` 只有 `workflow_dispatch`。不要为了验证而去 dispatch 该 workflow：`main` 上没有 `tests/min-loop/run-tests.sh`，手动跑也会失败；该脚本属于未合入的 `min-loop-v0`。

```bash
python3 - <<'PY'
from pathlib import Path
text = Path(".github/workflows/min-loop.yml").read_text()
print(text)
assert "workflow_dispatch" in text
assert "push:" not in text and "pull_request:" not in text and "schedule:" not in text
print("workflow is manual-only")
PY
```

### 明确不作为本仓库 main 的成功标准

- `bash tests/min-loop/run-tests.sh`：文件不在 `main`。
- 真正拉起 `claude -p "按 LOOP.md 继续"` 跑完一份 `TASKS.md`：依赖宿主 CLI 与目标项目，不是本框架仓库的单元回归。
- 把 runner 改成能解析任务并合并：这与 P1 冲突，见 `design-principles`。

## 基线记录

- 测量时间：2026-12-30
- 分支 / 提交：`main` @ `308d235`（`修正会让循环空合并、误判停或把回执写丢的缺口 (#2)`）
- 测量环境：Linux x86_64；`bash` 可用；测量前本机无 `pwsh`，为跑 B 安装了 PowerShell 7.4.6 到用户目录（未改仓库）；无 `claude` CLI；无 `shellcheck`；`git user.name` / `user.email` 已配置
- 跳过：`shellcheck runner/run-loop.sh runner/test-parse.sh`（命令不存在）；未 dispatch GitHub Actions；未跑不存在的 `tests/min-loop/run-tests.sh`

### A. `bash runner/test-parse.sh`（默认 locale、`LC_ALL=C`、`LC_ALL=C.UTF-8` 三次相同）

退出码：`0`  
通过 22 / 失败 0 / 跳过 0

```text
ok  tick numerator
ok  status running
ok  waiting-human
ok  waiting_human alias
ok  piped status is unknown
ok  finished status stays finished
ok  stale FINAL does not override running
ok  unreadable status ignores FINAL
ok  FINAL alone is finished
ok  nothing is fresh
ok  missing tick is -1
ok  crlf and fullwidth colon
ok  crlf tick
ok  lease epoch non-empty
ok  lease 无 is empty
ok  bad lease is empty
ok  flag alone keeps default generations
ok  flag alone switches perm
ok  generations before flag
ok  generations after flag
ok  default perm restored
ok  bad arg rejected
all parser checks passed
```

stderr 预期片段：

```text
错误: 无法识别的参数「--nope」。
用法: ./runner/run-loop.sh [最大拉起次数] [--dangerously-skip-permissions]
```

### B. `pwsh -NoProfile -File runner/test-parse.ps1`

PowerShell 7.4.6。退出码：`0`  
通过 15 / 失败 0 / 跳过 0

```text
ok  tick numerator
ok  status running
ok  waiting-human
ok  waiting_human alias
ok  piped status is unknown
ok  stale FINAL does not override running
ok  unreadable status ignores FINAL
ok  FINAL alone is finished
ok  nothing is fresh
ok  missing tick is -1
ok  fullwidth colon
ok  fullwidth tick
ok  lease epoch non-empty
ok  lease none is empty
ok  bad lease is empty
all parser checks passed
```

### C. 副本 cmp

退出码：`0`

```text
all skill/framework copies match root
```

### D. 编码

```text
runner/run-loop.ps1: bom=True crlf=0 lf=166
runner/test-parse.ps1: bom=True crlf=0 lf=67
runner/run-loop.sh: bom=False crlf=0 lf=214
runner/test-parse.sh: bom=False crlf=0 lf=82
```

### E. 入口文件

`LOOP.md`、`README.md`、四份 protocol、四份 prompts、四份 runner 脚本、`skill/SKILL.md` 全部 `ok`。

### F. 无 claude 时的 runner

退出码：`1`

```text
错误: 未找到 claude CLI, 驱动器无法拉起会话。
```

### G. workflow

`.github/workflows/min-loop.yml` 仅为 `workflow_dispatch`。`tests/min-loop/run-tests.sh` 在 `main` 上不存在。
