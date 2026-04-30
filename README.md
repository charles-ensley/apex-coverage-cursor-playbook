# Apex code coverage: Cursor prompt and remediation workflow

**Public repo:** [github.com/charles-ensley/apex-coverage-cursor-playbook](https://github.com/charles-ensley/apex-coverage-cursor-playbook) (fork or republish if you need your own org).

Use **Cursor** or **Claude Code** (with Salesforce-oriented skills such as `sf-testing` and `sf-apex` where installed) plus **Salesforce CLI v2** (`sf`) to raise Apex coverage toward deploy-safe levels.

This document is **tooling and process guidance only**; it is not legal or commercial advice. Review test and production changes in your own SDLC.

---

## What “55% coverage” usually means

- **Deploy gate**: Production deploys require **75% org-wide Apex coverage** from the tests that run with the deployment, and **each** Apex class and trigger **in the deployment** must have **at least 75%** coverage. A headline “55%” is often **aggregate org coverage** in Setup or a partial run—not “this one class is fine.”
- **Typical root causes**: large production classes with **no or weak tests**; tests that **never hit branches** (only happy path); **untested triggers/handlers**; **@future / Queueable / callout** paths not exercised with `Test.startTest()` / `Test.stopTest()` or mocks; tests that **assert nothing meaningful** and still pass.

---

## Prompt to give Cursor (copy-paste template)

Use in a **new chat** with the repo that contains Apex (or after pasting relevant classes). Replace bracketed placeholders.

```text
You are helping me raise Salesforce Apex test coverage for a deployment.

Context:
- Target org alias: [ORG_ALIAS]
- Current reported coverage: ~55% (org-wide or from: [SOURCE: e.g. Deploy error / Setup > Apex Test Execution])
- Goal: stable coverage above 75% for production deploy, with meaningful tests (not coverage theater).

Constraints:
- SeeAllData=false unless I explicitly say otherwise.
- Follow Salesforce testing best practices: assertions on outcomes, bulk tests where production code loops collections, Test.startTest/stopTest for async and limits reset when relevant, HttpCalloutMock for callouts, minimal DML in tests.
- Prefer fixing or adding tests in existing *Test.cls files; create new test classes only when needed.
- Do not weaken production code just to improve coverage unless a bug is found.

Do this in order:
1. List production Apex classes/triggers in scope (from this project or from what I paste).
2. Propose the smallest test run to baseline: sf apex run test (narrow suite or RunSpecifiedTests if we know failing/low classes).
3. From results + uncovered lines, rank the top 5 classes that will move coverage the most with the least risk.
4. For each, specify concrete test scenarios (positive, negative/bulk, async/callout if applicable) and implement or patch test code.
5. Give exact sf apex run test commands to rerun after each batch of edits.
6. Summarize: what changed, new/updated coverage expectation, and any org-only assumptions I must validate in a sandbox.

Start by asking me only for: org alias, whether Apex lives in this repo or I should paste classes, and the exact deploy error text if available.
```

**Optional one-liner** for busy users:

```text
Open our Salesforce DX repo, run Apex tests with coverage for org [ORG_ALIAS], identify the lowest-covered production classes that ship in our deploy, add or fix *Test.cls to cover branches/bulk/async with real assertions, and give me sf apex run test commands to verify before deploy.
```

---

## Remediation workflow (step by step)

| Step | Action | Why |
|------|--------|-----|
| 1 | **Confirm scope**: deployment manifest vs whole org; namespaces and managed packages. | Coverage is tied to what is **in the deploy** and which tests run; org-wide % in Setup can differ from deploy errors. |
| 2 | **Baseline with CLI**: run a focused test pass (`sf apex run test` with a suite or specified classes) and capture **per-class coverage** and failures. | Separates **failing tests** from **missing coverage**; avoids guessing from the headline percentage. |
| 3 | **Triage failures first**: fix assertions, test data, governor limits, async, mocks. | Failures can block a clean coverage picture depending on how the suite is run. |
| 4 | **Rank by impact**: sort production classes by **uncovered lines × importance** (triggers, service layer, large helpers). | Maximizes coverage gain per hour. |
| 5 | **Add tests intentionally**: for each hot class, cover **happy path**, **negative/validation**, **bulk (200+)**, and **async/callout** if present; use `@TestSetup` or factories when it clarifies data. | Raises real coverage and catches regressions. |
| 6 | **Avoid anti-patterns**: no `System.debug`-only tests; no production edits solely to delete branches without product reason; avoid `SeeAllData=true` unless unavoidable. | Keeps deploys stable and reviews passable. |
| 7 | **Re-run narrow → wide**: rerun specified tests after each fix batch, then widen to local/all tests before deploy. | Reduces iteration time and catches regressions early. |
| 8 | **Validate like production**: use the same **RunSpecifiedTests** list (or suite) CI or the release process uses; confirm **75%** on included Apex. | Matches how change sets and pipeline deploys enforce coverage. |

---

## CLI quick reference (`sf` v2)

Run **one** test class and show coverage (adjust org alias):

```bash
sf apex run test --tests MyClassTest --code-coverage --result-format human --wait 10 --target-org ORG_ALIAS
```

Run a **named test suite** (create suites in Setup → Apex Test Execution):

```bash
sf apex run test --suite-names MySuiteName --code-coverage --result-format human --wait 10 --target-org ORG_ALIAS
```

Run **several** named tests:

```bash
sf apex run test --tests ClassOneTest,ClassTwoTest --code-coverage --result-format human --wait 10 --target-org ORG_ALIAS
```

Use **JSON or tap** for parsing in scripts: `--result-format json` (see `sf apex run test --help`).

For deploy-time behavior, align with **`sf project deploy start`** flags your team uses (for example `--test-level RunSpecifiedTests` and `--tests`) so local runs match the pipeline.

---

## Cursor vs Claude Code

- **Cursor**: Best when Apex and tests live in a **git-backed DX project**; the agent can edit `*.cls` and you run `sf` locally (or use Salesforce DX MCP where configured).
- **Claude Code**: Same playbook; use **`sf-testing`**-style workflows for test execution and coverage loops and **`sf-apex`**-style guidance for production and test class authoring if those skills are installed in your environment.

---

## What to attach to the chat

- Exact **deploy error** (verbatim).
- **`sfdx-project.json`** and package directory layout (or access to the `force-app` / `src` tree).
- **Org alias** (scratch vs sandbox vs partial copy).
- If possible: a test run with **code coverage** enabled, or the **list of Apex classes** in the deployment.

---

## Further reading (Salesforce)

- [Testing Apex](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_testing.htm)
- [Best Practices for Apex Tests](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_testing_best_practices.htm)
- [Salesforce CLI Command Reference — `apex run test`](https://developer.salesforce.com/docs/atlas.en-us.sfdx_cli_reference.meta/sfdx_cli_reference/cli_reference_apex_commands_unified.htm)

---

## Publish or fork

To host your own public copy for a customer link, see [PUBLISH.md](PUBLISH.md) in this repository.
