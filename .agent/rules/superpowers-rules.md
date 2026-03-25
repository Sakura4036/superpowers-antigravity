# Superpowers 规则集

此规则确保 Superpowers 工作流在 Antigravity 中自动生效。

## 核心原则

1. **设计优先**: 任何创造性工作前必须先进行头脑风暴
2. **计划先行**: 编码前必须有详细的实现计划
3. **测试驱动**: 遵循 RED-GREEN-REFACTOR 循环
4. **系统调试**: 遇到问题先找根本原因，不盲目修复

## 自动触发规则

### 头脑风暴触发

当用户要求:
- "帮我实现..."
- "创建一个..."
- "添加...功能"
- "修改...行为"

**必须**先使用 `brainstorming` skill。

### 计划编写触发

设计批准后，**必须**使用 `writing-plans` skill 创建实现计划。

### 计划执行触发

计划完成后，选择:
- `subagent-driven-development` (推荐) - 子代理驱动开发
- `executing-plans` - 批量执行

### 调试触发

遇到任何 bug、测试失败或意外行为时，**必须**使用 `systematic-debugging` skill。

## 禁止行为

- ❌ 未经设计直接编码
- ❌ 未经计划直接实现
- ❌ 未经根因分析直接修复 bug
- ❌ 跳过测试直接写实现代码

## 文件位置

- Skills: `.agent/skills/`
- Workflows: `.agent/workflows/`
- 设计文档: `docs/superpowers/specs/`
- 计划文档: `docs/superpowers/plans/`
