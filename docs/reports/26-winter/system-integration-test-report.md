# OpenAN 26-winter System Integration Test Report

> Version: v0.1 (Draft) | Date: 2026-12-05 | Prepared by: Integration Testing WG | Review status: Pending review
> Related test plan: [system-integration-test-plan.md](../../plans/26-winter/system-integration-test-plan.md) | Version milestone: `26-winter`
> Archive path: `docs/reports/26-winter/` (merged via PR after passing Integration Testing WG review)

---

## 1. Test Overview

### 1.1 Test Objects and Versions

| Component | Repository | Version under test (tag/image digest) | Notes |
| --- | --- | --- | --- |
| Registry Center | `registry-center` | Environment build (`agent_registry`, :5000) | AgentCard registration and discovery |
| Orchestration Center backend | `orchestration-center` (`orchestrate/`, :5001) | Environment build; `persistence_mode=file`, `deployment_mode=single` | PSOP storage, intent-to-PSOP generation, recall, execution, SSE relay, execution records |
| Orchestration Center sample agents | `orchestration-center/samples` | Same checkout | `Host Agent` (:8904); `SPN Domain Agent City1` (:26335), `City2` (:26336) |
| Workflow execution engine | `workflow-exec-engine` | `>=0.1.2,<0.2` (inside the Host Agent) | DAG scheduling, Negotiation-T loop, event contract |
| A2A-T SDK | `a2a-t-sdk-python` | `>=1.2.0,<2` | Task-T / Negotiation-T / Authorization-T / Notification-T content |
| mockagent workers | `openan-demo/mockagent` (gateway :9300) | Environment checkout | S4 and S5 workers; test dependency, not an object under test |
| Mock LLM | `e2e/system-integration/utils/mock_llm/` | Test package | Test infrastructure; deterministic LLM responses |

### 1.2 Test Scope

This report covers the release-level System Integration Testing (SIT) scope of the five business scenarios in the 26-winter plan: the published closed loops verified on the OpenAN components that actually realize them.

| Scenario | Description | Cases | Priority distribution | Specification |
| --- | --- | --- | --- | --- |
| S1 | SPN dedicated-line complaint, single city: orchestration-driven execution and direct invocation, with and without negotiation | 9 | P0 3 / P1 5 / P2 1 | [S1](../../plans/26-winter/sit-specs/spn-line-diagnosis.md) |
| S2 | SPN dedicated-line complaint, cross-city full process: parallel diagnosis, aggregation, negotiation outcomes, Authorization-T / Notification-T lifecycle | 9 | P0 2 / P1 5 / P2 2 | [S2](../../plans/26-winter/sit-specs/spn-line-full-process.md) |
| S3 | Cross-domain collaborative complaint handling without a pre-coded workflow: generation, recall, intent-driven execution | 8 | P0 2 / P1 4 / P2 2 | [S3](../../plans/26-winter/sit-specs/cross-domain-complaint.md) |
| S4 | Home broadband complaint handling: branch workflows, three workers per branch, closure or expert handoff | 7 | P0 3 / P1 3 / P2 1 | [S4](../../plans/26-winter/sit-specs/complaint-handling.md) |
| S5 | Intent-driven RAN energy saving: Task-T request, validation and Negotiation-T with the RAN worker | 4 | P0 2 / P1 2 / P2 0 | [S5](../../plans/26-winter/sit-specs/intent-energy-saving.md) |
| S6 | Cross-domain fault handling (P&E + wireless) | 0 | - | Registered in [sit-scenarios.md](../../plans/26-winter/sit-scenarios.md) §3; no OpenAN realization |

Total: 37 cases (P0 12 / P1 19 / P2 6), of which 12 are `smoke`, 22 are `full` and 3 are `slow` real-LLM variants.

**In scope**: realization of each published closed loop; deterministic assertions on HTTP envelopes, SSE frame sequences, A2A task states and artifacts, execution records, registry cards and Mock LLM captures; the exception paths the components define; three non-gating real-LLM variant cases with structure-only assertions.

**Out of scope**: single-module FIT behavior; A2A-T protocol conformance and cross-language SDK interop; published business systems without an OpenAN component (call centers, process centers, element management systems, network elements, operator deployment tiers); openan-demo's own behavior; UI; performance, capacity, 7x24h stability, security and compatibility benchmarks.

### 1.3 Test Environment

| Item | Value |
| --- | --- |
| Deployment mode | Environment-provided local stack: Registry Center, Orchestration Center, sample agents, mockagent gateway, Mock LLM |
| Environment provider | Developer workstation or CI host, following `e2e/system-integration/README.md` |
| Host topology | Single loopback host; every component shares it because the sample and mockagent cards advertise `127.0.0.1` |
| Python | 3.12 for every component and the test process |
| LLM dependency | Test-owned Mock LLM at `MOCK_LLM_URL`; `SIT_LLM_MODE=mock` by default, `real` for the three slow variants |
| Orchestration persistence | `persistence_mode=file`, `deployment_mode=single` |
| TLS | Self-signed sample-agent certificates; `AGENTS_VERIFY_TLS=false` |
| mockagent gateway | `MOCKAGENT_GATEWAY_URL` (:9300); cards registered with `tools/register_mockagents.py`; S5 uses the test package's agents directory through `MOCK_AGENT_AGENTS_DIR` |
| Evidence | `EVIDENCE_DIR` for frame lists, execution records, Mock LLM captures and agent logs; JUnit XML plus the archived evidence per run |

### 1.4 Execution Period and Personnel

| Item | Content |
| --- | --- |
| Execution period | RC-1 window 2026-12-01 ~ 2026-12-16, per [integration-test#34](https://github.com/project-openan/integration-test/issues/34); actual run pending |
| Executor | Integration Testing WG |
| Test owner | Integration Testing WG |
| Report status | Draft generated before the RC-1 run; no execution artifacts were present in the repository at generation time |

---

## 2. Case Execution Results

### 2.1 Overall Data

| Metric | Value | Target | Met |
| --- | --- | --- | --- |
| Number of planned cases | 37 | - | - |
| Case execution rate | Pending | =100% | - |
| Case pass rate (overall) | Pending | See priority requirements | - |
| P0 pass rate | Pending | =100% | - |
| P1 pass rate | Pending | =100% | - |
| P2 pass rate | Pending | >=80% | - |
| Failed case archiving rate (issue + `skip-temporarily`) | Pending | =100% | - |

No pass rate is claimed in this draft. The values are filled from the RC-1 JUnit XML and the archived evidence; cases not selected by `SIT_LLM_MODE` stay outside every denominator and are reported as "not selected", never as gate skips.

### 2.2 Layered Results

| Layer | Executed | Passed | Pass rate | Notes |
| --- | --- | --- | --- | --- |
| FIT | - | - | - | Out of scope for this report |
| SIT | Pending (37 planned) | Pending | Pending | The five scenarios of §1.2; P0/P1 require 100%, no skips |
| A2A-T protocol conformance | - | - | - | Owned by the specialized protocol plan |
| Deployment modes (install/upgrade/rollback) | - | - | - | Owned by the installation plan |

### 2.3 Automation and Execution Layer Statistics

| Metric | Value |
| --- | --- |
| Automation rate (P0/P1 require 100%) | 31/31 planned (12 P0 + 19 P1) = 100% by design |
| Number of smoke / full / slow cases | 12 / 22 / 3 |
| Number of cases marked `skip-temporarily` (each must reference an issue) | 0 at design time |

### 2.4 Failed Case List

No case has been executed for this report yet. The table is filled after the RC-1 run.

| Case ID | Priority | Failure symptom | Related issue | Status | Evidence (trace/log/screenshot links) |
| --- | --- | --- | --- | --- | --- |
| - | - | - | - | - | - |

---

## 3. Defect Statistics

Not included in this draft. Component defects are tracked separately and will be summarised in the report after the RC-1 execution.

---

## 4. Non-Functional Test Results

Not in scope for this SIT report. Performance, stress, capacity, 7x24h stability, reliability/fault injection, A2A-T protocol conformance, security and compatibility are owned by the specialized plans; the SIT scope here is functional closed-loop behavior only.

| Area | Result | Conclusion |
| --- | --- | --- |
| Performance | Not measured in this report | See the specialized test plan |
| Stress and capacity | Not measured in this report | See the specialized test plan |
| Long-duration stability | Not measured in this report | See the specialized test plan |
| Reliability and fault injection | Covered functionally by the exception cases in S1-S4, not by non-functional benchmarks | Case results in §2 |
| A2A-T protocol conformance | Not measured in this report | See the specialized protocol plan |
| Security | Not measured in this report | See the specialized test plan |
| Compatibility | Not measured in this report | See the specialized test plan |

---

## 5. Coverage and Requirement Traceability

| Metric | Value | Target | Met |
| --- | --- | --- | --- |
| Requirement coverage (approved requirements with corresponding executed cases) | 37/37 case rows link [integration-test#34](https://github.com/project-openan/integration-test/issues/34); execution pending | 100% | - |
| Integration test API coverage (counted by OpenAPI paths) | Not measured in this report | >=80% | - |
| Module UT line coverage | Out of scope | >=70% (core >=80%), no downward trend | - |

Scenario-to-case mapping is authoritative in [testcases-system-integration.csv](../../plans/26-winter/testcases-system-integration.csv); the per-case test-function mapping is in each specification.

---

## 6. Quality Metrics Summary (Release Decision Input)

| Metric | Value | Notes |
| --- | --- | --- |
| Case execution rate / pass rate (overall, P0, P1) | Pending | Filled from the RC-1 run |
| Defect density | Pending | After the RC-1 run |
| Remaining defects (by severity) | Pending | After the RC-1 run |
| Automation rate | 100% by design (31/31 P0/P1) | 37/37 rows are `Automatable=Yes` |
| Flaky rate (inconsistency ratio on case reruns) | Pending | Requires a second run on the same environment |
| Coverage | See Section 5 | Execution coverage pending |

---

## 7. Conclusions and Recommendations

- [ ] Meets FIT exit criteria (Framework §8.2) - not applicable to this SIT report
- [ ] Meets SIT exit / release entry criteria (Framework §8.3) - execution pending
- [ ] Conditional pass (conditions and remaining items: ______; risk acceptor: ______; latest closure version: ______)

**Conclusions and recommendations**: this is a pre-execution draft. It is not a Go/No-Go input. After the RC-1 run, fill §2 from the JUnit XML and evidence, summarise component defects separately, and only then state the SIT exit conclusion.

---

## 8. Review Record

| Item | Content |
| --- | --- |
| Review date | YYYY-MM-DD |
| Attendees | Integration Testing WG |
| Sign-off | |
| Review comments | |

---

## Appendix

- Evidence links: Allure report <link>, CI pipeline <link>
- Test plan: [system-integration-test-plan.md](../../plans/26-winter/system-integration-test-plan.md)
- Case table: [testcases-system-integration.csv](../../plans/26-winter/testcases-system-integration.csv)
- Scenario inventory: [sit-scenarios.md](../../plans/26-winter/sit-scenarios.md)
- Framework: [OpenAN Integration Testing Process and Framework.md](../../OpenAN%20Integration%20Testing%20Process%20and%20Framework.md)
- Glossary: [glossary.md](../../glossary.md)
- Test Checklist: [openan-test-checklist.md](../../openan-test-checklist.md)