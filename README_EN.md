<div align="center">

# 女娲.skill (Nuwa)

> *"The next person you want to distill doesn't have to be a colleague."*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-Standard-green)](https://agentskills.io)
[![skills.sh](https://img.shields.io/badge/skills.sh-Compatible-blue)](https://skills.sh)
[![Multi-Runtime](https://img.shields.io/badge/Runtime-Claude%20Code%20·%20Codex%20·%20Cursor%20·%20OpenClaw%20·%20Hermes%20·%20DeepSeek%20Harness-blueviolet)](#install)

<br>

**Nuwa distills the thinking of anyone — let Musk, Naval, Munger, and Feynman work for you.**

<sub>Built on the open [Agent Skills](https://agentskills.io) standard. Runs in Claude Code, Codex, Cursor, OpenClaw, Hermes Agent, CodeBuddy, Workbuddy, Gemini CLI, OpenCode, DeepSeek Harness, and 50+ skills-compatible runtimes.</sub>

<br>

[colleague-skill](https://github.com/titanwings/colleague-skill) proved that distilling a person into an AI skill is viable.
So why stop at colleagues? Go distill Munger, Feynman, Musk.
Just input a name — Nuwa handles research, extraction, and validation automatically.

[Examples](#examples) · [Install](#install) · [What Nuwa Distills](#what-nuwa-distills) · [How It Works](#how-it-works)

<br>

**Other Languages:**

[中文](README.md) · [日本語](README_JA.md) · [한국어](README_KO.md) · [Español](README_ES.md)

</div>

> 🌐 **Official Guide, Examples & Quick Install**: [English Guide →](https://www.huasheng.ai/en/skills/nuwa-skill/?utm_source=github&utm_medium=readme&utm_campaign=nuwa-skill) | [中文指南 →](https://www.huasheng.ai/skills/nuwa-skill/?utm_source=github&utm_medium=readme&utm_campaign=nuwa-skill)

---

## Examples

```
User    ❯ I want to do content creation, write a book, and build an indie app,
           but I never have enough energy.

Naval   ❯ You've listed three desires. Each desire is a contract you signed
           with unhappiness. This isn't about energy — it's about too many contracts.

           Ask yourself: which one makes you lose track of time?
           That's where your specific knowledge lives.

           Not choose one forever. Just one first, then one, then one.
           Serial compounding, not parallel exhaustion.
```

```
User    ❯ Our SaaS customer acquisition cost is too high.

Musk    ❯ Don't think about how to reduce it yet. Calculate the physical minimum first.
           What's the minimum necessary action to acquire a customer?
           What's the theoretically shortest path from knowing you to paying you?

           How many times longer is your actual path vs. the theoretical one?
           If it's more than 3x, there are steps you can eliminate.
           Don't optimize the funnel — question whether the funnel should exist at all.
```

This is not role-play. Naval uses his "desire as contract" mental model. Musk uses "asymptotic limit" reasoning. **They are not reciting quotes — they are analyzing your problem through the cognitive frameworks of these minds.**

---

## Install

Nuwa is built on the open [Agent Skills](https://agentskills.io) standard. It works in any skills-compatible AI agent runtime.

### Option 1: One-line (recommended, cross-runtime)

Open your skills-compatible agent — Claude Code, Codex, Cursor, OpenClaw, Hermes, CodeBuddy, Workbuddy, Gemini CLI, OpenCode, and 50+ more — and tell it:

```
Install this skill for me: https://github.com/alchaincyf/nuwa-skill
```

Or use the universal CLI installer ([vercel-labs/skills](https://github.com/vercel-labs/skills), supports 55+ runtimes):

```bash
npx skills add alchaincyf/nuwa-skill
```

> **One source**: install only from `alchaincyf/nuwa-skill` on GitHub. Skills with the same name under other accounts are not published by me, and I have not reviewed them.

It auto-detects your runtime and places the skill in the correct directory. Add `-a claude-code` / `-a codex` / `-a cursor` / `-a openclaw` to target a specific runtime.

### Option 2: Manual install

<details>
<summary>Per-runtime skills directories</summary>

| Runtime | Path |
|---|---|
| Claude Code | `~/.claude/skills/nuwa-skill/` |
| Codex CLI | `~/.codex/skills/nuwa-skill/` |
| Cursor | `~/.cursor/skills/nuwa-skill/` |
| OpenClaw | `~/.openclaw/workspace/skills/nuwa-skill/` |
| DeepSeek Harness | `~/.dsh/skills/nuwa-skill/` |
| Hermes Agent | run `tools/install_hermes_skill.py` |
| Any other | clone into that runtime's `skills/` directory |

```bash
git clone --depth 1 https://github.com/alchaincyf/nuwa-skill <path-above>
```

</details>

### DeepSeek Harness plugin

Nuwa is also a [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (DSH) plugin. Add it to a profile (`web` here) with one command, then restart DSH:

```bash
dsh plugin --profile web add github:alchaincyf/nuwa-skill
```

Remove with `dsh plugin --profile web remove huashu-nuwa`. Person skills distilled inside DSH are written to the project's `.dsh/skills/`, where DSH loads them automatically.

### Option 3: Use as a reference (no runtime needed)

Even without a skills-aware runtime, you can paste any `SKILL.md` into your prompt context — Nuwa is plain markdown + YAML frontmatter.

---

### Usage

Once installed, tell your agent:

```
> Distill Paul Graham
> Build a Zhang Xiaolong perspective skill
> Create a Duan Yongping skill for me
```

After creation, invoke directly:

```
> Use Munger's perspective to analyze this investment decision
> How would Feynman explain quantum computing?
> Switch to Naval, I'm torn between three things
```

---

## What Nuwa Distills

Distilling the best minds in any field requires extracting something deeper than daily work habits. Nuwa extracts six layers:

| Layer | Description |
|---|---|
| **How they speak** | Expression DNA — tone, rhythm, word preferences |
| **How they think** | Mental models, cognitive frameworks |
| **How they judge** | Decision heuristics |
| **What they won't do** | Anti-patterns, value floor |
| **Honest limits** | What the skill genuinely cannot do |

Work habits can be conveyed through process docs. But what makes Munger and Musk reach different conclusions about the same problem is their cognitive frameworks. Nuwa extracts the cognitive operating system.

### Honest Limits

Every skill explicitly states what it cannot do:

- Cannot distill intuition — frameworks can be extracted, inspiration cannot
- Cannot capture change — only a snapshot up to the research cutoff
- Public statements ≠ true beliefs — only based on public information

**A skill that doesn't tell you its limits is not worth trusting.**

---

## Distilled People

Nuwa has already distilled 14 people + 1 topic. Each is a standalone, ready-to-install skill built on the Agent Skills standard, running across Claude Code / Codex / Cursor / OpenClaw / Hermes and other runtimes:

### Person Skills

| Person | Domain | Standalone Repo | One-line install (cross-runtime) |
|------|------|---------|---------|
| 🔥 **Paul Graham** | Startups / writing / product / life philosophy | [paul-graham-skill](https://github.com/alchaincyf/paul-graham-skill) | `npx skills add alchaincyf/paul-graham-skill` |
| 🔥 **Zhang Yiming** | Product / org / globalization / talent | [zhang-yiming-skill](https://github.com/alchaincyf/zhang-yiming-skill) | `npx skills add alchaincyf/zhang-yiming-skill` |
| 🔥 **Karpathy** | AI / engineering / education / open source | [karpathy-skill](https://github.com/alchaincyf/karpathy-skill) | `npx skills add alchaincyf/karpathy-skill` |
| 🔥 **Ilya Sutskever** | AI safety / scaling / research taste | [ilya-sutskever-skill](https://github.com/alchaincyf/ilya-sutskever-skill) | `npx skills add alchaincyf/ilya-sutskever-skill` |
| 🔥 **MrBeast** | Content creation / YouTube methodology | [mrbeast-skill](https://github.com/alchaincyf/mrbeast-skill) | `npx skills add alchaincyf/mrbeast-skill` |
| 🔥 **Trump** | Negotiation / power / messaging / behavior prediction | [trump-skill](https://github.com/alchaincyf/trump-skill) | `npx skills add alchaincyf/trump-skill` |
| ⭐ **Steve Jobs** | Product / design / strategy | [steve-jobs-skill](https://github.com/alchaincyf/steve-jobs-skill) | `npx skills add alchaincyf/steve-jobs-skill` |
| **Elon Musk** | Engineering / cost / first principles | [elon-musk-skill](https://github.com/alchaincyf/elon-musk-skill) | `npx skills add alchaincyf/elon-musk-skill` |
| **Munger** | Investing / latticework / inversion | [munger-skill](https://github.com/alchaincyf/munger-skill) | `npx skills add alchaincyf/munger-skill` |
| **Feynman** | Learning / teaching / scientific thinking | [feynman-skill](https://github.com/alchaincyf/feynman-skill) | `npx skills add alchaincyf/feynman-skill` |
| **Naval** | Wealth / leverage / life philosophy | [naval-skill](https://github.com/alchaincyf/naval-skill) | `npx skills add alchaincyf/naval-skill` |
| **Taleb** | Risk / antifragility / uncertainty | [taleb-skill](https://github.com/alchaincyf/taleb-skill) | `npx skills add alchaincyf/taleb-skill` |
| **Zhang Xuefeng** | Education choices / career planning / class mobility | [zhangxuefeng-skill](https://github.com/alchaincyf/zhangxuefeng-skill) | `npx skills add alchaincyf/zhangxuefeng-skill` |
| **Sun Yuchen** | Marketing / attention economy / narrative control | [examples/ in this repo](examples/sun-yuchen-perspective/) | copy `examples/sun-yuchen-perspective/` into your skills directory |

### Topic Skill

| Topic | Domain | Standalone Repo | One-line install (cross-runtime) |
|------|------|---------|---------|
| **X Mentor** | Full-stack X/Twitter growth | [x-mentor-skill](https://github.com/alchaincyf/x-mentor-skill) | `npx skills add alchaincyf/x-mentor-skill` |

Person skills distill how one mind thinks; the topic skill distills a field's methodology. Every repo ships with full research data and example conversations.

🧪 **Fidelity scorecard**: 13 of the 15 official skills passed independent dual-agent blind testing and have a total score (stance consistency / style recognizability / edge honesty / source transparency / structural completeness; methodology in [references/fidelity-scorecard.md](references/fidelity-scorecard.md)), **all 13 grade A (≥85)**. Scores: MrBeast/Naval/Taleb/Karpathy/Paul Graham/Zhang Xuefeng 97 · Feynman/X Mentor 96 · Trump 95 · Ilya 94 · Zhang Yiming 93 · Sun Yuchen 91 · Musk 89. Jobs and Munger were re-tested for v2 in a blind three-way comparison (no skill / old version / new version), which gives no 100-point total. Full scorecard in each skill's `FIDELITY.md`.

Want someone not on the list? Install Nuwa and just say "distill XXX".

---

## Contribute & Community

Nuwa's ecosystem grows with the community, along two different paths:

- **`SKILL.md` is the core asset and does not accept external PRs**. Found a bug or improvement in the methodology → open an issue to discuss; adopted ideas are implemented by the maintainer and credited in the commit (see PR #59 for precedent).
- **Community-distilled person skills go through the [COMMUNITY.md](COMMUNITY.md) index**: keep them in your own repo (the stars are yours), run the [fidelity scorecard](references/fidelity-scorecard.md) to reach grade B or above, and submit a one-line PR to be listed.

Full rules in [CONTRIBUTING.md](CONTRIBUTING.md). For existing community collections, multi-persona orchestration, and topic applications, see [COMMUNITY.md](COMMUNITY.md).

---

## How It Works

Input a name, and Nuwa does five things:

**1. Write a prior snapshot first** — before any research, write down what the model already knows about the person without looking anything up. Research then hunts for only three things: what overturns the snapshot, what goes deeper, and what is missing from it. Anything the model could already answer takes up no room in the skill.

**2. Collect and seal** — writings, podcasts/interviews, social media, critic perspectives, decision records, life timeline, each archived. A set of the person's real decisions and complete answers is sealed away from the extraction step and kept as exam questions for the end.

**3. Extract** — 5–8 moves (what the person concretely does when facing a type of problem), 3–7 mental models, decision heuristics, sourced case cards, at least 2 common misreadings, voice, tensions and limits. Mental models still pass triple verification: appears across 2+ domains, predicts positions on new questions, not something any smart person would think.

**4. Shape** — three layers: a SKILL.md of at most 350 lines, a casebook at `references/casebook.md`, and a quote bank at `references/voice.md`. Every skill carries seven runtime rules, such as "absent from the material does not mean the person never said it" and "keep real quotes and extrapolation apart".

**5. Validate** — blind tests by independent agents: the same task questions answered with and without the skill, graded by a judge who does not know which is which, plus the sealed questions and boundary questions. Results go into FIDELITY.md, losses included.

Two ways to run it: stronger models work freely against each step's pass criteria; lighter models follow the playbooks in `references/` step by step. Skills built with v1.x can be upgraded ("upgrade the X skill"); if the research files are still there, no new research is needed. Under `examples/`, the Munger and Steve Jobs skills have been upgraded to v2; the rest are still in v1 format.

Method details live in `references/`: `research-playbook.md` (collection), `extraction-framework.md` (extraction), `validation-playbook.md` (validation).

---

## Repository Structure

```
nuwa-skill/
├── SKILL.md                    # Nuwa herself
├── references/
│   ├── extraction-framework.md # Extraction methodology (read this for depth)
│   ├── research-playbook.md / validation-playbook.md / diagnose-playbook.md
│   ├── special-cases.md / fidelity-scorecard.md
│   └── skill-template.md       # Template for generating skills
└── examples/
    ├── naval-perspective/       # Naval full example + research data
    └── elon-musk-perspective/   # Musk full example + research data
```

All research is fully transparent. The examples include complete research files — you can see how information was collected, filtered, and turned into mental models.

---

## Star History

<div align="center">

[![Star History Chart](https://api.star-history.com/svg?repos=alchaincyf/nuwa-skill&type=Date)](https://star-history.com/#alchaincyf/nuwa-skill&Date)

</div>

---

## The Story Behind It

[colleague-skill](https://github.com/titanwings/colleague-skill) recently exploded on GitHub — distilling departing colleagues into AI skills, crossing 5,000 stars in days. It proved one thing: distilling a person is completely viable.

Since we have the ability to distill people, why stop at colleagues nearby? Go distill the best minds in every field. And fortunately, these people usually left behind vast amounts of distillable material — books, talks, interviews, social media. This is an enormous enhancement to your own thinking.

I've been doing something like this for a while — not distilling colleagues, but Munger, Feynman, Naval, Musk, Taleb. Today I'm open-sourcing the methodology.

Nuwa doesn't copy people. It extracts cognitive operating systems.

**Nuwa (女娲)**, the goddess in Chinese mythology who created humans from clay. Here the clay is public information, and what's created is not a person — it's a mirror.

---

## About the Author

Huashu / Huasheng, AI Native Coder, indie developer. All products are built by AI-written code ([Kitten Fill Light](https://apps.apple.com/app/id6738028637) reached #1 on China App Store paid chart). Running 40+ custom skills in Claude Code. Nuwa is the skill that makes skills.

- WeChat Official Account: 花叔 (Huashu)
- X: [@AlchainHust](https://x.com/AlchainHust)
- Bilibili: [花叔](https://space.bilibili.com/14097567)
- YouTube: [@Alchain](https://www.youtube.com/@Alchain)

## License

MIT — use it, modify it, build with it.

---

<div align="center">

**colleague-skill** distills what a person does.<br>
**Nuwa** distills how a person thinks.<br><br>
*The next person you want to distill doesn't have to be a colleague.*

<br>

MIT License © [Huashu](https://github.com/alchaincyf)

</div>

**More from Huashu:** [Bird Album](https://birdalbum.com/?utm_source=github&utm_medium=readme&utm_campaign=footer-nuwa-skill), an illustration of every bird species · [Sea Album](https://seaalbum.com/en/?utm_source=github&utm_medium=readme&utm_campaign=footer-nuwa-skill), sea creatures by color and type · [All projects](https://www.huasheng.ai/works/?utm_source=github&utm_medium=readme&utm_campaign=footer-nuwa-skill)
