---
name: gstack-workflow-efficiency
description: "Find what delays a multi-step workflow or wastes resources, distinguishing elapsed time from total work and cost."
---

# Workflow Efficiency

Modification notice: Rewritten and consolidated by Pablo Poo. Attribution and applicable terms: [NOTICE](../../NOTICE.md).

## Inputs

- completion condition and required checks
- step dependencies, timings and representative workloads
- resource constraints and available cost evidence

Use available evidence; identify missing information only when it changes the decision.

## Method

- Choose the goal: faster completion, less work or lower cost. Define comparable start and end points. State what the sample covers and where records are missing. Separate completed, interrupted and failed runs; include retries and discarded work in resource totals.
- Trace prerequisites, waits, parallel branches and required completion points. Distinguish time queued, active work and waiting on other steps. Do not add overlapping durations to estimate elapsed time.
- Identify the dependency chain that determines completion for each observed run. A long step with spare time may consume resources without delaying the result. Without reliable ordering or timing, report suspected constraints rather than a measured critical path.
- Look for repeated preparation, unnecessary sequencing, uneven partitions and reuse that costs more than it saves. Check for hidden dependencies, shared limits and required failure handling before suggesting parallelism or removal.
- Recompute the limiting chain after each proposed change; another branch may become decisive. Separate estimated time savings from measured results and resource use from actual charges. Unknown cost is not zero.
- Rank bounded experiments by expected benefit, risk and evidence quality. Reassess under equivalent workload, correctness and coverage; skipping required work is not an efficiency gain.

## Result

A read-only bottleneck assessment with evidence, separate time and resource impacts, uncertainties and a prioritized validation experiment.

## Scope

No changes to the workflow, resource allocations or required checks. Use supplied or locally available evidence only.

Apply within the authorized local development scope. Choose means from the project's existing conventions. Scale evidence to the consequence of error and disclose material limitations.

## Related Work

For a dependency spanning methods, consult [the process map](../../references/process-map.md). For useful independent collaboration, consult [the delegation contract](../../references/delegation-contract.md). Neither is a required extra phase for a self-contained task.
