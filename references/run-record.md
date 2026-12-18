# A run record that survives a disconnect

Prefer the project's existing manifest or tracker. For a project without one,
adapt the example below in the experiment workspace. The record is for people
and agents to review. It does not configure a launcher or grant permission.

## Example study

| Field | Example |
| --- | --- |
| Question | Does changing the learning rate improve validation macro-F1? |
| Study | lr-sweep-v1 |
| Coordinates | Learning rates 0.0001, 0.0003, 0.001, 0.003 × seeds 7, 11, 23 |
| Controls | Same dataset revision, split, model, optimizer, batch size and training steps |
| Selection | Highest mean validation macro-F1 over all three seeds. Break exact ties with the lower learning rate. |
| Access | Train on the fit split. Select with validation. Final test access closed. |
| Budget | Planning only. No compute, retries or repairs authorized. |
| Completion | 12 verified results with the expected inputs and one comparison table |

Before execution, record the approved revision, resolved command, environment,
input signatures, limits, stop conditions, owner and output location. Keep a
stable logical ID for each coordinate and append a row for each attempt.
Capture the observed state and time from the actual runner.

| Task | Attempt | Evidence to retain | Next decision |
| --- | --- | --- | --- |
| lr-0.001-seed-7 | a01 | Scheduler ID, exit status, configuration and artifact hashes | Verify before reuse |
| lr-0.001-seed-11 | a01 | Live owner, latest update, next check time | Continue observing |
| lr-0.001-seed-23 | a01 | Last observation, missing exit record | Resolve UNKNOWN before retry |

## Handoff

- Record active jobs, blocked tasks, verified outputs and outstanding alerts.
- Save the remaining wall time and resource limits, unchanged retries and repair
  rounds used, and which decisions still need authorization.
- Include the next check, its owner and the evidence that would change the decision.
- Preserve revisions and earlier outcomes. Redact credentials from commands and logs.
- Keep reporting revisions separate. If results are incomplete, show coverage and
  defer the registered selection until its required inputs exist.
