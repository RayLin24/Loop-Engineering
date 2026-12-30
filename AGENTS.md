# Loop-Engineering

纯提示词 + 文件协议的自主循环框架。入口是 [LOOP.md](LOOP.md)，设计说明见 [README.md](README.md)。

## 验证

在仓库根目录：

```bash
bash runner/test-parse.sh
pwsh -NoProfile -File runner/test-parse.ps1
```

改了 `LOOP.md`、`protocol/`、`prompts/` 或 `examples/` 时，同步 `skill/framework/` 后再跑上述命令。完整成功标准与基线见下方 project-goals。

## Agent Skills

- 方案取舍：[`.cursor/skills/design-principles/SKILL.md`](.cursor/skills/design-principles/SKILL.md) — 改协议、角色边界、runner 职责或比较两种设计时先读。
- 完成标准：[`.cursor/skills/project-goals/SKILL.md`](.cursor/skills/project-goals/SKILL.md) — 宣称完成前重跑测量命令，并贴出前后真实输出。
- 实证调研：[`.cursor/skills/empirical-research/SKILL.md`](.cursor/skills/empirical-research/SKILL.md) — 评估提议时走原则关 → 目标关 → 最小实测关，并按四段格式作答。
