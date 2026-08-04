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
