# Day 20 — Attachments and Media

**Estimated time:** 90 minutes

**Capstone milestone:** Let requesters attach evidence and reviewers understand what was supplied.

## Learning outcomes

- Use the SharePoint attachments control in its supported form context
- Display attachment count and empty state
- Apply file-policy guidance
- Distinguish app media from record attachments

## Guided build

Ensure attachments are enabled on `ServiceRequests`. Add the Attachments field to `frmRequest` through the form field pane. Rename the inner control `attRequestFiles` only if doing so does not break card formulas.

The attachment control must remain inside the form to add or remove SharePoint list attachments. Saving is performed with `SubmitForm(frmRequest)`, not a standalone attachment `Patch`.

Add helper text describing allowed business content, naming, size and privacy expectations. Display count:

```powerfx
CountRows(attRequestFiles.Attachments) &
If(CountRows(attRequestFiles.Attachments) = 1, " file", " files")
```

Display an empty message when:

```powerfx
CountRows(attRequestFiles.Attachments) = 0
```

In view mode, let the supported attachment control handle opening/downloading. Test the actual player and user permissions rather than assuming Studio preview proves file access.

Keep decorative images and icons in app media only when needed. They increase app package size and are not request evidence.

## Verification

Create a request with zero, one and multiple safe files. Edit the record, remove one file, cancel once and save once. Confirm actual SharePoint attachments match the intended outcome.

## Common mistakes

| Problem | Fix |
| --- | --- |
| Add/remove is disabled | Keep the control inside an edit form |
| Attachment change never saves | Submit the form |
| File opens for maker only | Verify the user’s list/item permission |
| Blank area with no files | Add count and explicit empty guidance |

## Exercises

- **Level 1 — Follow:** Add the field and count.
- **Level 2 — Modify:** Add a no-files state and policy guidance.
- **Level 3 — Build:** Test add, remove, cancel, save and read permissions with a safe second user.

## Completion checklist

- [ ] Attachments work through the form
- [ ] Empty and count states are visible
- [ ] File policy is explained
- [ ] Permission was tested outside maker preview

## Knowledge check

1. Why must the control remain inside a form? 2. What saves its changes? 3. Is app media the same as record attachments?

<details><summary>Suggested answers</summary>

1. Add/remove operations are supported in that context. 2. `SubmitForm`. 3. No.

</details>

## Next

Day 21 creates role-aware experiences while keeping security at the data source.

## Official reference

- [Attachments control](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/controls/control-attachments)
