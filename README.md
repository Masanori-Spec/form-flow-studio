# FormFlowStudio · finite conditional form design and regression

**Formal distribution candidate v1.0.0 — exact development CI passed, exact formal CI pending.** [日本語](README.ja.md) · [MIT](LICENSE)

A local QA/design workbench for fictional finite conditional forms. Design fields and visibility/required/hidden-retention rules; replay synthetic actions in a simulator; freeze reference versions; capture test expectations; compare candidate versions and exhaustive finite one-pass scripts; inspect minimal witnesses and restore/fork history. No actual respondent data, remote form submission, external sites or arbitrary JavaScript.

## Download and launch

Download [FormFlowStudio-v1.0.0.zip](FormFlowStudio-v1.0.0.zip), extract into a new folder, then open the extracted **FormFlowStudio** directory (not this repository root). Run with Python 3.11+:

```sh
python -m formflow.server --db form-flow-studio.sqlite3 --port 8790
```

Open http://127.0.0.1:8790. No runtime external request, account or purchase.

To independently verify and extract from a repository checkout:

```sh
python verify_bundle.py FormFlowStudio-v1.0.0.zip SHA256SUMS --extract formflow-extracted
cd formflow-extracted/FormFlowStudio
python -m formflow.server --db form-flow-studio.sqlite3 --port 8790
```

Use a new destination. The [ZIP SHA-256 sidecar](SHA256SUMS) plus verifier validate exact ZIP bytes, safe member names and complete member manifest. This checks consistency, not authenticity.

## Demo

Saved reference V1 retains WRAP when hidden; candidate clears it, makes NOTE required when visible, and lowers QTY max to 2. Explore the same seven-step hide/reopen case on both versions: original WRAP and NOTE recover in V1, candidate WRAP is empty and NOTE remains hidden. Captured expectation tests reproduce the difference; independent one-pass matrix compares 405 scripts with 93 differences. The matrix does not explore repeated toggles, so explicitly captured cases complement it.

Edit fields and DNF rules, save a new immutable version, run structural diff and regression, replay witness scripts, restore a saved version into the draft, verify and export the event history, restore or fork a separate ledger. The payload preview is never transmitted.

SurveyJS, JSON Forms, Form.io already support conditional form behaviors. The project focuses on a narrow finite ordered model and reproducible version QA; no compatibility claim or feature exclusivity. All fixtures synthetic.

## Verification

28 tests locally passed including actual HTTP/SQLite. Independent sequential oracle 600 action lists x two orderings, 10,798 observed states. Independent direct matrix 150 version pairs, 10,995 scripts, with category/count/coverage and minimal witness matching. The development preview's exact ZIP passed [GitHub Actions run 52293303142](https://github.com/Masanori-Spec/form-flow-studio/actions/runs/52293303142), job 161721882772, commit `a4a541fd2728e31a0ebdb4d1058ac3583a9b7e22`, on December 28 2026: outer SHA-256, 22 manifest members, three negative tampering checks, 28 backend/oracle/HTTP tests and 16 actual Chromium checks (Chrome Headless Shell 151.0.7922.34; 10 desktop workflows, 6 mobile viewport screens; zero page errors and external requests). The verified preview archive SHA-256 was `996e65e18dc34da01884ea560e42dbc0eb77b5cb0ddf90e46fc3d03bfc77fe23`. This v1.0.0 release candidate preserves the application's, examples' and tests' source bytes, including their original 0.1.0/development UI/server marker; only documentation and package metadata are revised. The separate formal archive has its own checksum and exact CI gate pending, and is not represented as already passing browser CI. No visual screenshot review, physical-device testing, formal accessibility audit or production compatibility claims. The [workflow](.github/workflows/verify.yml) explicitly tests the formal ZIP, no paid runners or artifact uploads.

Detailed bilingual documentation, synthetic JSON backup and tests are inside the ZIP. MIT; portions of generic infrastructure adapted from GearTurnaround, QualityTraceDesk and MilestoneReforecast MIT.
