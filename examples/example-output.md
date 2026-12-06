# Example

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
