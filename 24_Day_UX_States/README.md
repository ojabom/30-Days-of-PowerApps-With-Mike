# Day 24 — Professional UX States

**Estimated time:** 105 minutes

**Capstone milestone:** Make loading, empty, filtered, successful, failing and blocked states explicit.

## Learning outcomes

- Design distinct system states
- Prevent double submission
- Use notifications for transient feedback and containers for persistent state
- Give every blocked state a recovery action

## State inventory

| State | Message purpose | Useful action |
| --- | --- | --- |
| Loading | Explain the wait | Usually none or Cancel if safe |
| Empty | No records exist | Create request |
| No results | Filters exclude records | Clear filters |
| Error | Operation failed | Retry or correct input |
| Success | Action completed | View record or continue |
| No access | User is not authorised | Exit or contact owner |
| Offline | Current data may be unavailable | Reconnect and retry |

## Guided build

On `scrRequests.OnVisible`, determine whether the user has any record using a delegable targeted lookup:

```powerfx
UpdateContext({ locLoading: true });
UpdateContext(
    {
        locHasAnyRequests: !IsBlank(
            LookUp(ServiceRequests, RequestedBy.Email = User().Email, ID)
        )
    }
);
UpdateContext({ locLoading: false })
```

`locLoading` is true only while the check runs, so the empty state never flashes before the data arrives.

Show empty state when `!locLoading && !locHasAnyRequests`. Show no-results state when `!locLoading && locHasAnyRequests && IsEmpty(galRequestsCompact.AllItems)`.

Use `locSaving` from Day 18 to disable repeated submit actions and display progress. Persistent errors belong in a visible container near the failed task; a short `Notify` may accompany them but must not be the only explanation.

Add an “Unexpected state” fallback for missing selections or unsupported statuses. Never let users stare at an unexplained blank region.

## Verification

Force or safely simulate every state. Test with keyboard and screen reader/navigation order where available. Confirm that recovery actions actually recover.

## Exercises

- **Level 1 — Follow:** Add empty and no-results states.
- **Level 2 — Modify:** Add persistent save-error recovery.
- **Level 3 — Build:** Create a state matrix for every screen and close all unexplained gaps.

## Completion checklist

- [ ] Empty and no results differ
- [ ] Loading and saving prevent duplicate actions
- [ ] Errors preserve work
- [ ] No-access and offline states are honest
- [ ] Every blocked state has a next step

## Knowledge check

1. Why is `Notify` insufficient for persistent errors? 2. What differs between empty and no results? 3. What should a recovery action do?

<details><summary>Suggested answers</summary>

1. It disappears and may be missed. 2. No records exist versus filters hiding existing records. 3. Move the user toward a valid state.

</details>

## Next

Day 25 adds the approval flow.
