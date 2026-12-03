# Zhenyu 开发协作 (`zhenyu-dev-workflow`)

面向 AI Coding Agent 的通用协作 Skill，用于已有仓库的增量开发、事实核对式代码解释与分阶段 Review。

## 核心原则

- **先核对事实**：回答实现方式、数据流或问题归因前先读真实代码与调用链，区分本次改动、历史局限与真实改善。
- **最小化设计**：沿用当前仓库模式，不提前抽象，不追加冗余持久化状态。
- **分阶段推进与 Review 闭环**：每阶段开发验证 → 自动双轴 Review → 暂停交付等待确认后再推进下一阶段，默认不擅自 commit/push。
- **跨仓库保护与实事求是**：不覆盖既有工作区改动，明确区分已验证链路与未验证环节。

## 安装

通过 `skills` CLI 安装：

```bash
npx skills add jiuzaizhezheer/zhenyu-dev-workflow -g
```

或直接克隆到本地 skills 目录：

```bash
git clone https://github.com/jiuzaizhezheer/zhenyu-dev-workflow.git ~/.agents/skills/zhenyu-dev-workflow
```

## 依赖说明

多文件或新功能阶段的自动 Review 默认使用 `code-review` skill（双轴并行审查：Standards + Spec）：

- 上游地址：<https://github.com/mattpocock/skills/tree/main/skills/engineering/code-review>
- 安装命令：`npx skills add mattpocock/skills --skill code-review -g`
- 若新机器尚未安装，`SKILL.md` 已指引 Agent 先尝试安装该 skill；若受网络或环境限制无法下载，会自动降级为本地双轴对照审查。

## 目录结构

```text
.
├── SKILL.md           # Skill 主指令
├── agents/openai.yaml # Codex / OpenAI 兼容接口元信息
├── README.md
└── .gitignore
```
