# AgentCV Skill

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
![Version](https://img.shields.io/badge/Version-v0.2.0-blue.svg)
![Hermes Skill](https://img.shields.io/badge/Hermes%20Skill-Compliant-purple.svg)

Turn a static resume into an interactive personal career agent.

AgentCV Skill is a lightweight, GitHub-friendly skill for AI agents. It helps analyze resumes, generate optimized resume versions, improve career positioning, evaluate job/company fit, and prepare a shareable personal career agent profile.

中文一句话：把静态简历变成可交互的个人职业 Agent，让机会先理解你。

## Why this exists

Most resumes are static documents. They do not explain context, adapt to different audiences, or help companies and collaborators understand fit before a conversation.

AgentCV Skill turns resume material into a structured career agent profile that can answer questions such as:

- Who is this person?
- What are their strongest capabilities?
- What roles or industries fit them best?
- How should their resume be improved?
- Can you output a new optimized resume version directly?
- What risks or verification points should a recruiter check?
- How should a company, partner, or investor start a conversation with them?

## What it can do

1. Resume analysis
   - Extract positioning, capability tags, experience themes, strengths, risks, and missing evidence.

2. Optimized resume generation
   - Generate a rewritten, cleaner resume version from the original resume.
   - Preserve real facts and avoid fabricated metrics.
   - Produce delivery and public-safe variants when needed.

3. Resume optimization advice
   - Rewrite weak bullets for target roles using impact-oriented language.
   - Identify missing metrics and evidence to add.

4. Personal career agent generation
   - Convert resume content into a reusable personal-agent profile.

5. Job/company fit evaluation
   - Compare a personal profile with a job description or company need.

6. Agent-to-agent connection preparation
   - Generate capability-interface match notes, questions, and outreach messages before real human contact.

7. Batch comparison
   - Compare multiple resumes/candidates with a structured cross-candidate table.

## Quick start with Hermes Agent

After this repo is published, install with:

```bash
hermes skills install https://raw.githubusercontent.com/Brian-li322/agentcv-skill/main/SKILL.md
```

Then use it in a session:

```bash
hermes -s agentcv-skill
```

Example prompts:

```text
Use AgentCV Skill. Analyze this resume for an AI Product Lead role. Output career positioning, strengths, risks, resume improvements, and a public personal-agent summary.

[Paste resume here]
```

```text
Use AgentCV Skill. Optimize this resume and output a new delivery-ready resume version for a K12 AI education content lead role.

[Paste resume here]
```

```text
Use AgentCV Skill. Compare this resume with the following JD and output a fit report, risks, interview questions, and suggested outreach message.
```

## Repository structure

```text
agentcv-skill/
├── SKILL.md
├── README.md
├── examples/
│   ├── resume-example.md
│   ├── jd-example.md
│   └── output-example.md
├── prompts/
│   ├── resume-analysis.md
│   ├── resume-optimization.md
│   ├── career-agent-generation.md
│   ├── job-match.md
│   └── agent-to-agent-intro.md
├── templates/
│   ├── optimized-resume.md
│   ├── personal-agent-profile.md
│   ├── resume-analysis-report.md
│   └── match-report.md
└── references/
    ├── privacy-and-truthfulness.md
    ├── scoring-rubric.md
    └── optimization-guide.md
```

## Web product direction

This skill is the GitHub entry point for the broader AgentCV product.

The full web version will allow users to:

1. Import a resume.
2. Generate a personal career agent.
3. Optimize resume and positioning.
4. Output a new resume version for a target role.
5. Analyze industry and role fit.
6. Share a public personal-agent page.
7. Let personal agents, company agents, and job agents interact before real human connection.

## Output philosophy

AgentCV should be useful but honest:

- Do not fabricate experience.
- Distinguish verified facts, inferred potential, and verification gaps.
- Show strengths and risks together.
- Output a clean new resume when the user asks for optimization, not only suggestions.
- Protect sensitive personal information by default.
- Adapt tone for candidates, recruiters, companies, collaborators, investors, or public profile pages.

## Status

MVP skill draft: v0.2.0

Next:

- Publish GitHub repo.
- Add more examples across product, engineering, sales, consulting, education, and operations roles.
- Add public-safe resume/agent profile examples.
- Connect to the AgentCV web app.
