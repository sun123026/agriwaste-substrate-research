# 农林废弃物基质化科研工作流（DSH 版）

这是面向 DeepSeek Harness（`dsh`）的目录包技能。它沿用六阶段科研工作流，并按 DSH 的本地 skill 格式增加了：

- `whenToUse` 自动匹配范围；
- `disable-model-invocation: false`，允许模型自动调用；
- `user-invocable: true`，允许用户从命令菜单或 `/name` 调用；
- DSH 专用的按需资源路由。

## 使用方式

在 DSH 中显式调用：

```text
/agriwaste-substrate-research
```

也可以在输入 `/` 后从技能建议中选择。任务明确涉及农林废弃物基质化、堆肥腐殖化、EPS、基质理化、微生物群落或基质-植物互作时，模型也可以自动加载该技能。

调用后直接补充研究素材，不必再次粘贴完整的原始工作流提示词：

```text
原料：
预处理或堆肥条件：
拟用作物与基质比例：
已有数据、图表或现象：
当前目标：
输出方式：只给框架 / 标准版 / 严谨学术版；简短 / 详细
```

## 安装位置

DSH 会扫描以下目录，优先级为项目级高于用户级：

```text
<projectRoot>/.dsh/skills/agriwaste-substrate-research
~/.dsh/skills/agriwaste-substrate-research
~/.agents/skills/agriwaste-substrate-research
```

本项目已提供可直接发现的项目级版本：

```text
.dsh/skills/agriwaste-substrate-research
```

如需全局使用，将整个技能目录复制到 `~/.dsh/skills/`。

## 文件结构

```text
agriwaste-substrate-research/
├── SKILL.md
├── README.md
└── references/
    ├── research-design-and-analysis.md
    └── evidence-literature-and-writing.md
```

本包不包含 `agents/openai.yaml`；该文件只用于 Codex 的界面配置，不属于 DSH skill 所需格式。
