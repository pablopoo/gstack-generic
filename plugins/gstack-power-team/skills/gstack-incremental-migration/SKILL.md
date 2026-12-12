---
name: gstack-incremental-migration
description: "Plan a staged replacement or decide whether the next part of a rewrite preserves required behavior as the original evolves."
---

# Incremental Migration

Modification notice: Rewritten and consolidated by Pablo Poo. Attribution and applicable terms: [NOTICE](../../NOTICE.md).

## Inputs

- reference behavior and candidate state
- affected consumers, shared state and dependencies
- required invariants, approved differences and recovery constraints

Use available evidence; identify missing information only when it changes the decision.

## Method

- Identify the reference revision and the behavior to preserve. Distinguish intentional changes from discrepancies. Name the owner, scope and expiry or review condition of each accepted difference.
- Order small, independently verifiable stages by dependency. Keep inseparable changes together or introduce a temporary compatibility boundary with a retirement condition. If a stage cannot be reviewed or reversed safely, revise the split.
- For each stage, specify prerequisites, mixed old and new behavior, who writes shared state, and how to recover after partial progress. Switching back is not recovery if earlier readers cannot interpret the new state.
- Compare both paths under equivalent inputs and starting conditions. Check errors, durable effects and repeat attempts as well as returned values. A shared unexpected failure or a check that never reaches the changed behavior cannot demonstrate equivalence.
- Reconcile changes to the reference, consumers or predecessors before carrying evidence forward. Check the combined result of the stages in the proposed order. Recheck affected cases and interactions; preserve unaffected results with their original scope.
- Recommend advancing only when required behavior, approved differences and recovery are supported by current evidence. Otherwise hold, identify the first unmet prerequisite or recommend recovery if state is already at risk. Proposed checks are not results.
- Treat retirement as a separate decision. Establish that no required consumer still depends on the original path.

## Result

An ordered migration plan or stage verdict with verified behavior, open differences, recovery criteria and the next safe step.

## Scope

Planning and assessment only. Does not authorize moving data, changing active behavior, retiring the original or performing recovery.

Apply within the authorized local development scope. Choose means from the project's existing conventions. Scale evidence to the consequence of error and disclose material limitations.

## Related Work

For a dependency spanning methods, consult [the process map](../../references/process-map.md). For useful independent collaboration, consult [the delegation contract](../../references/delegation-contract.md). Neither is a required extra phase for a self-contained task.
