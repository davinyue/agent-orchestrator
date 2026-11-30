# 将 Gemini 4 Hydrogen 模型推理深度调整为 Extra High

## 背景

当前 `agy` 分支中，所有引用 `Gemini 4 Hydrogen` 的预设目录、编排技能、安装脚本、使用指南与测试用例均使用 `High` 推理深度（`gemini-4-hydrogen-high` / `Gemini 4 Hydrogen (High)` / `HydrogenHigh`）。
用户要求将所有使用 `Gemini 4 Hydrogen` 的模型推理深度统一调整为 `Extra High`（`xhigh`）。

## 目标

1. 将两套预设目录重命名为 `profiles/NeonXHigh-HydrogenXHigh` 与 `profiles/NeonXHigh-HydrogenXHigh-max-2-subagents`。
2. 将 `AGENTS.md`、两套预设的 `SKILL.md`、`setup.sh`、`setup.ps1`、`README.md`、`guides/*` 及 `tests/*` 中所有 `Gemini 4 Hydrogen (High)` / `gemini-4-hydrogen-high` / `HydrogenHigh` 引用统一更新为 `Gemini 4 Hydrogen (Extra High)` / `Gemini 4 Hydrogen (XHigh)` / `gemini-4-hydrogen-xhigh` / `HydrogenXHigh`。
3. 保持 `.agents/agents/*.md` 中符合 Antigravity schema 的 `model: flash`（执行角色）与 `model: inherit`（`reviewer`）不变。

## 范围

- `profiles/NeonXHigh-HydrogenXHigh/` 与 `profiles/NeonXHigh-HydrogenXHigh-max-2-subagents/`
- `AGENTS.md`、`README.md`、`setup.sh`、`setup.ps1`
- `guides/full-orchestration.md`、`guides/low-concurrency.md`、`guides/complex-repo-work.md`、`guides/fast-iteration.md`、`guides/routine-coding.md`、`guides/token-usage.md`
- `tests/test_profiles.py`、`tests/test_token_usage.py`

## 非目标

- 不修改 `main` 分支，不自动推送远程。
- 不修改已归档的历史 `story/` 文件。
- 未经用户明确确认，不修改工作区之外的宿主机全局配置（如 `~/.gemini/config/`）。

## 关键设计

- 经核对 Antigravity 官方文档（`https://antigravity.google/docs/models.md` 与 `https://antigravity.google/docs/cli/commands/effort.md`），`Gemini 4 Hydrogen` 官方支持 `Extra`（`Extra High` / `xhigh`）推理深度，CLI 与 `/swarm` 精确模型标识为 `gemini-4-hydrogen-xhigh`。
- 在 `invoke_subagent` 与 `.agents/agents/*.md` 协议层维持合法枚举值 `flash`（执行角色）与 `inherit`（`reviewer`）；在预设命名、`/swarm` 精确锁模、CLI 命令及文档测试中统一使用 `gemini-4-hydrogen-xhigh` / `NeonXHigh-HydrogenXHigh`。

## 验收标准

- [x] 全仓（除历史 `story/` 与测试反向断言外）无残留 `HydrogenHigh`、`hydrogen-high`、`Hydrogen (High)`、`Hydrogen High` 引用。
- [x] `python3 -m unittest discover -s tests -v`（9/9）与 `sh -n setup.sh` 全部通过。
- [x] 全仓涉及文件均为 LF 换行。

## 任务清单

### 分析

- [x] 核验 Antigravity 官方 `Gemini 4 Hydrogen` 的 `Extra High` / `xhigh` 支持与模型标识
- [x] 扫描全仓所有 `hydrogen` 引用与影响范围

### 实施

- [x] 重命名两套预设目录为 `NeonXHigh-HydrogenXHigh` 与 `NeonXHigh-HydrogenXHigh-max-2-subagents`
- [x] 更新 `SKILL.md`、`AGENTS.md`、`setup.sh`、`setup.ps1`、`README.md` 与 `guides/*`
- [x] 更新 `tests/test_profiles.py` 与 `tests/test_token_usage.py`

### 验证

- [x] 运行 `python3 -m unittest discover -s tests -v`（9/9 通过）与 `sh -n setup.sh`（通过）
- [x] 执行全仓残留词扫描与 LF 换行检查（全部通过）

### 收尾

- [x] 更新当前进度、风险说明并归档为 `-done.md`

## 当前进度

全部修改、测试与一致性校验已完成，需求记录已归档为 `-done.md`。

## 风险与阻塞

- 当前 Linux 环境未安装 `pwsh`，`setup.ps1` 未做运行时测试，已与 `setup.sh` 逐行核对一致。
- `invoke_subagent` 与 `.agents/agents/*.md` 受 Antigravity schema 限制仅支持 `flash` / `inherit` / `pro` / `flash_lite` 层级枚举，精确 `gemini-4-hydrogen-xhigh` 仅在 `/swarm` 精确锁模或直接 CLI/App 会话生效。
- 本机工作区外的 `~/.gemini/config/skills/agy-orchestrator/SKILL.md` 仍保留旧版 `gemini-4-hydrogen-high` 副本，未越界修改，需用户确认或手动同步。
