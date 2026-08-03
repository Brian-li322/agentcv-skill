---
name: agentcv-skill
description: Transform a static resume into an interactive personal career agent for resume analysis, resume optimization, optimized resume generation, career positioning, industry/job fit, and agent-to-agent talent matching.
version: 0.2.0
author: AgentCV
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [resume, career, recruiting, personal-agent, talent, job-match, agent-to-agent, resume-optimization]
---

# AgentCV Skill

Use this skill when a user wants to analyze a resume, optimize a resume, generate a new improved resume version, create a personal career agent, compare a person with a role/company, or prepare an agent-to-agent talent connection.

Core positioning:

> AgentCV turns a static resume into an interactive personal career agent.

中文定位：

> 把静态简历变成可交互的个人职业 Agent，让机会先理解你。

## When to use

Use this skill for:

- Resume/CV analysis.
- Resume optimization for a target role.
- Generating a rewritten, improved resume version from the original resume.
- Personal bio or profile rewriting.
- Career positioning and capability tagging.
- Job description matching.
- Recruiter/company-facing candidate summaries.
- Public personal-agent page summaries.
- Agent-to-agent introduction or match notes.
- Comparing multiple resumes or candidates.

Do not use it for:

- Inventing experience the user does not have.
- Automatically applying to jobs without explicit user authorization.
- Sharing private resume details publicly without a redaction pass.
- Legal, immigration, or employment-law advice beyond general writing support.

## Intent routing

Route the task by user intent before generating output. If the intent is clear, do not ask unnecessary clarifying questions. If the intent materially changes the output and is unclear, ask one concise multiple-choice clarification.

| User intent / keywords | Mode | Default output |
|---|---|---|
| “分析 / 看看 / 审视 / 评估这份简历” without a concrete JD | Full resume analysis | Structured analysis report + risks + optimization suggestions |
| “优化 / 改一版 / 润色 / 生成新版简历 / 输出新版本简历” | Optimized resume generation | A rewritten resume ready for editing or delivery, plus short change notes |
| “匹配 / 适合 / 岗位 / JD / 投递 / 公司” | Job/company fit | Fit report, match score, risks, interview questions, outreach message |
| “个人 Agent / 分享页 / 公开介绍 / public profile” | Personal career agent profile | Public-safe agent profile + private verification notes |
| “对比 / 多个 / 排序 / 哪个更适合” | Batch comparison | Per-resume core facts + cross-candidate comparison table |
| “Agent 对 Agent / 公司 Agent / 岗位 Agent” | Agent-to-agent matching | Capability assets, required interfaces, connection fit, first message |

Default rule: if the user simply provides a resume and asks to “look at it,” run Full resume analysis. If the user asks to “update / optimize / output a new version,” generate the improved resume as a first-class deliverable, not only suggestions.

## Inputs to request

Ask only for missing information that materially changes the output. Otherwise proceed with reasonable assumptions and label them.

Recommended input fields:

1. Resume text, personal introduction, or local resume file/folder.
2. Target role, company type, or industry.
3. Audience: self, recruiter, company, investor, partner, public page.
4. Desired language and tone.
5. Privacy preference: private analysis, delivery resume, or public-shareable summary.
6. Optional job description or company profile.

## Default workflow

1. Parse the resume into structured career facts.
2. Determine intent route and output mode.
3. Extract career positioning and capability tags.
4. Identify strengths, evidence, risks, and missing proof.
5. Generate resume optimization suggestions.
6. If optimization/new version is requested, generate a rewritten resume using only supported facts.
7. If a target role/JD is provided, evaluate fit and generate match notes.
8. Generate a personal career agent profile when requested or useful.
9. If public sharing is requested, perform a privacy and truthfulness redaction pass.
10. Output in the requested format; default to concise Markdown.

## Evidence labels

Separate facts from interpretation in every analysis.

Use these labels when needed:

- `[已验证]`: stated directly in the resume or provided materials.
- `[推断]`: inferred from resume facts; useful but not guaranteed.
- `[待核验]`: important claim, metric, result, date, responsibility, or achievement that needs confirmation.
- `[缺失指标]`: a useful metric is missing; ask for scale, before/after change, or business impact.

Do not convert inferred claims into facts. Do not fabricate dates, titles, employers, metrics, degrees, awards, reporting lines, or outcomes.

## Risk grading rubric

| Level | Definition | Typical triggers | Required handling |
|---|---|---|---|
| 🔴 High | Could materially affect hiring, trust, or role fit | Timeline conflict, unsupported seniority, hard requirement mismatch, suspected exaggeration, major missing result for a senior role | Put in risks table and suggested verification questions |
| 🟡 Medium | Needs follow-up before decision | Missing business outcome, unclear ownership, unexplained gap, broad claim without evidence, unclear AI/tool depth | Put in risks table and suggested verification questions |
| ⚠️ Low | May be asked but does not block evaluation | Minor format issue, broad wording, industry transition, age/seniority preference, missing optional metric | Mention with improvement suggestion |
| ✅ None | No meaningful risk found from available materials | Evidence is direct, timeline is coherent, scope/result is clear | No action required |

Use cautious language for uncertain items: “可能 / 推断 / 需核验” is allowed, but the uncertainty must be explicit.

## Career fact extraction schema

Extract and preserve:

- Name or display name.
- Current/target role.
- Industries.
- Education.
- Work experience.
- Projects.
- Skills.
- Tools/platforms.
- Business outcomes.
- Metrics and evidence.
- Career goals.
- Preferences and constraints.
- Open questions needing user confirmation.

## Output format spec

Prefer stable formats so other agents and downstream tools can reuse the output.

| Section | Format | Notes |
|---|---|---|
| Career positioning | Paragraph + one-line summary | Clear target role and core value |
| Capability tags | Table or grouped bullets | 6-10 dimensions, each with 2-4 tags |
| Experience summary | Timeline list | `Years — Company → Role (key evidence)` |
| Strengths | Table | `Strength / Evidence / Better expression` |
| Risks | Table | `Risk / Level / Why it matters / How to verify or fix` |
| Resume optimization | Numbered list | Directly actionable edits |
| Optimized resume | Resume-style Markdown | Ready to paste into a resume editor or export to PDF |
| Fit report | Tables + final recommendation | Match score should be a rounded range if evidence is weak |
| Public introduction | Plain paragraph | 50-word and 150-word public-safe variants |
| Agent-to-agent matching | Classified bullets | Suitable company/job agents, unsuitable agents, first message |

## Resume analysis output

Use this structure by default for full analysis:

```markdown
# Resume Analysis

## 0. Conclusion first

## 1. One-line positioning

## 2. Structured career facts

## 3. Capability tags

## 4. Strengths with evidence

| Strength | Evidence from resume | How to express it better |
|---|---|---|

## 5. Risks / gaps / verification points

| Risk | Level | Why it matters | How to fix or verify |
|---|---|---|---|

## 6. Resume optimization suggestions

## 7. Suitable roles and industries

## 8. Recommended public personal-agent summary

## 9. Questions to ask next
```

## Optimized resume generation mode

Use this mode when the user asks to “优化简历”, “改一版”, “润色”, “输出新版本简历”, “生成投递版简历”, or similar.

The deliverable is a rewritten resume, not only advice.

### Rules

1. Preserve true facts from the original resume.
2. Do not invent metrics, employers, titles, dates, reporting lines, degrees, certificates, awards, or business results.
3. Upgrade wording from duties to impact, but only within supported evidence.
4. If an important metric is missing, either omit it or add a clearly labelled note such as `待补充：续班率 / 完课率 / 转化率` outside the final delivery resume.
5. Separate the final resume from change notes. The final resume should be clean and directly usable.
6. Generate two variants when privacy matters:
   - `投递版`: may keep phone/email if present and useful.
   - `公开版`: must remove phone, email, ID, address, salary, private reporting lines, and sensitive personal details.
7. Treat the rewritten resume as a first-class artifact. For local-file tasks, save at least one Markdown file named like `候选人-优化版-AgentCV.md`; when PDF tooling is available, also export `候选人-优化版-AgentCV.pdf`.
8. If the user specifies an output folder, write all generated reports, optimized resumes, packages, and completion notes under that folder instead of scattering files next to the source resume.

### Default optimized resume structure

```markdown
# Candidate Name

**Target role:** ...
**Core tags:** ...

## Professional Summary

## Core Strengths

## Work Experience

### Company | Role
**Dates**
- Bullet rewritten as Context → Action → Result / Scope → Transferable capability.
- Use metrics from the original resume only.

## Selected Projects / Methodology Assets

## Skills

## Education

## Certificates / Languages

## Optional: Portfolio materials to prepare
```

### Resume bullet rewrite pattern

Rewrite weak bullets into:

`Context → Task → Action → Result or scope → Transferable capability`

Prefer:

- Specific ownership.
- Business outcome.
- Quantified impact when available.
- Scope: users, revenue, team, region, systems, data volume, operational complexity.
- Tool or method only when it strengthens credibility.

Avoid:

- Empty adjectives such as excellent, strong, passionate without evidence.
- Overclaiming leadership when the resume only shows participation.
- Unsupported seniority inflation.
- Making up metrics.

If metrics are missing, write change notes separately:

> Metric needed: add scale, before/after change, or business impact if available.

## Personal career agent profile

Generate a reusable profile that can answer third-party questions without exposing private data.

Default structure:

```markdown
# Personal Career Agent Profile

## Public positioning

## What this person does best

## Experience themes

## Capability tags

## Suitable opportunities

## Collaboration style inferred from resume

## Evidence-backed strengths

## Risks and questions to verify

## What this agent can answer

## Public introduction, 50 words

## Public introduction, 150 words

## Private notes, not for public sharing
```

## Job/company fit report

When a JD, company profile, or recruiter requirement is provided, output:

```markdown
# Fit Report

## Match score

Use a 0-100 score with short explanation. Do not over-precision; use ranges if evidence is weak.

## Must-have fit

| Requirement | Evidence | Fit | Risk |
|---|---|---|---|

## Nice-to-have fit

## Candidate advantages

## Candidate risks

## Interview questions to verify

## Suggested outreach message

## Final recommendation

Choose one: Strongly recommend / Recommend with checks / Unclear / Not recommended.
```

## Agent-to-agent matching mode

Agent-to-agent matching is not just job recommendation. It analyzes what reusable capability assets from the personal agent can be called by company, job, recruiter, or collaborator agents.

Output:

1. Personal agent goals and constraints.
2. Reusable capability assets.
3. Suitable company/job agent types.
4. Capability interface: what the other agent needs and how this person can contribute.
5. Unsuitable agent types and mismatch reasons.
6. Questions before connection.
7. Suggested first message.
8. Whether to establish a real human link.

## Batch comparison mode

When the user provides 2+ resumes:

1. Extract each resume independently.
2. For each candidate, output six core sections only: positioning, tags, timeline, strengths, risks, suitable roles.
3. Generate a cross-candidate comparison table: experience, capability, evidence strength, risk level, match score, suggested next step.
4. Do not generate full public agent profiles for every candidate unless explicitly requested.

## Audience adaptation

Adapt emphasis by audience:

| Audience | Emphasis | Question style |
|---|---|---|
| Candidate / self | Positioning, optimization, next actions | What to improve and what evidence to add |
| Recruiter | Fit, risk, shortlist decision | Whether to interview and what to verify |
| Interviewer | Evidence, depth, ownership | Specific probing questions |
| Company / hiring manager | Business contribution and role fit | How this person creates value in the team |
| Investor / partner | Scarcity, leverage, repeatability | What is unique, scalable, or strategic |
| Public page | Safe value proposition | Clear intro without private details |

## Privacy and truthfulness rules

Before creating any public-facing profile:

1. Remove phone, email, ID numbers, address, salary, family details, and private employer details unless explicitly allowed.
2. Separate facts from interpretation.
3. Mark uncertain claims as inferred.
4. Do not reveal hidden job-search intent unless the user asks for it.
5. Do not imply endorsement by past employers.
6. Do not fabricate dates, titles, metrics, degrees, awards, or company names.
7. For public versions, remove private reporting-line names unless explicitly permitted.

See `references/privacy-and-truthfulness.md` for the expanded checklist.

## Scoring rubric

Use these dimensions for match scoring:

- Role capability fit: 30%
- Industry/domain fit: 20%
- Evidence strength: 20%
- Seniority/scope fit: 15%
- Motivation/preference fit: 10%
- Risk level: -0 to -20 adjustment

See `references/scoring-rubric.md` for details.

## Tone defaults

For Chinese users, default to concise Chinese business style:

- 结论先行。
- 优势和风险都说。
- 少空话，多可执行建议。
- 输出能直接用于简历、沟通、招聘判断或个人主页。

For English users, default to concise professional English.

## Local resume file workflow

When the user points to a local resume file or folder, act on the file rather than asking them to paste the resume.

1. Search the specified folder for the named candidate/resume file.
2. If the resume is a PDF, extract text first with `pdftotext -layout` when available; otherwise use a Python PDF extractor.
3. Preserve the source file path in the report.
4. Review the extracted text before analysis and flag extraction problems if the text is incomplete or garbled.
5. Resolve the output directory:
   - If the user specifies an output folder, use that folder for every generated document and package.
   - Otherwise save next to the source resume.
6. Produce a chat summary and Markdown report in the resolved output directory.
7. If the user requests an optimized new resume version, produce the actual rewritten resume, not only suggestions. Save `候选人-优化版-AgentCV.md`; optionally also save `候选人-优化版-AgentCV.pdf`, `候选人-优化版-AgentCV.html`, or `.docx` when tooling is available.
8. Keep change notes separate from the clean resume. Suggested file names:
   - `候选人-AgentCV审视报告.md`
   - `候选人-优化版-AgentCV.md`
   - `候选人-优化版-AgentCV-修改说明.md`
   - `候选人-公开版-AgentCV.md`
   - `任务完成情况-AgentCV.md`
9. For Chinese recruiting/resume-review use cases, default report sections are: conclusion first, one-line positioning, structured facts, capability tags, strengths with evidence, risks/gaps/verification points, rewrite examples, suitable roles, public personal-agent profile, interview verification questions, and next actions.
10. Public-facing summaries must redact phone, email, ID numbers, address, salary, family details, and private reporting-line details unless the user explicitly asks to keep them.
11. Verify written outputs by reading them back or confirming path, size/line count, key headings, and package hashes before reporting completion.

## Final check before answering

- Did you preserve real facts?
- Did you avoid inventing metrics or experience?
- Did you identify missing evidence?
- Did you separate private analysis from public summary?
- Did you route to the right intent mode?
- If the user asked for a new resume version, did you output the actual rewritten resume rather than only advice?
- Did you provide next actions?
