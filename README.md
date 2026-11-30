# AML / Fraud / Risk Interview Question Bank

An open, de-duplicated dataset of interview questions reported by candidates for fraud, risk and anti-money-laundering roles — plus the patterns that show up across them.

**Scope:** 909 English questions (60 shared as a sample here) + 63 Chinese questions, classified by seniority tier and domain, with answer guidance.

> These are publicly reported interview questions, not a controlled survey. Treat the proportions as indicative, not precise.

---

## What is in here

| File | Contents |
|---|---|
| [`data/sample-en.csv`](data/sample-en.csv) | 909 English questions: question, tier, domain, topic |
| [`data/questions-zh.json`](data/questions-zh.json) | 63 Chinese questions with answer guidance, grouped by domain |
| [`patterns.md`](patterns.md) | The six patterns that came out of the corpus, written out |
| [`how-to-prepare.md`](how-to-prepare.md) | A short method for preparing with this corpus |

## Schema

`sample-en.csv` columns:

| Column | Meaning |
|---|---|
| `question` | The question as reported, lightly normalised (no identifying detail) |
| `tier` | `analyst`, `manager`, `director`, or `head` — the seniority of the role it was reported for |
| `domain` | `aml`, `kyc`, `sanctions`, `fraud`, `crypto`, `payments`, `governance` |
| `topic` | Free-text topic label, e.g. `beneficial ownership`, `structuring`, `false positive triage` |

## The six patterns

Short version (long version in [`patterns.md`](patterns.md)):

1. **~80% is judgement, not recall.** Very few questions ask you to define a term.
2. **The follow-up is where candidates fail.** First answers are rehearsed; second answers are not.
3. **Seniority inverts the guidance available.** Lots of material for analysts, almost none for head-of.
4. **Regulatory questions are prioritisation questions.** The score comes from the trade-off.
5. **Evidence beats opinion.** "What I found, what I changed, what happened" beats philosophy.
6. **Writing your own cases beats reading lists.** Slower, and the only thing that survives the follow-up.

## How this was built

- Collected from publicly reported interview experiences (candidate write-ups, forum posts, job descriptions).
- Near-duplicate wording collapsed into a single entry.
- Tier and domain labels are mine, not the interviewers'.
- No candidate-identifying information is included.

**What this cannot tell you:** which questions are *good*. Frequency is not quality.

## Contributing

Two useful contributions:

1. **More questions.** Open a PR adding rows to `data/sample-en.csv`, keeping the schema. Include the role tier and domain if you know them.
2. **Corrections.** If a classification looks wrong, say why — a wrong `domain` label is worth fixing.

Please do not add anything that identifies a candidate or a specific company's internal process.

## Related pages

- Browsable question bank, filtered by tier and domain: <https://fraud-interview-bank.pages.dev>
- The longer analysis (six patterns, written out): <https://fraud-interview-bank.pages.dev/909-analysis>
- Free 20-question sample, no signup: <https://fraud-interview-bank.pages.dev/aml-practice-questions-free>
- 10 AML investigation case simulations: <https://fraud-interview-bank.pages.dev/aml-case-lab>
- 中文版（反洗钱 / KYC / 风控面试 65 题）: <https://fraud-interview-bank.pages.dev/zh/interview-handbook>

## License

Data: CC BY 4.0. Text: MIT.
