# 工作区约定

本仓库是 DSH 的工作区仓库：`docs/agents/` 下放技能套件需要的仓库级配置，域文档与 ADR 按 `docs/agents/domain.md` 的规则消费。

## Agent skills

### Issue tracker

Issues and specs live as GitHub issues in `shushuran3/deepseek-workspace`, through the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

Five canonical triage roles, label strings equal to their names: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`; wayfinding uses the `wayfinder:*` family. See `docs/agents/triage-labels.md`.

### Domain docs

multi-context. See `docs/agents/domain.md`.
