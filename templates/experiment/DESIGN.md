# Design

Link to CONTEXT.md and decision IDs that affect the design.

| Function | Responsibility | Inputs and units | Outputs | Guard or side effect |
|---|---|---|---|---|

## Classes and interfaces

State what carries state and where implementations need a shared contract. Derive an abstract class when that contract is useful. Plain functions can carry a single simple method.

## Flow and notebook cells

List stages in execution order. Show function calls, data passed between them, output destinations, and what to inspect at each stage. Put all user-tunable values in one config cell.

## Verification

Specify a small sanity check, how to run the comparison, and what would invalidate a result. Identify the outputs and invariants a cleanup must preserve. Record exact or tolerance-based comparisons as applicable.

## Runtime and retest plan (when material)

Record the costly stage, timing estimate and basis, the cheapest meaningful check, and when a full run is needed. If an intermediate artifact is useful, identify which stage produces it and what changes would invalidate it.
