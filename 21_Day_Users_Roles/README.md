# Day 21 — Users, Roles and Permissions

**Estimated time:** 120 minutes

**Capstone milestone:** Present requester, approver and administrator experiences without mistaking hidden UI for security.

## Learning outcomes

- Resolve the signed-in user and configured role
- Adapt navigation and actions by role
- Add a no-access state
- Separate app presentation from SharePoint security

## Guided build

Connect the `ServiceDeskUsers` configuration list documented in the schema. Store emails in lowercase.

Initialise the user:

```powerfx
Set(gblCurrentUserEmail, Lower(User().Email));
Set(
    gblCurrentRole,
    Coalesce(
        LookUp(
            ServiceDeskUsers,
            UserEmail = gblCurrentUserEmail && IsActive = true,
            AppRole.Value
        ),
        "Requester"
    )
)
```

Use role checks in semantic named formulas where supported:

```powerfx
IsApprover = gblCurrentRole = "Approver" || gblCurrentRole = "Administrator";
IsAdministrator = gblCurrentRole = "Administrator";
```

Examples:

```powerfx
btnApprove.Visible = IsApprover
```

```powerfx
conAdminNavigation.Visible = IsAdministrator
```

Use a complete no-access container when an inactive user is deliberately blocked. Explain who can help; never leave a blank screen.

These formulas improve the experience but do not secure SharePoint. Configure list/site permissions and, where required, item-level access or a governed service pattern. Test as each role using approved test identities.

## Verification

Test Requester, Approver, Administrator, inactive and missing-configuration identities. Confirm the UI adapts and the data source independently rejects unauthorised access.

## Exercises

- **Level 1 — Follow:** Display user name and role.
- **Level 2 — Modify:** Make approval actions role-aware.
- **Level 3 — Build:** Write a permission matrix covering app, lists, flow and test evidence.

## Completion checklist

- [ ] Role comes from governed configuration
- [ ] Missing users default safely
- [ ] No-access state is clear
- [ ] SharePoint permissions—not visibility—enforce access

## Knowledge check

1. Is `Visible=false` security? 2. Why normalise email casing? 3. What must be tested besides the app UI?

<details><summary>Suggested answers</summary>

1. No. 2. To make stable equality comparisons. 3. Underlying data and flow permissions.

</details>

## Next

Day 22 replaces repeated shell patterns with components.

## Official references

- [Current-user information](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/show-current-user)
- [Share a canvas app](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/share-app)
