# 农林废弃物基质化科研工作流

一个面向研究生的 Codex / DeepSeek Harness (DSH) Agent Skill，用于推进农林废弃物基质化利用研究，覆盖：

- 原料、预处理、堆肥与腐殖化基线梳理；
- 可证伪科学问题与竞争假设；
- 一次性腐熟产物和基质内原位持续腐殖化的差异化试验设计；
- 对照、取样、理化/生物学指标及统计模型；
- 腐熟度、EPS、腐殖质、微生物群落和基质-植物耦合的证据分析；
- 中英文综述、摘要、结果和讨论打磨；
- 数据、图表、猜想和创新点验证。

该 skill 强调证据边界，不编造文献、DOI、数据或统计结果，并把事实、推断、局限和待验证假设分开。

## 安装

将整个 `agriwaste-substrate-research` 目录放入 Codex 的 skills 目录：

```text
$CODEX_HOME/skills/agriwaste-substrate-research
```

如果未设置 `CODEX_HOME`，通常使用：

```text
~/.codex/skills/agriwaste-substrate-research
```

重新打开 Codex 或新建对话后，相关科研问题会自动匹配，也可以显式调用：

```text
$agriwaste-substrate-research 我用稻壳和牛粪堆肥30天制作番茄育苗基质，想验证持续腐殖化与EPS对根系生长的影响。
```

## 文件说明

- `SKILL.md`：触发范围、六阶段工作流、证据纪律和输出规范；
- `references/research-design-and-analysis.md`：试验设计、指标选择、统计与常见陷阱；
- `references/evidence-literature-and-writing.md`：检索式、证据矩阵、综述骨架及中英学术写作；
- `agents/openai.yaml`：Codex 界面名称、说明和默认调用提示。

## DeepSeek Harness（DSH）版本

仓库同时包含可直接安装的 DSH 目录包：[dsh/agriwaste-substrate-research](dsh/agriwaste-substrate-research)。

### 安装

复制到项目级技能目录：

``text
<projectRoot>/.dsh/skills/agriwaste-substrate-research
``

或复制到用户级技能目录：

``text
~/.dsh/skills/agriwaste-substrate-research
``

DSH 版包含官方支持的 whenToUse、disable-model-invocation 和 user-invocable 字段，并移除了仅由 Codex 使用的 gents/openai.yaml。

### 调用

``text
/agriwaste-substrate-research
``

也可以在输入 / 后从技能建议中选择；任务明确匹配时，模型也可自动加载该技能。
## 研究使用边界

该 skill 帮助形成和检查研究方案，不替代原始数据、统计分析复核、机构伦理/安全审查或正式同行评议。涉及具体文献、法规或标准时，应回到原始来源核实。
