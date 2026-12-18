# Design

Link to CONTEXT.md and decision IDs that affect the design.

| Planned function or step | Responsibility | Inputs and units | Outputs and next consumer | Guard or failure signal |
|---|---|---|---|---|

## Classes and interfaces

State what carries state and where implementations need a shared contract. Derive an abstract class when that contract is useful. Plain functions can carry a single simple method.

## Flow and notebook cells

Link material design choices to the context sections they came from. Show function calls in execution order, what crosses each boundary, and what the next step expects. Include the entry point and one worked trace when helpful. Put all user-tunable values in one config cell. Link to actual code for implemented behavior and failure locations.

## Verification

Specify a small sanity check, how to run the comparison, and what would invalidate a result. If the notebook is later moved into Python, use these checks to identify which outputs and invariants must match.

## Runtime and retest plan (when material)

Record the costly stage, timing estimate and basis, the cheapest meaningful check, and when a full run is needed. If an intermediate artifact is useful, identify which stage produces it and what changes would invalidate it.
