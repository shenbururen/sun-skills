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

- **[coding-habits](skills/coding-habits/)** 写代码、修复缺陷、重构或给出代码示例时，先保留约定行为，再选简单实现。
  1. 直白逻辑就近写，有实际复用、可读性收益或独立边界再拆分。
  2. 落实必要防护。极低概率的额外防护默认不加，建议添加时先说明依据和代价，获得确认。
  3. 所有路径都已保证同一约束且仍有效时，不重复校验。只补未覆盖的入口。
  4. 只在能处理失败的层捕获，限制错误种类和操作范围，避免误吞其他失败。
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

### 对照评测 coding-habits

用[四组编码任务](evals/coding-habits/evals.json)比较不同版本。每个模型分别在干净会话中加载一个版本，只提供 `prompt`，不要把验收条件发给被测模型。保持工具权限和输入一致，记录模型、版本和运行次数。根据 `expectations` 逐项检查实际输出，单独记录误吞错误、重复写入等行为回归，不按字数或函数数量评分。

## 参考资料

- [OpenAI：Build skills](https://developers.openai.com/plugins/build/skills)
- [Agent Skills 规范](https://agentskills.io/specification)
