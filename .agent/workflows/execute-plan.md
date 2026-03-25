---
name: execute-plan
description: 执行实现计划
---

# 执行计划工作流

此工作流触发 `executing-plans` 或 `subagent-driven-development` skill 来执行计划。

## 触发条件

- 已有实现计划
- 准备开始编码

## 使用方法

告诉 AI："使用 subagent-driven-development 来执行这个计划"（推荐）
或："使用 executing-plans 来执行这个计划"

## 工作流程

**Subagent-Driven Development（推荐）:**
- 每个任务启动新的子代理
- 两阶段审查（规范合规性 + 代码质量）
- 快速迭代

**Executing Plans:**
- 批量执行任务
- 检查点审查

## 参考

详细说明请查看 `.agent/skills/subagent-driven-development/SKILL.md` 或 `.agent/skills/executing-plans/SKILL.md`
