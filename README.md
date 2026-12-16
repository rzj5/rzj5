# 👋 冉志坚 (rzj5)

> OSS maintainer · context-engineering tools

## 我在做什么

**contextlint** — 给 AI agent 指令文件（AGENTS.md / CLAUDE.md / SKILL.md / .cursorrules）做 lint 的零依赖 CLI。
在 agent 读错之前，抓出规则冲突、过时模型名、模糊措辞、缺命令等问题。

- npm：`npx @rzj5/contextlint .`
- 文档 / 源码 / 申请证据：https://github.com/rzj5/contextlint
- 5 分钟接入：https://github.com/rzj5/contextlint/blob/main/docs/ADOPT-IN-5-MINUTES.md
- 真实项目体检数据：https://github.com/rzj5/contextlint/blob/main/docs/REAL-WORLD-FINDINGS.md

## 现状

- 8 次发版至 v0.4.1，10 条规则，CI 跑绿，仓库自评 100/100
- 在 157k-star 项目 langflow 的真实缺陷上验证规则；20 个高星项目批量扫描
- 正在申请 Codex for Open Source，用于把维护流程自动化

联系：GitHub Issues 最佳。
