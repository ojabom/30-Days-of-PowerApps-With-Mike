# Day 22 — Components and Navigation

**Estimated time:** 120 minutes

**Capstone milestone:** Replace repeated navigation and status UI with reusable components.

## Learning outcomes

- Identify a stable reusable interface pattern
- Create input, output and event properties
- Keep components independent of screen names and data sources
- Avoid premature abstraction

## Guided build

First check that **enhanced component properties** are on: **Settings → Updates → New → Enhanced component properties**. It's on by default for new apps; turn it on for older ones. It's what lets a component have behaviour (event) properties like `OnNavigate` below.

Create `cmpAppNavigation`. Add input properties for:

- `Items` — navigation table
- `SelectedKey` — current destination key
- `IsCompact` — narrow presentation
- `UserName` and `UserRole` — display context

Add an event property such as `OnNavigate`. The component updates a selected key or emits the selected item; the host screen decides where to navigate. Do not place direct references to `scrRequests` or `scrRequestForm` inside a reusable component.

Create the host collection once:

```powerfx
ClearCollect(
    colNavigation,
    { Key: "Home", Label: "Home", Role: "All" },
    { Key: "Requests", Label: "My requests", Role: "All" },
    { Key: "Approvals", Label: "Approvals", Role: "Approver" },
    { Key: "Admin", Label: "Administration", Role: "Administrator" }
)
```

Filter items before passing them into the component. In the host event, use a `Switch` to navigate:

```powerfx
Switch(
    cmpAppNavigation.SelectedKey,
    "Home", Navigate(scrWelcome),
    "Requests", Navigate(scrRequests),
    "New", NewForm(frmRequest); Navigate(scrRequestForm),
    Notify("This destination is not available.", NotificationType.Warning)
)
```

Create `cmpStatusPill` with inputs `StatusText` and `StatusColor`. Always render text. Test both components at narrow and wide widths.

## Common mistakes

| Problem | Fix |
| --- | --- |
| Component references app screens | Emit an event/key; let the host navigate |
| Component contains business data queries | Pass required data as input |
| Every one-off card becomes a component | Abstract repeated, stable patterns only |

## Exercises

- **Level 1 — Follow:** Reuse the status pill in two screens.
- **Level 2 — Modify:** Add compact navigation behaviour.
- **Level 3 — Build:** Audit repeated UI and defend one item that should remain local.

## Completion checklist

- [ ] Components have documented properties
- [ ] Navigation has no hidden screen dependency
- [ ] Status preserves text
- [ ] Components were tested in two contexts

## Knowledge check

1. Why emit a key instead of navigating internally? 2. What belongs in an input property? 3. When is duplication acceptable?

<details><summary>Suggested answers</summary>

1. It keeps the component reusable. 2. Context the host owns. 3. When a pattern is not stable or repeated enough to justify abstraction.

</details>

## Next

Day 23 completes the mobile experience.

## Official reference

- [Component libraries](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/component-library)
