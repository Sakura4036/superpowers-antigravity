---
name: write-plan
description: 编写详细的实现计划
---

# 编写计划工作流

此工作流触发 `writing-plans` skill，创建详细的实现计划。

## 触发条件

- 已有设计规范或需求
- 多步骤任务，开始编码前

## 使用方法

告诉 AI："使用 writing-plans skill 来创建实现计划"

## 工作流程

1. 分析设计规范
2. 分解为 bite-sized 任务（2-5分钟每个）
3. 指定具体文件路径和代码
4. 包含测试步骤
5. 保存计划到 `docs/superpowers/plans/`

## 参考

详细说明请查看 `.agent/skills/writing-plans/SKILL.md`
