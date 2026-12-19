# 将除 Neon 外的执行模型统一调整为 Gemini Helium (XHigh)

## 背景

当前 `agy` 分支中，除根编排器与独立审查角色（`reviewer`）使用 `Gemini 4 Neon (Extra High)`（`gemini-4-neon-xhigh`）外，其余执行角色（`explorer`、`worker`、`tester`、`researcher`）、预设目录名、安装脚本、使用指南与测试样本均指向 `Gemini 4 Hydrogen (Extra High)`（`gemini-4-hydrogen-xhigh`）。
用户要求将除 Neon 模型之外的所有其他模型统一调整为 `Gemini Helium (XHigh)`（`gemini-helium-xhigh`），且明确要求 Neon / `NeonXHigh` 相关配置保持不变。

## 目标

1. 将两套预设目录重命名为 `profiles/NeonXHigh-HeliumXHigh` 与 `profiles/NeonXHigh-HeliumXHigh-max-2-subagents`。
2. 保持根编排器、`reviewer` 与 `cli/settings.json` 中的 Neon 模型配置不变（`Gemini 4 Neon (Extra High)` / `Gemini 4 Neon (XHigh)` / `gemini-4-neon-xhigh`）。
3. 将 `AGENTS.md`、两套预设的 `SKILL.md`、`setup.sh`、`setup.ps1`、`README.md`、`guides/*` 及 `tests/*` 中所有非 Neon 的模型引用统一调整为 `Gemini Helium (XHigh)` / `gemini-helium-xhigh` / `HeliumXHigh`。
4. 明确并同步各调用层机制：`.agents/agents/*.md` frontmatter 保持官方合法层级值（执行角色 `model: flash`、`reviewer` `model: inherit`）；`invoke_subagent` 默认传入精确模型 `Model="Gemini Helium (XHigh)"`（不支持精确枚举时回退 `flash`）；`/swarm` 精确锁模 `gemini-helium-xhigh`；`run_workflow` 维持层级参数 `model="flash"`。

## 范围

- `profiles/NeonXHigh-HeliumXHigh/` 与 `profiles/NeonXHigh-HeliumXHigh-max-2-subagents/`
- `AGENTS.md`、`README.md`、`setup.sh`、`setup.ps1`
- `guides/full-orchestration.md`、`guides/low-concurrency.md`、`guides/complex-repo-work.md`、`guides/fast-iteration.md`、`guides/routine-coding.md`、`guides/token-usage.md`
- `tests/test_profiles.py`、`tests/test_token_usage.py`

## 非目标

- 不修改任何 Neon 模型配置（根会话、`reviewer`、`cli/settings.json`）。
- 不修改 `main` 分支，不自动推送远程。
- 不修改已归档的历史 `story/*-done.md` 文件。
- 未经用户明确确认，不修改工作区之外的宿主机全局配置（如 `~/.gemini/config/`）。

## 关键设计

- 经核对 Antigravity 官方文档（`https://antigravity.google/docs/models.md`、`https://antigravity.google/docs/subagents.md`）与本机 `agy models` 输出：
  - 官方模型名为 **Gemini Helium**（不含 `4`），CLI 模型标识为 `gemini-helium-xhigh`，显示名及 `invoke_subagent` 精确模型枚举值为 `Gemini Helium (XHigh)`，支持 `Low` / `Medium` / `High` / `Extra`（`xhigh`）推理深度。
  - `.agents/agents/*.md` YAML frontmatter 的 `model` 字段在官方文档中定义为层级值（`inherit`、`flash`、`pro`），保持执行角色 `model: flash`、`reviewer` `model: inherit` 以避免加载校验风险。
  - `invoke_subagent` 的 `Model` 参数当前已原生支持 `"Gemini Helium (XHigh)"`（本次已通过 `worker` 与 `tester` 子代理实测验证），编排技能指导执行角色默认传 `Model="Gemini Helium (XHigh)"`（无精确枚举时回退 `"flash"`）。
  - `/swarm` 中执行角色锁定 `gemini-helium-xhigh`（`Gemini Helium (XHigh)`）；`run_workflow` 维持层级枚举 `model="flash"`。
- `tests/test_token_usage.py` 中由于按字典序排序模型列表，`"gemini-4-neon-xhigh"` 排在 `"gemini-helium-xhigh"` 之前，测试正则已同步更新为 `gemini-4-neon-xhigh, gemini-helium-xhigh`。

## 验收标准

- [x] 全仓（除历史 `story/*-done.md` 与测试反向断言外）无残留 `Hydrogen` / `hydrogen` 引用。
- [x] 所有 Neon 模型配置保持不变。
- [x] `python3 -m unittest discover -s tests -v`（10/10）与 `sh -n setup.sh` 全部通过。
- [x] `setup.sh` 与 `setup.ps1` 的预设选项、别名与输出一致，且所有涉及文件均为 LF 换行。
- [x] 独立代码审查无未解决的实质性缺陷（2 项低危改进建议已全部落地并复测通过）。

## 任务清单

### 分析

- [x] 核验 Antigravity 官方 `Gemini Helium` 名称、CLI ID（`gemini-helium-xhigh`）、显示名（`Gemini Helium (XHigh)`）及各编排层模型参数支持情况
- [x] 扫描全仓非 Neon 模型引用与影响范围

### 实施

- [x] 重命名两套预设目录为 `NeonXHigh-HeliumXHigh` 与 `NeonXHigh-HeliumXHigh-max-2-subagents`
- [x] 更新 `AGENTS.md`、两套 `SKILL.md`、`setup.sh` 与 `setup.ps1`
- [x] 更新 `README.md`、`guides/*`、`tests/test_profiles.py` 与 `tests/test_token_usage.py`

### 验证

- [x] 运行 `python3 -m unittest discover -s tests -v`（10/10 通过）与 `sh -n setup.sh`（通过）
- [x] 执行全仓残留词扫描与 LF 换行检查（全部通过）
- [x] 运行独立 `reviewer` 审查最终 diff，并落地两项低危改进建议后复测通过

### 收尾

- [x] 更新当前进度与剩余风险
- [x] 确认验收全部完成后将需求文件重命名为 `-done.md`

## 当前进度

全部代码与文档调整、独立审查、测试验证、一致性检查以及经用户确认后的宿主机全局配置（`~/.gemini/config/rules/agy-orchestrator.md` 与 `~/.gemini/config/skills/agy-orchestrator/SKILL.md`）同步已完成，需求记录已归档为 `-done.md`。

## 风险与阻塞

- 当前 Linux 环境未安装 `pwsh`，`setup.ps1` 未在 PowerShell 运行时执行，已通过静态单测校验与 `setup.sh` 逐项核对一致。
