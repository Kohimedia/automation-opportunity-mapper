# Automation Opportunity Mapper

Ranks automation opportunities for Malaysian SMEs by value, cost, and risk so the first automation pays back fastest.

## What it does

Malaysian SMEs usually have more automation ideas than time, and no defensible order. This skill inventories the processes a team actually runs, puts a rough value and cost on each, and ranks them so the first automation pays back fastest without adding operational or data risk. It exists because tool-led automation starts from the tool.

## When to use

**Use when:**
- A team asks what to automate first.
- A tool is bought but there is no prioritised list.
- Budget is about to go to an implementer.

**Do not use when:**
- One process is chosen; use `n8n-workflow-spec` or `ai-agent-spec`.
- The request is a full systems audit; use `gtm-systems-audit`.
- The process is undefined or changes weekly; stabilise it first.

Trigger phrases: "what should we automate", "which process first", "rank our automation ideas", "is automation worth it".

## Works with

Claude Code, OpenAI Codex, OpenCode, and any Agent Skills-compatible tool.

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

| Tool | User-level install | Project-level install |
|---|---|---|
| Claude Code | `~/.claude/skills/automation-opportunity-mapper` | `.claude/skills/automation-opportunity-mapper` |
| OpenAI Codex | `~/.agents/skills/automation-opportunity-mapper` | `.agents/skills/automation-opportunity-mapper` |
| OpenCode | `~/.config/opencode/skills/automation-opportunity-mapper` | `.opencode/skills/automation-opportunity-mapper` |
| Other Agent Skills tools | your tool's skills directory | your project's skills directory |

### Claude Code

```bash
git clone https://github.com/Kohimedia/automation-opportunity-mapper.git ~/.claude/skills/automation-opportunity-mapper
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/automation-opportunity-mapper.git ~/.agents/skills/automation-opportunity-mapper
```

Older Codex builds read `~/.codex/skills/automation-opportunity-mapper` instead. If Codex does not
detect the skill, enable skills in `~/.codex/config.toml`:

```toml
[features]
skills = true
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/automation-opportunity-mapper.git ~/.config/opencode/skills/automation-opportunity-mapper
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

Labelled sections: `## Opportunity Summary`, `## Ranked Opportunities`, `## Classification`, `## Risks & Data Notes`, `## Recommended Next Step`, `## Assumptions`.

Worked example (fictional): Rasa Warisan Foods Sdn Bhd, a Klang distributor with three outlets, runs orders on WhatsApp and stock on a shared spreadsheet. The owner states about two hours a day on order entry at RM25 per hour. All figures are **illustrative for this example only; not a benchmark, quotation, or measured result.**

| Process | Hours/mo | Labour cost RM/mo | Implementation cost RM | Monthly saving RM | Payback months | Risk |
|---|---|---|---|---|---|---|
| WhatsApp order intake | 60 | 1,500 | 6,000 | 1,200 | 5.0 | Low |
| Invoice data entry | 40 | 1,000 | 4,500 | 800 | 5.6 | Medium |
| Stock reconciliation | 50 | 1,250 | 9,000 | 900 | 10.0 | Medium |
| Reorder follow-up | 30 | 750 | 3,000 | 600 | 5.0 | Low |
| Daily sales report | 25 | 625 | 2,000 | 550 | 3.6 | Low |

Ranked first: WhatsApp order intake (deterministic, low risk, fastest payback) to `n8n-workflow-spec`. Deferred: stock reconciliation, pending clean data. Invoice entry needs e-Invoice verification on the official LHDN page before build.

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 10/10 cases (mean score 96.4) on 2026-12-06.

## Regional notes

- Malaysia-first: SME operations, WhatsApp as the default order and coordination channel, and local hosting where residency matters.
- Personal data is subject to PDPA; minimise, redact, and require a lawful basis. Health and financial data need explicit handling.
- e-Invoice must be verified on the official LHDN page at build time; never state a threshold or deadline as settled.
- Security: no auto-send or auto-publish; least-privilege tools; no secrets in the spec or examples; no arbitrary shell.

**Portability notes (SEA):** currency, regulator, and dominant chat channel change by country; keep the method, swap the references.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
