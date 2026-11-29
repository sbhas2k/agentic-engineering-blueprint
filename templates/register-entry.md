# Register Entry Template — prescribed by [§87](../agentic-development-bible/agentic-development-bible.md#87-register-and-governance)

One entry per finding that outlives its lane. Identifiers are written as `<PREFIX>-<n>` (the number may carry a slice letter), for example `ORD-004` or `ORD-S2`, never as a path.

## Fields

- Identifier: `<PREFIX>-<n>`
- Title: <short statement of the debt or gap>
- Status: `<OPEN | CLOSED>`
- Owner: <role or engineer responsible>
- Route: <the route the work would take>
- Opened: <slice or milestone identifier>
- Closed: <slice or milestone identifier, or omit when unknown>

## Body

- What is owed: <the obligation or drift>
- Origin: <the lane or finding that registered it>
- Closer: <what discharges it; omit the field when unknown, never write a placeholder>

## Notes

- A finding outside the lane gets an entry here, not a fix.
- A closer field never carries a placeholder; absence means unknown.
