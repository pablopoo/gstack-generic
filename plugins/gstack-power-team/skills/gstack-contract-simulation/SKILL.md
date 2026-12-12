---
name: gstack-contract-simulation
description: "Design or assess a local substitute for an unavailable dependency and establish which integration claims its behavior can support."
---

# Contract Simulation

Modification notice: Rewritten and consolidated by Pablo Poo. Attribution and applicable terms: [NOTICE](../../NOTICE.md).

## Inputs

- operations and caller expectations
- available contract evidence and its revision
- local isolation boundaries and permitted test data

Use available evidence; identify missing information only when it changes the decision.

## Method

- For each operation, separate independently supported behavior from assumptions derived from the caller. A substitute built only from the caller's expectations can exercise that caller but cannot confirm the dependency agrees.
- Use minimal synthetic examples. Confirm that all destinations, including retries, redirects and delayed effects, stay inside the authorized local boundary. If isolation is uncertain, stop before exercising the interaction; never fall back to a real dependency.
- Model only the state and responses the decision depends on. Reject unexpected interactions rather than returning success by default. Include relevant failures, repeated requests, delayed completion and out-of-order events.
- Matching the shape of a response does not prove the meaning of its values. Check both sides: what the caller actually sent and how it handled the observed reply and subsequent effects. Establish which substitute received each interaction. Verify observable outcomes rather than private implementation steps. Missing observations, unused substitutes and unexpected calls leave the affected claim unverified.
- Tie results to the contract, substitute and candidate versions. Revisit affected cases after changes. Separate simulated behavior, independently supported agreement and untested real-world conditions such as timing or policy.

## Result

A local simulation plan or evidence report by operation, with assumptions, observed interactions, discrepancies and explicit limits on what passed.

## Scope

Use only authorized local evidence and test state. A plan is not a test run; simulation does not authorize changes, real credentials, external contact or claims about a live dependency.

Apply within the authorized local development scope. Choose means from the project's existing conventions. Scale evidence to the consequence of error and disclose material limitations.

## Related Work

For a dependency spanning methods, consult [the process map](../../references/process-map.md). For useful independent collaboration, consult [the delegation contract](../../references/delegation-contract.md). Neither is a required extra phase for a self-contained task.
