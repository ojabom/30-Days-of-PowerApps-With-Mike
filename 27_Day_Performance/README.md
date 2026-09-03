# Day 27 — Performance Optimisation

**Estimated time:** 120 minutes

**Capstone milestone:** Improve launch and interaction performance from evidence rather than guesswork.

## Learning outcomes

- Recognise costly startup and screen patterns
- Use Monitor to find repeated calls and large payloads
- Use `Concurrent` only for independent work
- Reduce chatty formulas and unnecessary collections

## Guided audit

1. Record a baseline launch and core-journey observation.
2. Open Live Monitor and run launch, My Requests, search, detail and submit journeys.
3. Identify repeated connector calls, delegation failures, slow screens and avoidable media.
4. Remove unused sources, variables and media.
5. Move only truly required startup work to `App.OnStart`; prefer named formulas for declarative configuration.
6. Use `Concurrent` for independent refreshes or initialisations, never for operations with ordering dependencies.
7. Enable delayed search output where the chosen text control supports it, or apply a deliberate search action for costly queries.
8. Keep gallery templates light and avoid repeated `LookUp` calls per row where a better data model can supply the value.

Add purposeful tracing during diagnosis:

```powerfx
Trace(
    "Requests screen opened",
    TraceSeverity.Information,
    { UserRole: gblCurrentRole, ViewMode: locViewMode }
)
```

Do not trace confidential field values.

## Verification

Repeat the exact baseline journey. Record what changed, why it changed and what remains limited. “Feels faster” is not sufficient evidence.

## Exercises

- **Level 1 — Follow:** Remove one repeated query.
- **Level 2 — Modify:** Parallelise two verified independent operations.
- **Level 3 — Build:** Produce a before/after note from Monitor evidence.

## Completion checklist

- [ ] Baseline and repeat journey match
- [ ] Delegation warnings are addressed
- [ ] Startup contains only required work
- [ ] No confidential trace data exists
- [ ] Improvements have evidence

## Knowledge check

1. When is `Concurrent` unsafe? 2. Why can per-row lookups be expensive? 3. What makes an optimisation credible?

<details><summary>Suggested answers</summary>

1. When one operation depends on another. 2. Each visible row can trigger extra calls. 3. Repeatable before/after evidence.

</details>

## Next

Day 28 creates a repeatable quality suite.

## Official references

- [Performance considerations](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/app-performance-considerations)
- [Trace function](https://learn.microsoft.com/en-us/power-platform/power-fx/reference/function-trace)
