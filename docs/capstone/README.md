# DC 311 service request analytics: capstone dossier

**Documentation baseline:** December 23, 2026. **Status:** proposed capstone-style framework for review; not a university-approved submission or a runtime validation.

Current: notebooks, curated data and a report exploring historical requests.

## Contents

1. [Proposal and problem statement](#proposal-and-problem-statement)
2. [Research and precedent](#research-and-precedent)
3. [Requirements and acceptance criteria](#requirements-and-acceptance-criteria)
4. [Architecture and system design](#architecture-and-system-design)
5. [Ethics, responsibility and sustainability](#ethics-responsibility-and-sustainability)
6. [Implementation and milestones](#implementation-and-milestones)
7. [Evaluation and evidence](#evaluation-and-evidence)
8. [Reflection and demonstration](#reflection-and-demonstration)

## Proposal and problem statement

Current: notebooks, curated data and a report exploring historical requests.

**Research question:** How can public service request data clarify reported patterns while avoiding unsupported claims about actual incidence?

**Objective:** Create reproducible, documented summaries of requests by time and geography, with missingness and reporting bias visible.

**Scope:** Document and evaluate existing artifacts or explicitly planned work. New functionality, deployments and academic submissions require a separate decision.

## Research and precedent

Use the repository artifacts below as primary project evidence. Distinguish design/learning notes from implemented code and test results. For the next research iteration, record author or organization, publication date, source, relevance, limitations and access date for each external source. Do not treat planned criteria or illustrative examples as measured evidence.

- [README.md](../../README.md)
- [study_on_illegal_dumping_from_311_call_records.ipynb](../../study_on_illegal_dumping_from_311_call_records.ipynb)
- [usps_requests.ipynb](../../usps_requests.ipynb)
- [311_calls_analysis_python_env.yml](../../311_calls_analysis_python_env.yml)

## Requirements and acceptance criteria

- **CAP-01:** Record source date and filter definitions.
- **CAP-02:** Validate identifiers, categories and dates.
- **CAP-03:** Preserve reproducible aggregates.

These CAP labels are documentation-review criteria only, not replacements for existing requirement IDs. Keep a trace from each criterion to an artifact, test, or documented gap.

## Architecture and system design

The following is a conceptual evidence map for the project, not a claim of deployment. Components and transitions must be confirmed against the existing artifacts or marked as planned/historical.

```mermaid
flowchart TD
    N0["Public 311 export"] --> N1["Clean and validate"]
    N1["Clean and validate"] --> N2["Aggregate by geography and time"]
    N2["Aggregate by geography and time"] --> N3["Notebook and report"]
    N3["Notebook and report"]
```

**Design decision:** prefer explicit boundaries and traceable inputs/outputs over introducing unnecessary new components; review alternatives against the research question, requirements, effort and risk.

## Ethics, responsibility and sustainability

Do not publish unnecessary individual addresses; 311 reports reflect reporting behavior and access, not a complete census of incidents. Avoid stigmatizing neighborhoods.

Sustainability includes environmental impact (bounded resource use), social impact (equitable access, privacy and harm reduction), and institutional durability (maintainable code, traceable decisions and honest evidence). Review these dimensions alongside each requirement and keep a decision record when they conflict.

## Implementation and milestones

1. Reproduce a notebook using its environment.
2. Check duplicate request IDs and missing geography.
3. Compare totals.
4. Document the interpretation limit.

**Illustrative code example** — original teaching snippet, not a claim that the repository uses this exact code. It has not been executed for this documentation change.

```python
# Illustrative normalized schema; map actual column names first.
counts = requests.dropna(subset=['year', 'ward']).groupby(['year', 'ward']).size()
```

Use small reviewable changes with explicit tests; preserve the current implementation and applicable milestone and deployment restrictions.

## Evaluation and evidence

**Proposed acceptance targets / checks** (not test results): Counts reconcile with chosen filters; report missing ward/date rates; rerun notebook with documented inputs; peer check one chart.

| Evidence to record | Current dossier status |
| --- | --- |
| Existing source baseline | Linked in research section |
| Test run, command, environment and commit | Not executed in this documentation pass |
| Measured results and exceptions | Pending an approved evaluation |
| Independent walkthrough and limitations | Pending review |

Record expected versus observed outcomes, test fixtures, date, and unresolved issues. Do not promote an unverified target to a verified result.

## Reflection and demonstration

Explain one aggregate result alongside missingness and reporting bias; distinguish historical analysis from forecasts.

After evaluation, record: what worked; what did not; which design choice changed and why; how ethical and sustainability constraints affected the result; what evidence supports the conclusion; and the next decision. A capstone is complete only when its claims and limitations can be independently explained.
