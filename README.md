# CodeDoctor

Assess maintainability, change risk and technical debt using repository evidence and prioritized corrective work. English and Persian agent skill.

## Quick start

Place the repository in a directory named `codedoctor` under the skills directory supported by your agent. For a project using the `.agents/skills` layout, run from its root.

```sh
git clone https://github.com/soheiltaherpoor/codedoctor.git .agents/skills/codedoctor
```

Select the skill in your host or use its explicit invocation syntax.

```text
$codedoctor Review the maintainability of the order processing module before adding refunds.
```

Ask in English or Persian. For a Persian response with English deliverables, specify those choices in the request. Keep repository documentation in English. The skill works without a hosted service or other skills. Agent features and tool permissions depend on your host.

## Expected deliverables

| Step | Focus | Output |
| --- | --- | --- |
| 1 | Baseline | Scope ledger and reproducible quality baseline |
| 2 | Structure | Module map and concrete maintenance friction with file references |
| 3 | Tests | Coverage of observable contracts with missing regression scenarios |
| 4 | Triage | Ranked debt register with evidence, owner role and remedy |
| 5 | Plan | Small reviewable work items and acceptance tests |

### Example decision

Two policies compute discounts in different modules. Check the intended customer segments before proposing consolidation.

**Acceptance check** — If existing behaviors intentionally differ, keep both policies and document their boundaries.

Line count or churn alone cannot establish poor quality.

## Offline utility

Order review candidates by observed regressions, then change frequency within one reporting window. This only sets review order.

Run from this repository with Python 3.10 or newer. Only the standard library is required. The helper reads one local file and prints JSON. It never invokes an agent, deploys changes or sends data over the network.

```sh
python3 -I scripts/check.py --self-test
python3 -I scripts/check.py --example
python3 -I scripts/check.py --input /path/to/input.json
```

Sample input

```json
{
  "modules": [
    {
      "id": "billing",
      "changes": 9,
      "regressions": 2
    },
    {
      "id": "catalog",
      "changes": 12,
      "regressions": 0
    }
  ]
}
```

Expected result

```json
{
  "review_first": [
    "billing",
    "catalog"
  ]
}
```

Use synthetic or redacted records. Keep input under 2 MB. Record collections support up to 2,000 entries. A successful exit means the utility computed a result. Inspect the result for gaps before making a decision.

## Verification and integration

1. Run the self-test and reproduce the example result.
2. Repeat the sample request in Persian. Check that the explanation follows the user's language, identifiers stay stable and unverified items are visible.
3. Remove a required evidence source. The agent should describe the limitation and continue independent work without inventing an outcome.

[Skill instructions](SKILL.md) · [Local utility](scripts/check.py)

Optional handoffs to [`$repomind`](https://github.com/soheiltaherpoor/repomind) · [`$refactorpro`](https://github.com/soheiltaherpoor/refactorpro) · [`$testpilot`](https://github.com/soheiltaherpoor/testpilot). Integrations depend on the capabilities available in your host.

## Changelog

**1.0.0** — Initial release with bilingual agent instructions, domain workflow, worked example and offline checks.
