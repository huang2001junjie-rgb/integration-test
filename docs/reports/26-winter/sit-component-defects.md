# SIT component defects

One entry per open component defect that the SIT package reports. Each entry is cited by the
`xfail` marker of its affected test (`@pytest.mark.xfail(reason="COMPONENT_BUG: docs/reports/26-winter/sit-component-defects.md#<anchor>", strict=True)`).
`strict=True` turns the test red again as an unexpected pass once the component is fixed; that is the
prompt to remove the marker and close the entry.

## SIT-spn-line-full-process-005: a failed parallel step hides the sibling step result

- **Issue**: [integration-test#59](https://github.com/project-openan/integration-test/issues/59) (open; severity to be assigned at the review).

- **Component**: workflow-exec-engine 0.1.2 (the SDK runner and executor shipped in
  `orchestration-center/.venv`) and the center's built-in Host Agent (`host_agent/`).
  - Component checkout and commit: `orchestration-center` at `02ca666e19b964fcc79ad7d3b3f79cf841712c0a`.
  - SDK names and versions: `workflow_exec_engine 0.1.2`, `a2a_t_sdk 1.2.1`, `a2a_sdk 1.4.0`.
- **Contract**:
  - Orchestration Center API Reference, "SSE Event Contract": `complete`, `error` and `cancelled`
    are "Execution outcomes"; SDK events are passed through so the consumer can follow the run.
  - `workflow_engine/control/control_points.py` `EventType`: the lifecycle `ERROR` is emitted by the
    runner (`START`/`COMPLETE`/`ERROR`/`CLOSE` from the runner); step and task execution emit
    `STEP_*`/`TASK_*`.
- **Observed** (run of 2026-12-03, evidence
  `e2e/evidence/system-integration/test_unreachable_worker_fails_execution_and_prevents_aggregation/005-frames.json`,
  record `44cdf5f7-e5f0-46e8-97e3-349978de3f4a`):
  - The two `diagnosis_city*` steps start in parallel. At +1.53 s the unreachable City9 task fails and
    the executor emits an `error` frame carrying `error_code=workflow.step_failed` for that step only.
  - No event of the City1 step reaches the center's stream after that frame, and the record's
    `execution_history` holds `diagnosis_city1` without a task. The stream ends at +7.30 s with the
    center-generated `Host Agent task failed`.
  - The worker side did finish City1: `~/.sit-run/logs/samples.log` at 20:49:30-20:49:36 shows the
    City1 negotiation and `Step 'diagnosis_city1' completed: 7.16s`; the Host Agent logged
    `Workflow execution done (7.16s), 25 events` while the center relayed 14.
  - Mechanism in source: the executor reports a step failure with the lifecycle type
    `error` (`workflow_engine/core/executor.py`, `_execute_step`, `EventType.ERROR` with
    `workflow.step_failed`); `host_agent/execution.py` `host_event_state` maps every `error` event to
    `TASK_STATE_FAILED`, so the Host Agent sends a terminal A2A status update at +1.53 s while the run
    continues; the center-side transport (`workflow_engine/client/a2a_transport.py`,
    `is_final=_is_terminal_state(state)`) then treats the task as finished and relays no later
    status update.
- **Expected per contract**: `error` is an execution outcome, so a run that is still executing must
  not emit it; the City1 `task_response` (`success`, with its accepted negotiation) and
  `step_complete` arrive before the single terminal `error`, and the record's history carries the
  City1 task.
- **Request the test sent**: `GET /rest/v1/orchestrate/execute?psop_id=<id>` on the two-city PSOP
  whose City2 step targets the test-registered card `SPN Domain Agent City9`.
- **Reproduction**: `../.venv-sit/bin/python -m pytest system-integration/ -k test_unreachable_worker_fails_execution_and_prevents_aggregation -v`
- **Affected case IDs**: `SIT-spn-line-full-process-005`.
- **Note on the test side**: the City9 failure is `Agent SPN Domain Agent City9 declares
  authentication but no credentials are configured` (`error_code=workflow.execution_failed`): the
  test clones City2's card, which declares `bearerAuth`, so the Host Agent stops before it contacts
  the unreachable URL. The case's "transport-family error_code" holds by the `workflow.` prefix only.
