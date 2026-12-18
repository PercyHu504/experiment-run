**English** · [简体中文](README.zh-CN.md)

# Experiment Run

**Experiment Run starts with a settled research question and a plan that a human has approved.** You decide what to test, how to compare results, and what counts as done. The skill breaks that plan into tasks, coordinates execution within budget, monitors progress, and helps you recover after interruptions.

> [!IMPORTANT]
> **GPU use requires explicit human authorization.** Plan approval alone covers the experimental design. Neither the lead nor a subagent can grant itself GPU access, even when a device is idle. Hardware pilots, production runs, concurrency probes, and retries must all stay within the authorized scope.

[Quick start](#quick-start) · [Workflow](#workflow) · [Tasks](#break-the-work-into-tasks) · [GPU scheduling](#why-two-queues) · [Agents](#how-many-subagents-to-use) · [Monitoring](#how-monitoring-works) · [Token savings](#how-token-savings-work) · [Troubleshooting](#troubleshooting) · [Installation and demo](#installation-and-demo)

## Workflow

**Invoke `$experiment-run` at step 2, after you approve the plan.** The lead agent reads [SKILL.md](SKILL.md) before breaking the plan into tasks. Your project's runner and scheduler launch the jobs. Local tools watch them and alert the lead when a decision is needed.

<p align="center">
  <a href="assets/experiment-run-workflow.en.png"><img src="assets/experiment-run-workflow.en.png" width="520" alt="Six steps from human approval to a verified report. Invoke $experiment-run at step 2, split tasks and rehearse on CPU, then check GPU permission before pilots, multi-GPU execution and monitoring."></a>
</p>

**The red bar marks the GPU permission check.** You can approve the plan, authorize specific GPUs, and request execution in one message. If the grant already covers the work, the lead proceeds without asking again. If the plan must change or a resource limit would be exceeded, the lead pauses the affected work and asks you to decide.

<details>
<summary>Follow a multi-GPU run through authorization, pilot checks, recovery, and sign-off</summary>

```mermaid
flowchart TD
    PLAN["1 · Human approves the plan"] --> SKILL["2 · Invoke $experiment-run"]
    SKILL --> CHECK["3 · Map dependencies, delegate as needed and rehearse on CPU"]
    CHECK -->|Checks pass| GPU{"Did the user authorize this GPU work?"}
    GPU -->|No| ASK["Pause GPU work and ask the user"]
    ASK -->|Grant updated| GPU
    GPU -->|Yes| PILOT["4 · Check resources, run a pilot and test a small batch"]
    PILOT --> PASS{"Validation passed?"}
    PASS -->|No| FIX["Diagnose the failure and fix it within scope"]
    CHECK -->|Checks fail| FIX
    FIX -->|Recheck affected steps| CHECK
    PASS -->|Yes| RUN["Schedule ready jobs across authorized GPUs"]
    RUN --> MON["5 · Monitor the run and all concurrency probes"]
    MON --> STATE{"What needs attention?"}
    STATE -->|Work in progress| MON
    STATE -->|Alert or disconnect| REC["Check job ownership, outputs and remaining budget"]
    REC -->|Reattached or safely recovered| MON
    REC -->|Outside scope| HOLD["Pause affected work for a human decision"]
    STATE -->|All queues settled| VERIFY["6 · Verify outputs and check resource release"]
    VERIFY --> REPORT["Report results, costs, failures and gaps"]
    style SKILL fill:#ffdf75,stroke:#986000,color:#142536
    style GPU fill:#ffd6cf,stroke:#b83723,color:#571909
```

If a job's state is uncertain, the lead records `UNKNOWN` and resolves the conflicting evidence before retrying. Independent, authorized work can continue. See [troubleshooting](#troubleshooting) for specific cases.

</details>

## Quick start

[Install the skill](#installation-and-demo) and open Codex in your project. Replace the example plan path and fill in the GPU IDs, overall time limit, and per-GPU concurrency limit to start a multi-GPU run.

```text
I approve the current version of plans/experiment.md. The research question and design are settled.
I authorize this multi-GPU run on devices ____ (enter comma-separated GPU IDs).
Limit the entire run to ____ hours from first use of any GPU, with at most ____ concurrent jobs per GPU.

Use $experiment-run to execute this plan. Check the environment and resources, then run the pilot.
Spread independent ready tasks across the authorized GPUs first. Increase concurrency within each GPU's verified safe capacity.
Summarize the results when done. If you need an unlisted GPU, a higher concurrency limit, more time, or a change to the plan, pause the affected work and ask me first.
```

The lead first checks the plan version, entry point, authorization, and stop conditions. **Blank fields never grant unlimited access.** An explicit, valid human grant covers work within its scope without repeated confirmation. If the scope is unclear, the lead asks for clarification before using any GPU.

**Want a readiness check first?** Try this request.

```text
$experiment-run Review my approved plans/experiment.md in read-only mode. List dependencies, resource requirements, and blockers.
I do not authorize GPU use. Do not launch any experiments.
```

## Break the work into tasks

**What does this step depend on? If it fails, how little work can we repeat?** The lead uses these questions to build a directed acyclic graph (DAG) of tasks. Each dependency points to an input, permission, or check that a specific task needs. The six steps below match the [illustration](#workflow).

| Step | Who does what | What to verify |
| --- | --- | --- |
| 1. Approve the plan | You settle the question, comparison rules, inputs, and definition of done. | The exact plan revision and stopping criteria are clear. |
| 2. Invoke the skill | The lead checks the requested action, runner, permissions, and budget. | The [run record](references/run-record.md) captures plan approval and GPU authorization separately. A read-only review can identify dependencies without launching jobs. |
| 3. Split the work | The lead identifies parallel branches, assigns owners, estimates the earliest GPU start, and runs static checks, a CPU simulation, and a fresh-process rehearsal. | Each task has inputs, expected outputs, and a recovery point. The real command works in a fresh process. |
| 4. Pilot, then scale | The lead verifies GPU permission and available resources, measures capacity if needed, then runs a pilot and a small batch before full dispatch. | Outputs and resource peaks pass checks. Each attempt has its own ID, reservation, and output directory. |
| 5. Monitor and recover | The lead verifies the first useful update. Local tools track all queues. On an alert, the lead checks the original records before intervening. | A first successful epoch confirms startup only. Recovery stays within the remaining authorization and retry budget. |
| 6. Verify and report | The lead checks each expected result, requests independent review where warranted, and confirms resource release. | The report lists findings, costs, missing results, and unresolved failures. A completed run can still show no improvement. |

Suppose two independent branches share a verified input. Both can start as soon as that input is ready. Whichever finishes first can validate its outputs immediately. Only the comparison needs both results. If report generation fails, regenerate it from the verified outputs.

### Why two queues?

```mermaid
flowchart TD
    S["Scheduler checks authorized GPUs and available capacity"] --> P["Experiment queue"]
    S -->|If authorized and useful| T["Concurrency probe queue"]
    P --> RUN["Spread ready jobs across GPUs, then fill verified slots"]
    T --> N{"Is N + 1 safe on this GPU?"}
    N -->|Yes| MORE["Use the new limit for eligible jobs"]
    N -->|No| KEEP["Keep the last verified limit"]
```

- **The experiment queue** runs the planned work. The scheduler spreads ready jobs across eligible GPUs with enough headroom, then fills each device up to its verified safe concurrency.
- **The concurrency probe queue** tests whether one GPU can safely run another job. With permission and budget, keep `N` comparable jobs running and add one probe. Check actual overlap, peak memory, numerical agreement, and progress before adopting `N+1`.

Both queues share a resource budget and record outcomes separately. If a probe fails, stop that expansion while other safe work continues. CPU-only runs and experiments that need no concurrency trials can omit the probe queue. See the [worked example](references/rollout.md#try-a-single-decision).

## How many subagents to use

**Start with one lead agent and at most two active subagents.** The lead owns the budget, checks permissions, handles incidents, and signs off on results. Reuse the two slots across stages. Typically, one subagent handles an independent task while another checks evidence or observes. Short jobs can use the lead alone.

```text
You approve the plan and set GPU limits
└── Lead agent selects roles as needed
    ├── Implementer       Fix and test one component
    ├── Reviewer          Check critical changes independently
    ├── Results verifier  Reconcile outputs with the task list
    └── Observer          Relay one event or timeout
```

| Role | Suggested count | When to use it | Deliverable |
| --- | --- | --- | --- |
| Implementation and debugging | 0–2 | Modules can be changed and tested independently. | A focused patch, reproduction steps, and test results. |
| Independent review | 0–1 | A change affects selection rules, data access, concurrency safety, or recovery. | Read-only findings, affected scope, and evidence. |
| Results verification | 0–1 | Many task states, validation records, or missing outputs need reconciliation. | A structured inventory with links to original records. |
| Lightweight observer | 0–1 | The run is stable, the wait is long, and the host supports delegation. | One unchanged observation from a bounded wait. |

All roles share your chosen concurrency limit. For example, pair a developer with a reviewer during debugging, then keep only an observer during a stable run. Assign a single writer to each shared file. Release all slots when there is no independent work.

Use strong reasoning models for complex debugging and independent review. Prefer scripts for bulk checks and a lightweight model for summaries. An observer only needs to perform a reliable read-only check and relay the result.

**Set agent counts and GPU concurrency separately.** Adding a subagent does not increase GPU capacity. Local processes handle scheduling, resource sampling, and health checks, so you can monitor multiple GPUs and jobs without assigning an agent to each one.

### Customize the roles

If your host supports delegation, adapt this prompt. The numbers are suggestions subject to host limits. To use only the lead agent, set the limit to zero and omit the delegations.

```text
$experiment-run Check whether the human-approved plan is ready to run. Do not launch jobs or use GPUs.
Use at most two subagents at once. Have one check dependencies and the other independently verify the resource budget.
List what can run in parallel, what must wait, and where to resume if each step fails.
If execution is later authorized, use at most one lightweight observer during stable periods, with 600-second windows.
The lead must verify every alert. Subagents may not retry jobs or increase resource use on their own.
```

## How monitoring works

One check covers the active controller, the experiment queue, and all registered probe queues. Routine heartbeats stay local. Signals that need a decision reach the lead through one interface.

![The experiment queue, concurrency probes, GPU scheduler, recovery alerts, and lead agent health feed an event monitor. The lead agent can read pending events directly or use an optional observer.](assets/experiment-run.en.png)

<details>
<summary>View the monitoring flow as text</summary>

```text
Experiment queue   ──────┐
Concurrency probes ──────┤
GPU scheduler      ──────┤
Alerts & recovery  ──────┼──▶ Event monitor
Lead agent health  ──────┘          │
                                    ▼
                             Pending events
                                    │
                         ┌──────────┴──────────┐
                         ▼                     ▼
                 Optional observer         Lead agent
```

</details>

**The lead can check directly or delegate one bounded wait to an observer.** The observer only forwards the signal. The lead checks the original evidence before acknowledging an alert, repairing a fault, or retrying a job.

For example, the main experiment can keep running while a concurrency probe runs out of memory. Watching only the experiment queue could hide that alert. The monitor returns the signal and its source so the lead can investigate the failed expansion while healthy jobs continue.

- **At startup and critical decisions**, the lead checks directly. A first valid result confirms startup. The whole batch still needs verification.
- **During stable periods**, try a 600-second [observation window](references/observer.md). The helper supports 90–3,600 seconds and reserves the final 60 seconds for delivery. If the observer disappears or misses its deadline, the lead reads the current state directly.
- **If the lead misses a deadline**, an integrated [independent watchdog](references/watchdog.md) keeps the alert open. A standby recipient can confirm delivery. The lead still needs to investigate and resolve the original alert.

The diagram shows a fully integrated setup. This repository provides orchestration guidance, concurrency recommendations, and [read-only monitoring](references/monitoring.md). Your project or platform supplies job launch, reservations, durable event storage, and background supervision. Installing the skill starts no services.

## How token savings work

**Keep checking locally. Send a result to the model when a decision is needed or the wait expires.** For example, the monitor can check every 15 seconds for 10 quiet minutes and return just one timeout message. If it detects an alert, it returns on that check.

- **Send fewer messages.** One local wait covers the connected queues and event sources. Routine heartbeats and progress updates stay local.
- **Keep each message short.** Return the relevant status, event ID, and source first. The lead can open the original records when investigating.
- **Avoid repeating context.** Give subagents a specific question, the files they need, and a requested output format. Skip the observer handoff when the lead can wait just as long directly.

### How much can you save?

This [reproducible simulation](examples/monitor_tokens.py) isolates the effect of **sending fewer messages**. Both approaches use the same [monitoring function](scripts/wait_for_decision.py) to check 240 samples, 15 seconds apart, over one simulated hour. The baseline returns JSON on every check. The local wait returns after at most 600 seconds or earlier on an alert. The script verifies that both approaches detect the same alerts at the same times with identical contents.

| Alert frequency | Messages (poll → wait) | JSON input tokens (poll → wait) | Reduction |
| --- | ---: | ---: | ---: |
| No alerts | 240 → 6 | 1,680 → 42 | **97.5%** |
| Every 5 minutes | 240 → 12 | 1,953 → 357 | **81.7%** |
| Every minute | 240 → 60 | 3,044 → 1,784 | **41.4%** |
| Every check | 240 → 240 | 7,134 → 7,134 | **0%** |

**These percentages cover only the JSON text returned by the monitor.** In the quiet case, each `WAIT_TIMEOUT` message takes 7 tokens including the trailing newline. Sending 6 messages instead of 240 saves 1,638 tokens. The replay tokenizes each message separately with `o200k_base` and makes no model calls. The counts exclude prompts, conversation history, tool wrappers, model output, and subagent overhead.

Each simulated alert occurs once. In practice, unresolved alerts can trigger repeated returns and reduce savings. If your platform already notifies the model only on events or limits tools to short waits, additional savings may also be small.

For a whole-task estimate, suppose monitoring messages originally accounted for 10% of all tokens. With one alert every five minutes and all other usage unchanged, the estimated reduction is **about 8.2%** (10% × 81.7%). To measure actual usage, compare matched tasks and sum input and output tokens across the lead and all subagents. Cache hits also affect cost.

<details>
<summary>Reproduce the table</summary>

Run these commands in an isolated Python environment from the repository root. Only this example needs `tiktoken`. Its first run may download the encoding table.

```bash
python3 -m pip install tiktoken==0.12.0
python3 -B examples/monitor_tokens.py
```

</details>

## Troubleshooting

| Situation | Check first | What to do |
| --- | --- | --- |
| Jobs are waiting despite idle GPUs | Dependencies, permissions, reservations, memory headroom, and host quotas. | Identify missing inputs or resource constraints. Recheck all eligible devices and keep other ready work moving. |
| Memory runs out after increasing concurrency | Which job failed, whether it was a probe, and which processes still hold memory. | Stop expanding at that level. Preserve failure evidence and use a verified safe configuration until revalidation. |
| Logs have gone quiet | Job identity, process start time, heartbeat, progress counters, and recent artifacts. | Keep observing if work is advancing. Mark uncertain outcomes `UNKNOWN` and reconcile before retrying. |
| The session disconnected | Whether jobs are still running and whether saved outputs match the inputs and code revision. | Reattach to live jobs, reuse verified results, and recover only confirmed missing work within scope. |
| The same error keeps recurring | First failure, root cause, previous retry counts, and repair history. | Fix deterministic faults and run focused tests. Retry unchanged only for confirmed transient failures within budget. |
| A grant expired or a limit was reached | Approved devices, operations, remaining time, and per-device limits. | Pause affected work. Ask the user for a revised grant before exceeding the original scope. |
| The main queue finished but probes or alerts remain | Probe queues, pending events, outputs, and reservations. | Check every branch. After `PRODUCTION_DONE`, verify the remaining work before closing the run. |
| Report generation failed | Coverage and integrity of the saved outputs. | Regenerate the report from verified results. Preserve the original attempts. |

## Installation and demo

Clone the repository into your [personal Codex skills directory](https://developers.openai.com/codex/skills/). If a skill with the same name is already installed, check which version you want to use first.

```bash
git clone https://github.com/PercyHu504/experiment-run.git ~/.agents/skills/experiment-run
```

In your project, type `$` and select `experiment-run`. Use the [quick start](#quick-start) to authorize execution or [customize the roles](#customize-the-roles). For existing work, try this read-only request.

```text
$experiment-run Inspect the task inventory and status records for this run in read-only mode.
List completed, running, waiting, failed, and unconfirmed tasks.
For each, give the evidence location and next step. Do not submit, stop, or retry jobs.
```

### Local demo

Simulate a hold in a temporary directory. This example was tested on Linux with Python 3.10 and needs no experiment data or GPU.

```bash
cd ~/.agents/skills/experiment-run
demo=$(mktemp -d) &&
touch "$demo/HOLD" &&
python3 -B scripts/wait_for_decision.py --root "$demo" --timeout 0
```

The script leaves the hold marker in place and returns the following JSON. Exit code `0` means it found a signal to review.

```json
{"status": "HOLD", "source": "HOLD"}
```

### Run the tests

```bash
cd ~/.agents/skills/experiment-run
python3 -B -m unittest discover -s scripts -p 'test_*.py'
```
