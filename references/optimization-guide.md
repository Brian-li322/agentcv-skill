---
name: agentcv-skill-optimization
description: "Optimization guide for agentcv-skill based on two real-world resume analysis sessions. Documents intent routing, risk grading rubric, output format constraints, and operational gaps found during live testing."
version: 0.1.0
author: "Claude + Brian"
license: MIT
metadata:
  agentcv:
    tags: [skill-optimization, resume-analysis, agentcv, skill-authoring, intent-routing]
    related_skills: [agentcv-skill, hermes-agent]
    status: "suggestion — not yet applied"
---

# AgentCV Skill 优化建议

基于对张雪竹（T0 级高管）和丁彤彤（教研组长）两份简历的完整实战略压测，总结以下优化方向。

## 优化概览

| 维度 | 当前评分 | 核心问题 | 优先级 |
|---|---|---|---|
| 框架完整性 | ⭐⭐⭐⭐ | 10 章输出 + 6 步工作流，覆盖全面 | — |
| 场景适配 | ⭐⭐⭐ | 缺少意图路由，所有场景走同一套 | 🔴 高 |
| 输出一致性 | ⭐⭐⭐ | 缺少格式约束和风险分级标准 | 🔴 高 |
| 可操作性 | ⭐⭐⭐ | 原则太抽象，缺少"怎么落实" | 🟡 中 |
| 差异化价值 | ⭐⭐ | "Agent-to-Agent"概念未落地 | 🟡 中 |

---

## 一、新增「意图路由」章节

### 问题

当前 SKILL.md 只有 6 步统一工作流，没有区分用户实际意图。实战中：

- "帮我看看这份简历"（深度分析）
- "评估和 XX 岗位的匹配度"（match report）
- "帮我优化简历措辞"（优化建议）

三种需求都走完整 10 章输出，导致信息冗余。

### 建议

在 Workflow 前增加 `## Intent routing` 章节：

```markdown
## Intent routing

根据用户输入关键词自动路由到对应模式：

| 关键词 | 触发模式 | 跳过章节 |
|---|---|---|
| "分析/看看/评估"（无具体岗位） | 完整分析 | — |
| "匹配/适合/岗位/投递" | 聚焦 match report | 公开介绍、简历优化（降级为附录） |
| "优化/改/润色" | 聚焦简历优化 | match report、Agent 匹配（降级为附录） |
| "对比/多个" | 批量对比模式 | 公开介绍（每份只出核心 6 章） |
```

**落地方式**：在第 1 步（Ask the user for resume text and target scenario）后插入意图判断，如用户未明确则主动追问：

> "你希望我做什么？A. 完整分析这份简历 B. 评估和某个岗位的匹配度 C. 优化简历措辞"
```

---

## 二、新增「风险分级 Rubric」

### 问题

实战中 🔴/🟡/⚠️ 分级是我凭经验做的，SKILL.md 没有标准。如果另一个模型跑同一份简历，风险评级可能完全不同。

### 建议

在 Output sections 后增加 `## Risk grading rubric`：

```markdown
## Risk grading rubric

| 等级 | 定义 | 触发条件 | 示例 |
|---|---|---|---|
| 🔴 高 | 影响录用决策的核心问题 | 经历矛盾/造假嫌疑/硬性条件不达标 | 学历与岗位要求不符 |
| 🟡 中 | 需要追问验证的疑点 | 空窗期未解释/数据未闭环/关键结果未交代 | "申请 SCD 牌照"未说批没批 |
| ⚠️ 低 | 不影响大局但面试可能被问 | 年龄/跳槽频率/行业切换/职能跨度 | 38 岁在部分公司有年龄偏好 |
| ✅ 无 | 信息充分验证，无风险点 | 简历自洽、数字闭环、结果可查 | — |

**使用规则**：
- 每个风险点必须匹配一个等级
- 🟡 中及以上风险必须在"建议追问"章节中出现
- 禁止使用模糊措辞（如"可能""或许"），必须明确写"是 XX 还是 YY"
```

---

## 三、新增「输出格式约束」

### 问题

当前 10 个输出章节只列了名字，没有格式约束。实战中：

- 经验时间线用了纯文本（但表格更清晰）
- 能力标签用了 `| 维度 | 标签 |` 格式（但没有标准）
- 适合岗位用了表格（但没有列宽/样式约定）

不同模型、不同简历可能导致输出风格迥异。

### 建议

为每个 output section 增加 `format` 声明：

```markdown
## Output format spec

| 章节 | 格式 | 说明 |
|---|---|---|
| Career positioning | 段落 + 一句总结 | 1 段定位描述 + 1 句核心卖点（用引号括起） |
| Capability tags | `| 维度 | 标签 |` 表格 | 6-8 个维度，每个维度 2-4 个标签 |
| Experience summary | 时间线列表 | 格式：`年份 —— 公司 → 职位（关键数据）` |
| Strengths | 编号列表 + 段落说明 | 5 条，每条 = 标题 + 2-3 句解释 |
| Risks and verification points | 3 列表格 | `| 风险点 | 严重程度 | 建议验证方式 |` |
| Resume optimization | 编号列表 | 5 条，每条直接可操作的修改建议 |
| Suitable roles and industries | 3 列表格 | `| 岗位 | 匹配度 | 理由 |` |
| Public introduction | 1 段纯文本 | 150-200 字，可复制粘贴，无敏感信息 |
| Suggested questions | 编号列表 | 4-5 条，模拟面试官/合作方会问的具体问题 |
| Agent-to-agent match notes | 分类列表 | 分"适合匹配的公司 Agent"和"不适合的 Agent"两组 |
```

**表格列宽约定**：
- 3 列表格：`70 | 25 | 80`（mm，A4 纸宽 190mm）
- 所有表格统一使用 `border=1` 全边框
```

---

## 四、增强「Operating Principles」落地性

### 问题

当前 5 条原则太抽象，没有告诉模型"怎么做"：

- "Separate verified facts from inferred potential" — 怎么区分？在哪里标记？
- "Protect private information by default" — 哪些算隐私？脱敏到什么程度？

### 建议

把每条原则补上落地方式：

```markdown
## Operating principles

### 1. Do not fabricate experience.
→ 所有结论必须有简历原文作为依据。
→ 如果简历没有明确说某个结果（如"SCD 牌照获批"），只能标记为"未交代"，不能推断。

### 2. Separate verified facts from inferred potential.
→ 简历里写了具体数字/排名/结果的 → 标记为 [已验证]
→ 从上下文推断的能力/特质 → 标记为 [推断]
→ 例如：
  - "2 个月内模型排名世界前 10" → [已验证]（简历原文有数字）
  - "说明获得高层持续信任" → [推断]（从 6 年 5 岗推导）

### 3. Highlight both strengths and risks.
→ 每条优势必须有对应风险（优势的反面就是风险）
→ 例如："AI 落地能力强" 的优势 → 风险是"如果离开这家公司，AI 工具链能否带走？"

### 4. Protect private information by default.
→ 公开介绍中移除：手机号/邮箱/具体年龄/具体薪资
→ 保留：姓名/学历/工作年限/核心成就

### 5. Adapt output to the audience.
→ 面试官场景 → 侧重"能做什么"（strengths + match）
→ 合作方场景 → 侧重"怎么合作"（workflow + agent match）
→ 投资人场景 → 侧重"壁垒和价值"（unique insights + market positioning）
```

---

## 五、落地「Agent-to-Agent 匹配」概念

### 问题

这是 SKILL.md 里最独特的概念，但实战中变成了"岗位推荐"的另一种说法，没有体现真正的 Agent 交互价值。

### 建议

把第 10 章改名为"跨 Agent 匹配洞察"，加入具体交互场景：

```markdown
## Agent-to-Agent matching（优化版）

不是单纯的岗位推荐，而是分析"这个人的能力标签可以被什么类型的公司 Agent 直接调用"。

### 匹配逻辑

1. 提取简历中的**可复用的技能资产**（如 300+ 解题方法、AI 课制作标准、OpenRouter 渠道经验）
2. 映射到**公司 Agent 的能力需求接口**（如课程引擎、模型分发渠道、教研产品化能力）
3. 分析**交互方式**：这个人的能力是通过什么方式输入到公司系统的？

### 输出格式

**适合匹配的公司 Agent 类型**（每项包含 Agent 类型 + 需求接口 + 交互方式）：
- AI 教育公司 Agent → 需求：教研产品化能力 → 交互：300+ 解题方法可被课程引擎直接调用
- AI 大模型公司 Agent → 需求：海外分发渠道 → 交互：OpenRouter 经验可被商业化团队直接复用

**不适合的 Agent 类型**（每项包含 Agent 类型 + 冲突原因）：
- 纯技术 CTO Agent → 冲突：无工程背景，能力接口不匹配
- 早中期创业公司 Agent → 冲突：习惯 80 人团队和亿级预算，不适应 10 人规模
```

---

## 六、其他小修小补

### 6.1 缺少"输出示例"

SKILL.md 全是指令，没有示例。建议在每个 output section 后加一个 `Example:` 块，用一份虚构简历展示完整输出格式。

### 6.2 缺少"批量处理"模式

用户说"对比这两份简历"时，当前 SKILL 没有批处理逻辑。建议增加：

```markdown
## Batch comparison mode（新增）

当用户提供 2+ 份简历时：

1. 每份独立生成 6 个核心章节（定位/标签/时间线/优势/风险/岗位）
2. 最后生成 1 份横向对比表（经验/能力/风险/匹配度的交叉对比）
3. 不做公开介绍和 Agent 匹配（单份分析时才出）
```

### 6.3 "Capability tags" 标签数量不够

实战中丁彤彤出了 6 个维度标签，张雪竹也出了 6 个。但现实中有候选人可能有 8-10 个能力维度。建议放松到 6-10 个。

### 6.4 缺少"受众切换"指令

第 9 章"建议追问"在面试官场景下有效，但如果用户是投资人/合作方，追问的问题类型完全不同。建议增加受众切换：

```markdown
## 建议追问（按受众切换）

- 面试官 → 追问数据闭环、风险点、团队协作（如当前输出）
- 投资人 → 追问壁垒、可复制性、市场天花板
- 合作方 → 追问协作模式、交付周期、已有资源
```

---

## 七、修改优先级与实施清单

| 序号 | 修改项 | 优先级 | 改动量 | 影响范围 |
|---|---|---|---|---|
| 1 | 新增 Intent routing | 🔴 高 | +15 行 | 第 1-2 步工作流 |
| 2 | 新增 Risk grading rubric | 🔴 高 | +10 行 | 第 8 章输出 |
| 3 | 新增 Output format spec | 🔴 高 | +15 行 | 全部输出章节 |
| 4 | 增强 Operating principles | 🟡 中 | +20 行 | 原则章节 |
| 5 | 落地 Agent-to-Agent 概念 | 🟡 中 | +10 行 | 第 10 章 |
| 6 | 新增输出示例 | 🟢 低 | +30 行 | 独立附录 |
| 7 | 新增批量处理模式 | 🟢 低 | +10 行 | 新增场景 |
| 8 | 新增受众切换指令 | 🟢 低 | +8 行 | 第 9 章 |