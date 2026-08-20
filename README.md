# sun-skills

用于开发和维护 AI Agent Skill 的项目，主要面向 Codex 及兼容 [Agent Skills](https://agentskills.io) 规范的智能体环境。

## 目录结构

```text
skills/
└── <skill-name>/
    ├── SKILL.md        # 必需：元数据与工作流指令
    ├── references/     # 可选：参考资料
    ├── assets/         # 可选：模板与静态资源
    └── scripts/        # 可选：辅助脚本
```

## Skill 列表

- **[coding-habits](skills/coding-habits/)** — 编写新代码、修改或重构现有代码、生成代码片段时触发，不限语言与框架。规则按编号维护：
  1. 默认不为单调用点、短小直白且无独立抽象价值的逻辑新建函数或方法；必要的业务抽象、接口契约和技术边界等场景除外，同时避免机械内联制造大方法。
- **[ask-when-unclear](skills/ask-when-unclear/)** — 任务目标或范围不清、需求有多种解释、或发现方案存在风险时，先说明问题、影响和替代方案，向用户确认后再执行。

## 开发约定

每个 Skill 应聚焦一个明确的用户目标，并在 `SKILL.md` 中定义名称、触发条件和执行步骤：

```markdown
---
name: example-skill
description: 说明该 Skill 的用途和触发条件。
---

1. 明确输入。
2. 执行工作流。
3. 输出结果。
```

- 保持职责单一，明确输入、输出和边界。
- 优先使用指令，仅在需要确定性处理时添加脚本。
- 提交前验证正确触发、误触发和异常输入场景。
- 本地测试时，将 Skill 放入 `.agents/skills/` 目录。

## 参考资料

- [OpenAI：Build skills](https://developers.openai.com/plugins/build/skills)
- [Agent Skills 规范](https://agentskills.io/specification)
