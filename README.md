# Superpowers for Antigravity

[Superpowers](https://github.com/obra/superpowers) 工作流适配到 [Antigravity](https://antigravity.ai) 平台。

Superpowers 是一套完整的软件开发工作流，基于可组合的 "skills" 和初始指令，确保你的 AI 助手正确地使用它们。

## 适配说明

根据 [给 Antigravity 装上超级大脑](https://mp.weixin.qq.com/s/CY8x6Cg9Dpx8dekKbBxVYQ) 文章的指导，本仓库完成了以下适配：

| Superpowers (Claude Code) | Antigravity 适配 |
|---------------------------|------------------|
| `skills/`                 | `.agent/skills/` |
| `commands/`               | `.agent/workflows/` |
| 插件机制                  | `.agent/rules/` |

## 核心工作流

1. **brainstorming** - 编码前激活。通过提问提炼想法，探索替代方案，分段展示设计以验证。

2. **writing-plans** - 设计批准后激活。将工作分解为小块任务（每个2-5分钟），包含精确文件路径、完整代码、验证步骤。

3. **subagent-driven-development** / **executing-plans** - 有计划时激活。派遣子代理处理每个工程任务，检查并审查工作。

4. **test-driven-development** - 实现期间激活。强制执行 RED-GREEN-REFACTOR：先写失败测试，看失败，写最小代码，看通过，提交。

5. **requesting-code-review** - 任务间激活。对照计划审查，按严重程度报告问题。

6. **systematic-debugging** - 遇到 bug 时激活。四阶段根本原因分析流程。

## 使用方法

在 Antigravity 中，这些技能会自动触发。只需告诉 AI 你想做什么：

```
"帮我实现一个新功能"
"帮我调试这个问题"
"帮我规划这个任务"
```

AI 会自动遵循 Superpowers 工作流。

## 仓库结构

```
.agent/
├── skills/          # 14 个 Superpowers 技能
│   ├── brainstorming/
│   ├── writing-plans/
│   ├── subagent-driven-development/
│   ├── executing-plans/
│   ├── test-driven-development/
│   ├── systematic-debugging/
│   ├── requesting-code-review/
│   ├── receiving-code-review/
│   ├── using-git-worktrees/
│   ├── finishing-a-development-branch/
│   ├── dispatching-parallel-agents/
│   ├── verification-before-completion/
│   ├── using-superpowers/
│   └── writing-skills/
├── workflows/       # 3 个核心工作流入口
│   ├── brainstorm.md
│   ├── write-plan.md
│   └── execute-plan.md
└── rules/           # Antigravity 规则文件
    └── superpowers-rules.md
```

## 来源与许可

- 原始仓库: https://github.com/obra/superpowers
- 原作者: Jesse Vincent
- 许可: MIT License

## 相关链接

- [Superpowers 官方文档](https://github.com/obra/superpowers)
- [Antigravity 平台](https://antigravity.ai)
- [适配教程：给 Antigravity 装上超级大脑](https://mp.weixin.qq.com/s/CY8x6Cg9Dpx8dekKbBxVYQ)
